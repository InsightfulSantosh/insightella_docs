# AWS Deployment and SSO Roadmap

This roadmap describes a practical path for deploying Insightella on AWS and adding enterprise SSO with Cognito, Okta, and Shibboleth support.

## Audience

This document is intended for engineering, product, and management stakeholders. It explains the recommended deployment path, the SSO strategy, the tradeoffs, and the phased execution plan.

## Decision Summary

| Decision area | Recommendation | Reason |
|---|---|---|
| First AWS deployment | Single EC2 instance with Docker Compose and encrypted EBS | Fastest reliable path for staging/private beta |
| First production storage | EBS-mounted `/opt/insightella/data` | Matches current local file and SQLite-based state |
| Long-term production compute | ECS Fargate behind an Application Load Balancer | Better scaling, health checks, deploys, and operations |
| Long-term database | RDS PostgreSQL | Safer than SQLite for concurrent users and production recovery |
| Long-term file storage | S3 | Better durability and scale for uploads/artifacts |
| Production auth gateway | AWS Cognito | AWS-native JWT issuer and SSO broker |
| Enterprise SSO | Optional Okta/Shibboleth federation through Cognito | Needed only when a customer requires enterprise IdP login |
| Current auth | Keep local username/password and Google/Gmail OAuth for development/MVP fallback | Avoid blocking deployment while Cognito is added |

## Executive Recommendation

Use a staged approach:

1. Start with Docker locally and an EC2 staging deployment if speed is the priority.
2. Move production to ECS Fargate, ALB, RDS PostgreSQL, S3, Secrets Manager, and CloudWatch.
3. Use AWS Cognito as the application auth broker.
4. Add Okta or Shibboleth through Cognito only when required by a customer or institution.
5. Keep current local username/password and Google/Gmail OAuth for development until Cognito production auth is stable.

If the first production version must run on EC2, use EC2 with Docker Compose and a dedicated EBS data volume. Do not rely on the instance root disk for app state.

Recommended starting point:

```text
Phase 1 production/private beta:
  Single EC2 + Docker Compose + encrypted EBS + HTTPS + snapshots

Target production architecture:
  ECS Fargate + ALB + RDS PostgreSQL + S3 + Cognito + CloudWatch
```

This gives the team a fast deployment path without locking the platform into a fragile long-term architecture.

Recommended production shape:

```text
Users
  |
  v
Route 53 + ACM HTTPS
  |
  v
Application Load Balancer
  |
  +--> Next.js frontend on ECS Fargate
  |
  +--> FastAPI backend on ECS Fargate
            |
            +--> RDS PostgreSQL
            +--> S3 workspace storage
            +--> Secrets Manager
            +--> CloudWatch Logs/Metrics
            +--> Cognito JWT validation

Okta/Shibboleth
  |
  v
Cognito federation
```

## Deployment Options Comparison

| Option | Best for | Pros | Cons | Recommendation |
|---|---|---|---|---|
| Single EC2 server | Quick demo, MVP, low budget | Simple, cheap, easy to understand | Manual patching, weak scaling, local disk risk, harder zero-downtime deploys | Good for staging or first demo only |
| EC2 with Docker Compose + EBS | Early production or private beta | Reuses containers, persistent EBS data volume, faster than ECS setup, easier migration later | Still manually managed, scaling and failover need care | Best EC2 approach |
| ECS Fargate + ALB | Production app services | Managed containers, health checks, rolling deploys, scaling, no server management | More AWS setup | Recommended production compute |
| Elastic Beanstalk | Simple managed web app deployment | Easier than ECS for some apps | Less flexible for multi-service and WebSocket-heavy architecture | Possible, but not preferred |
| AWS Amplify for frontend + ECS backend | Static/SSR frontend plus managed backend | Nice frontend workflow | Split deployment model, Next.js SSR/runtime details need care | Consider later only if frontend hosting should be separate |

## Recommended Implementation Path

Use this path unless a business requirement forces a different deployment model:

```text
Step 1: Containerize frontend and backend
Step 2: Deploy both containers on one EC2 instance
Step 3: Mount encrypted EBS for persistent app data
Step 4: Add HTTPS, domain, logs, backups, and monitoring
Step 5: Add Cognito auth integration
Step 6: Add Okta/Shibboleth federation only if required
Step 7: Migrate DB to RDS PostgreSQL
Step 8: Migrate uploaded files/artifacts to S3
Step 9: Move compute to ECS Fargate when scale/HA requires it
```

The first EC2 deployment runs both services on the same instance:

```text
Single EC2 instance
  |
  +-- Docker Compose
  |     +-- Next.js frontend container
  |     +-- FastAPI backend container
  |
  +-- encrypted EBS volume mounted at /opt/insightella/data
```

This is intentionally a single-instance plan. Multiple EC2 instances should wait until state is moved to RDS/S3 or another shared production storage layer.

## Architecture Diagrams

### Current Application Architecture

```mermaid
flowchart TD
    USER["User"] --> FRONTEND["Next.js frontend"]
    FRONTEND --> BACKEND["FastAPI backend API"]
    BACKEND --> AUTH["Authentication"]
    BACKEND --> SERVICES["Application services"]
    SERVICES --> RUNTIME["Agent and analytics runtime"]
    RUNTIME --> MODES["CSV, database, and general chat workflows"]

    SERVICES --> LOCALSTATE["Local app state"]
    RUNTIME --> LOCALSTATE

    MODES --> LLM["LLM providers"]
    MODES --> CUSTOMERDB["Customer databases"]
    BACKEND --> EMAIL["SMTP email"]
    AUTH --> GOOGLE["Google OAuth"]

    LOCALSTATE --> SQLITE["SQLite chat history"]
    LOCALSTATE --> WORKSPACE["User workspace files"]
```

Current architecture notes:

- The active frontend is the Next.js app in `frontend/`.
- The active backend API is FastAPI under `backend_api/`.
- FastAPI exposes REST and WebSocket endpoints.
- API routers delegate to service modules for chat, data, sessions, EDA, and LLM configuration.
- Thread execution is coordinated through `GraphServicePool` and the LangGraph runtime in `backend/`.
- Current auth is local username/password plus Google/Gmail OAuth, both resulting in app JWTs.
- Current state is local-first: SQLite for users/sessions/history and workspace files under `data/{username}/{thread_id}`.
- Runtime workflows support CSV analytics, connected database analytics, and general chat.
- This current flow is why the first EC2 deployment should keep frontend and backend together and persist app state on an EBS-mounted data directory.

### Current Runtime Flow: User Sends a Question

```mermaid
flowchart TD
    START["User action"] --> REQ["Frontend request"]
    REQ --> AUTHFLOW["Auth and thread ownership"]
    AUTHFLOW --> CONTEXT["Load session context"]
    CONTEXT --> LOCK["Acquire thread lock"]
    LOCK --> GRAPHFLOW["Run LangGraph turn"]
    GRAPHFLOW --> MODE{"Choose mode"}

    subgraph PATHS["Workflow path"]
        CSVFLOW["CSV workflow"]
        DBFLOW["Database workflow"]
        GENFLOW["General chat workflow"]
    end

    MODE --> CSVFLOW
    MODE --> DBFLOW
    MODE --> GENFLOW

    CSVFLOW --> WORK["Read data and prepare answer"]
    DBFLOW --> WORK
    GENFLOW --> WORK

    WORK --> LLMCALL["Call LLM when needed"]
    LLMCALL --> VERIFY["Verify and format result"]
    VERIFY --> SAVE["Persist messages and metadata"]
    SAVE --> RESP{"Response type"}

    subgraph RESPONSES["Response path"]
        JSON["REST JSON response"]
        STREAM["WebSocket stream"]
    end

    RESP --> JSON
    RESP --> STREAM
    JSON --> END["Frontend renders result"]
    STREAM --> END
```

Runtime flow notes:

- REST is used for standard actions such as auth, sessions, uploads, data status, and configuration.
- WebSockets are used for streaming chat and EDA-style responses.
- The thread ID and resolved username are central to isolation.
- `GraphServicePool` prevents concurrent thread execution from corrupting state.
- Local SQLite and workspace files are the main production migration targets.

### Starting Architecture: Single EC2

```mermaid
flowchart TD
    U["Users"] --> R53["Route 53 DNS"]
    R53 --> EC2IP["Elastic IP / EC2 Public Endpoint"]
    EC2IP --> RP["Nginx or Caddy HTTPS Reverse Proxy"]
    RP --> FE["Next.js Frontend Container"]
    RP --> API["FastAPI Backend Container"]
    API --> EBS["Encrypted EBS Volume"]
    API --> ENV["Secrets Manager or SSM"]
    API --> CW["CloudWatch Logs"]
    EBS --> SNAP["Daily EBS Snapshots"]
```

Notes:

- Frontend and backend run on the same EC2 instance.
- The backend and app data use a dedicated encrypted EBS volume.
- The EC2 root disk should be treated as disposable.
- This architecture is suitable for staging, private beta, or a controlled first production launch.

### Target Architecture: Managed Production

```mermaid
flowchart TD
    U["Users"] --> R53["Route 53 DNS"]
    R53 --> ALB["Application Load Balancer"]
    ALB --> FE["ECS Fargate Frontend"]
    ALB --> API["ECS Fargate Backend"]
    API --> RDS["RDS PostgreSQL"]
    API --> S3["S3 Storage"]
    API --> SM["Secrets Manager"]
    API --> CW["CloudWatch Logs and Metrics"]
    API --> COG["Cognito JWT Validation"]
    OKTA["Okta"] --> COG
    SHIB["Shibboleth"] --> COG
```

Notes:

- Cognito is the app-facing production auth gateway.
- Okta and Shibboleth are optional providers that can federate into Cognito when required.
- FastAPI validates Cognito JWTs instead of parsing SAML directly.
- RDS and S3 remove local state dependency from application containers.

## EC2 Best-Practice Approach

Use this if the goal is to launch quickly with a controlled, simple AWS setup.

Recommended EC2 shape:

```text
Route 53
  |
  v
EC2 Elastic IP
  |
  v
Nginx or Caddy HTTPS reverse proxy
  |
  +--> Next.js container
  +--> FastAPI container
          |
          +--> EBS-mounted /opt/insightella/data
          +--> optional local SQLite on EBS
          +--> optional local logs before CloudWatch shipping
```

EC2 baseline:

- Use Ubuntu LTS or Amazon Linux 2023.
- Use one EC2 instance for the first staging/private-beta deployment.
- Attach a separate encrypted EBS volume for app data.
- Mount EBS at `/opt/insightella/data`.
- Keep root disk disposable.
- Use Docker Compose for frontend/backend services.
- Put Nginx or Caddy in front for HTTPS, WebSocket proxying, and request-size limits.
- Use Elastic IP only if there is no load balancer.
- Restrict SSH to your IP, or use AWS Systems Manager Session Manager instead of SSH.
- Store secrets in AWS Secrets Manager or SSM Parameter Store, not in git.
- Ship logs to CloudWatch with the CloudWatch agent or Docker log driver.

Recommended EC2 data layout:

```text
/opt/insightella/
  docker-compose.yml
  .env.production
  data/              # EBS mount
  backups/
  nginx/
```

Docker volume mapping:

```yaml
services:
  backend:
    volumes:
      - /opt/insightella/data:/app/data
```

EBS rules:

- Use encrypted `gp3` EBS.
- Size it with growth headroom for uploads and generated EDA artifacts.
- Enable daily snapshots.
- Test snapshot restore before relying on it.
- Monitor disk usage with CloudWatch alarms.
- Keep application state on EBS, not on the EC2 root volume.

Security group rules:

| Port | Source | Purpose |
|---:|---|---|
| 22 | Your IP only, or disabled with SSM | SSH admin access |
| 80 | Internet | HTTP redirect to HTTPS |
| 443 | Internet | HTTPS app access |
| 8000/3000 | Not public | Internal container access only |

Nginx/Caddy requirements:

- Terminate HTTPS.
- Redirect HTTP to HTTPS.
- Proxy frontend requests.
- Proxy `/api/*` to FastAPI.
- Proxy WebSocket upgrade headers correctly.
- Set upload size limits according to `MAX_UPLOAD_SIZE`.
- Add basic security headers.

Backup plan:

- Daily EBS snapshots.
- Optional app-level SQLite backup before snapshot.
- Copy critical backups to S3 for extra durability.
- Document restore steps:
  - create volume from snapshot
  - attach to replacement EC2
  - mount at `/opt/insightella/data`
  - restart Docker Compose

Operational checklist:

- Reboot test after deployment.
- Verify app starts after reboot.
- Verify uploaded files remain available.
- Verify login/session history remains available.
- Verify WebSocket chat works through HTTPS.
- Verify logs are visible.
- Verify snapshot restore in a test instance.

When EC2 becomes risky:

- More than one app instance is needed.
- Downtime during deploy is unacceptable.
- SQLite locking or disk contention appears.
- File storage grows beyond comfortable EBS operations.
- Enterprise customers require stronger HA/SLA posture.

Migration path from EC2:

```text
Step 1: EC2 + Docker Compose + EBS
Step 2: Move SQLite/user-session state to RDS PostgreSQL
Step 3: Move uploaded files and artifacts from EBS to S3
Step 4: Move containers from EC2 to ECS Fargate
Step 5: Put ALB in front of ECS
```

## Storage Architecture

Insightella currently uses local-first state. That is acceptable for local development and the first single-EC2 deployment, but it should be migrated before multi-instance production.

### Current Storage Model

```mermaid
flowchart TD
    APP["Insightella backend"]
    SESSION["AsyncSessionManager"]
    DATAROOT["Local data directory"]
    SQLITE["SQLite app DB"]
    USERDIR["User directory"]
    THREADDIR["Thread workspace"]
    HISTORY["Messages and metadata files"]
    UPLOADS["Uploaded CSV files"]
    ARTIFACTS["EDA outputs and generated artifacts"]
    CACHE["Schema and runtime cache"]
    LOGS["Local logs"]

    APP --> SESSION
    SESSION --> DATAROOT
    DATAROOT --> SQLITE
    DATAROOT --> USERDIR
    USERDIR --> THREADDIR
    THREADDIR --> HISTORY
    THREADDIR --> UPLOADS
    THREADDIR --> ARTIFACTS
    THREADDIR --> CACHE
    APP --> LOGS
```

### Current Storage Flow

```mermaid
flowchart TD
    REQUEST["User action"]
    API["FastAPI backend"]
    SESSION["AsyncSessionManager"]
    THREAD["Resolve user and thread"]
    SQLITE["Read or write SQLite"]
    WORKSPACE["Read or write thread workspace"]
    HISTORY["Persist messages and metadata"]
    FILES["Store uploads and generated artifacts"]
    RESPONSE["Return response to frontend"]

    REQUEST --> API
    API --> SESSION
    SESSION --> THREAD
    THREAD --> SQLITE
    THREAD --> WORKSPACE
    SQLITE --> HISTORY
    WORKSPACE --> FILES
    HISTORY --> RESPONSE
    FILES --> RESPONSE
```

| Current state | Current location/pattern | Purpose |
|---|---|---|
| Users and auth metadata | SQLite under `data/chat_history.db` | Local users, Google users, auth identities, email verification, password reset |
| Sessions and threads | SQLite plus local metadata files | Chat sessions, thread ownership, thread metadata |
| Messages/history | SQLite and JSON/history files | Conversation history and persisted responses |
| Uploaded CSVs | `data/{username}/{thread_id}` | User-uploaded datasets |
| Generated artifacts | `data/{username}/{thread_id}` | EDA outputs, charts, cached files, analysis artifacts |
| Schema/runtime cache | Local workspace/cache files | Database schema cache, embeddings/cache artifacts |
| Logs | Local logs unless shipped | App diagnostics and request/runtime logs |

Key implication:

```text
Current app state is tied to local disk.
Therefore the first EC2 deployment must persist /app/data on EBS.
```

### EC2-First Storage Model

Use one encrypted EBS volume as the durable app data volume.

```mermaid
flowchart TD
    EC2["Single EC2 instance"]
    FRONTEND["Next.js container"]
    BACKEND["FastAPI container"]
    ROOT["EC2 root disk"]
    EBS["Encrypted EBS gp3 volume"]
    DATA["/opt/insightella/data"]
    APPDATA["/app/data in backend container"]
    SQLITE["SQLite app DB"]
    WORKSPACES["User workspaces"]
    UPLOADS["Uploaded CSV files"]
    ARTIFACTS["EDA outputs and artifacts"]
    SNAPSHOTS["Daily EBS snapshots"]
    CW["CloudWatch logs and alarms"]
    SECRETS["Secrets Manager or SSM"]

    EC2 --> FRONTEND
    EC2 --> BACKEND
    EC2 --> ROOT
    EC2 --> EBS
    EBS --> DATA
    DATA --> APPDATA
    APPDATA --> SQLITE
    APPDATA --> WORKSPACES
    WORKSPACES --> UPLOADS
    WORKSPACES --> ARTIFACTS
    EBS --> SNAPSHOTS
    BACKEND --> CW
    BACKEND --> SECRETS
```

### EC2-First Storage Flow

```mermaid
flowchart TD
    USER["User request"]
    PROXY["Nginx or Caddy"]
    BACKEND["FastAPI container"]
    MOUNT["/app/data container mount"]
    EBS["/opt/insightella/data on EBS"]
    SQLITE["SQLite app DB"]
    WORKSPACE["User thread workspace"]
    SNAPSHOT["Daily EBS snapshot"]
    RESTORE["Restore volume if EC2 fails"]

    USER --> PROXY
    PROXY --> BACKEND
    BACKEND --> MOUNT
    MOUNT --> EBS
    EBS --> SQLITE
    EBS --> WORKSPACE
    EBS --> SNAPSHOT
    SNAPSHOT --> RESTORE
```

```text
EC2 instance
  |
  +-- root disk
  |     disposable OS/container runtime
  |
  +-- encrypted EBS gp3 volume
        mounted at /opt/insightella/data
        mapped into backend container as /app/data
```

EC2 storage rules:

- Store application state on EBS, not on the EC2 root volume.
- Mount EBS at `/opt/insightella/data`.
- Map `/opt/insightella/data` into the backend container.
- Use encrypted `gp3`.
- Start with 100-300 GB depending on expected uploads.
- Enable daily EBS snapshots.
- Test restore from snapshot before relying on backups.
- Monitor disk usage and alert before the volume fills.

What stays on EBS during EC2 phase:

| Data | EC2 location |
|---|---|
| SQLite app DB | EBS-mounted data directory |
| User workspaces | EBS-mounted data directory |
| Uploaded CSVs | EBS-mounted data directory |
| Generated EDA artifacts | EBS-mounted data directory |
| Local cache artifacts | EBS-mounted data directory |

What should not be stored only on EC2 root disk:

- uploads
- user workspaces
- SQLite DB
- generated artifacts
- production `.env` or secrets
- backups

### Backup and Restore Model

EC2 backup baseline:

- Daily EBS snapshots.
- Optional SQLite/application-level backup before snapshot.
- Snapshot retention policy.
- Restore runbook.
- Periodic restore test on a separate instance.

Restore process:

```text
1. Create new EBS volume from snapshot.
2. Attach volume to replacement EC2 instance.
3. Mount volume at /opt/insightella/data.
4. Start Docker Compose.
5. Verify login, sessions, uploads, chat, and EDA artifacts.
```

Recommended extra durability:

- Copy critical backups to S3.
- Keep runbooks outside the EC2 instance.
- Keep secrets in Secrets Manager or SSM, not in EBS-only files.

### Managed Production Storage Model

When the app moves beyond single-instance EC2, split state by type:

```mermaid
flowchart TD
    ECS["ECS Fargate backend task"]
    RDS["RDS PostgreSQL"]
    S3["S3 bucket"]
    SECRETS["Secrets Manager or SSM"]
    CW["CloudWatch Logs"]
    COG["Cognito"]

    USERS["Users and auth identity links"]
    SESSIONS["Sessions, threads, messages, metadata"]
    UPLOADS["Uploaded CSV files"]
    ARTIFACTS["EDA outputs and generated artifacts"]
    CACHE["Rebuildable schema/runtime cache"]

    ECS --> RDS
    ECS --> S3
    ECS --> SECRETS
    ECS --> CW
    ECS --> COG

    RDS --> USERS
    RDS --> SESSIONS
    S3 --> UPLOADS
    S3 --> ARTIFACTS
    S3 --> CACHE
```

### Managed Production Storage Flow

```mermaid
flowchart TD
    USER["User request"]
    ALB["Application Load Balancer"]
    ECS["ECS Fargate backend task"]
    KIND{"Data type"}
    META["Users, sessions, messages, metadata"]
    FILES["Uploads, workspaces, generated artifacts"]
    SECRETSREQ["Secrets and config"]
    LOGEVENT["Logs and metrics"]
    RDS["RDS PostgreSQL"]
    S3["S3 bucket"]
    SECRETS["Secrets Manager or SSM"]
    CW["CloudWatch"]
    RESPONSE["Return response"]

    USER --> ALB
    ALB --> ECS
    ECS --> KIND
    KIND --> META
    KIND --> FILES
    KIND --> SECRETSREQ
    KIND --> LOGEVENT
    META --> RDS
    FILES --> S3
    SECRETSREQ --> SECRETS
    LOGEVENT --> CW
    RDS --> RESPONSE
    S3 --> RESPONSE
    RESPONSE --> ECS
```

| Current concern | Managed AWS target | Why |
|---|---|---|
| SQLite user/session DB | RDS PostgreSQL | Safer concurrency, backups, failover, multi-instance support |
| Local workspace files | S3 | Durable object storage for uploads/artifacts |
| Uploaded CSVs | S3 | Survives container replacement and scales better than EBS |
| Generated EDA artifacts | S3 | Better retention/lifecycle controls |
| Schema/runtime cache | S3 or rebuildable cache | Avoid tying cache to one container |
| Secrets in `.env` | Secrets Manager or SSM | Avoid secrets in git/images/local disk |
| Local logs | CloudWatch Logs | Centralized operations and audit trail |
| In-memory auth rate limiting | WAF, Redis, or ALB-level protection | Works across multiple tasks/instances |

Managed production target:

```text
ECS task storage is disposable.
Durable metadata goes to RDS PostgreSQL.
Durable files/artifacts go to S3.
Secrets go to Secrets Manager or SSM.
Logs go to CloudWatch.
```

### Storage Migration Path

Recommended order:

```text
Step 1: EC2 + Docker Compose + EBS
Step 2: Add RDS PostgreSQL for metadata/session/auth state
Step 3: Add S3 for uploads, artifacts, and workspaces
Step 4: Make ECS tasks stateless
Step 5: Move compute from EC2 to ECS Fargate
```

Do not move to multiple EC2 instances or ECS replicas until shared state is ready.

Migration acceptance criteria:

- User accounts and identities survive migration.
- Sessions and thread ownership survive migration.
- Uploaded CSVs remain accessible.
- Generated EDA artifacts remain accessible or are safely regenerated.
- ECS task replacement does not lose data.
- Backup and restore are documented for RDS and S3.

### When EBS Is No Longer Enough

Move from EBS-only storage to RDS/S3 when any of these happen:

- More than one app instance is needed.
- EC2 downtime during deploys becomes unacceptable.
- SQLite locking or write contention appears.
- Upload/artifact volume grows beyond comfortable EBS operations.
- Enterprise customers require stronger backup, recovery, or SLA posture.
- You need environment promotion from staging to production with repeatable infrastructure.

## SSO Options Comparison

The best strategy is not to choose between Cognito, Okta, and Shibboleth as equal alternatives. Cognito should be the app-facing production auth layer. Okta and Shibboleth should be optional upstream identity providers that federate into Cognito when required.

| Auth option | Best for | App impact | Operational complexity | If we skip it | Recommendation |
|---|---|---:|---:|---|---|
| Current local JWT + Google OAuth | Local development, MVP fallback, Gmail login, isolated testing | Already implemented | Low | Developers and early users lose simple local/Gmail login if removed | Keep for development/fallback |
| Cognito only | Production login, hosted auth, JWT validation, AWS-native user management | Medium | Medium | Production must rely on local auth, which is weaker for enterprise readiness | Implement for production |
| Okta through Cognito | Corporate customers that require Okta SSO | Low after Cognito | Medium | Okta-only customers may not accept separate Cognito/local accounts | Add only when required |
| Shibboleth through Cognito | Universities, research institutions, government SAML federation | Low after Cognito | Medium/high | Shibboleth-only institutions may be blocked | Add only when required |
| Okta direct OIDC | A product dedicated only to Okta customers | Medium | Medium | Not needed if Cognito is accepted | Avoid unless Cognito is not allowed |
| Okta direct SAML | Legacy customer requirement where Cognito cannot be used | High | High | Usually acceptable to skip if Cognito federation works | Avoid unless required |
| Shibboleth direct SAML | Institution requires direct SAML SP integration and forbids Cognito | High | High | Usually acceptable to skip if Cognito federation works | Avoid unless required |

Recommended SSO priority:

| Priority | Capability | Required for launch? | Reason |
|---:|---|---|---|
| 1 | Keep current local auth | Yes | Needed for development and fallback |
| 2 | Add Cognito production auth | Yes for production | Gives hosted login, production JWTs, and SSO broker foundation |
| 3 | Add Okta through Cognito | No | Customer-driven corporate SSO |
| 4 | Add Shibboleth through Cognito | No | Customer-driven university/research/government SSO |
| 5 | Direct SAML | No | Only if a customer forbids Cognito federation |

Recommended auth architecture:

```text
Insightella frontend
  |
  v
Cognito Hosted UI
  |
  +--> Cognito local users if needed
  +--> Google/Gmail via Cognito if needed
  +--> Okta OIDC/SAML
  +--> Shibboleth SAML

Cognito JWT
  |
  v
FastAPI validates token using Cognito JWKS
```

What this means for Insightella:

- The app supports two auth modes: `local` and `cognito`.
- Local username/password and current direct Google/Gmail OAuth remain for development/fallback.
- Cognito becomes the production auth provider.
- In production, Google/Gmail login should be configured as a Cognito identity provider, so Cognito still issues the JWT.
- FastAPI validates Cognito JWTs in production.
- Okta and Shibboleth do not need separate app auth implementations when federated into Cognito.
- If no customer requires Okta/Shibboleth, Cognito-only production auth is enough.

## SSO Decision Logic

Use this rule:

| Requirement | Best choice |
|---|---|
| Local development | Current JWT auth |
| AWS-hosted production login | Cognito |
| Corporate customer with Okta | Okta federated into Cognito |
| University/research customer with Shibboleth | Shibboleth federated into Cognito |
| Customer forbids Cognito | Direct Okta OIDC or direct SAML, with higher implementation cost |

Avoid direct SAML in FastAPI unless required. SAML introduces certificate handling, metadata refresh, XML signature validation, ACS endpoints, logout behavior, and provider-specific attribute mapping. Cognito keeps Insightella focused on validating one JWT issuer.

## Optional Enterprise SSO Providers

Okta and Shibboleth are not mandatory after Cognito. Cognito is the production auth layer. Okta and Shibboleth are optional identity providers that can be connected to Cognito when a customer requires them.

Default production auth:

```text
User -> Cognito Hosted UI -> Insightella
```

Enterprise SSO when needed:

```text
Okta -> Cognito -> Insightella
Shibboleth -> Cognito -> Insightella
```

When to use each option:

| Provider | Use when | If we do not use it |
|---|---|---|
| Cognito only | We need production login, hosted auth, JWTs, and basic user management | This is enough for normal production users who do not require company/university SSO |
| Okta through Cognito | A corporate customer requires employees to log in with Okta | Corporate Okta users must use a separate Cognito/local account, which may block enterprise sales |
| Shibboleth through Cognito | A university, research org, or government institution requires Shibboleth/SAML federation | Those institutions may not be able to use Insightella with their existing identity system |

Recommendation:

- Implement Cognito first.
- Do not implement Okta until there is a corporate SSO requirement.
- Do not implement Shibboleth until there is an institution/research/government SSO requirement.
- Keep Okta and Shibboleth as customer-driven roadmap items, not mandatory launch blockers.

## Dual Auth Strategy

Do not remove the current local authentication system. Keep two auth modes and select the mode by environment.

```text
Development:
  AUTH_PROVIDER=local
  Local username/password login
  Google/Gmail OAuth login
  App-issued JWT

Production:
  AUTH_PROVIDER=cognito
  Cognito Hosted UI
  Cognito-issued JWT
  Optional Google/Gmail login through Cognito
```

Recommended frontend setting:

```text
NEXT_PUBLIC_AUTH_PROVIDER=local
NEXT_PUBLIC_AUTH_PROVIDER=cognito
```

Why this is the right approach:

- Local development remains simple.
- Production gets enterprise-ready authentication.
- Existing local auth does not need to be deleted.
- Rollback is easier if production SSO has an issue.
- Okta and Shibboleth can be added behind Cognito without creating separate app-side SSO implementations.

Auth behavior by environment:

| Environment | Auth provider | User experience | Backend token validation |
|---|---|---|---|
| Local development | Local | Current login/signup forms | Validate app-issued JWT |
| Staging without SSO | Local or Cognito | Depends on test goal | Validate selected provider token |
| Production | Cognito | Cognito Hosted UI / SSO login | Validate Cognito JWT using JWKS |
| Enterprise Okta | Cognito broker | Okta login through Cognito | Validate Cognito JWT |
| Enterprise Shibboleth | Cognito broker | Shibboleth login through Cognito | Validate Cognito JWT |

Recommended provider strategy:

```text
Insightella app supports:
  local
  cognito

Cognito federates:
  Google/Gmail if needed
  Okta
  Shibboleth
```

This keeps the application auth model simple: the app only needs to understand local JWTs in development and Cognito JWTs in production. Google/Gmail, Okta, and Shibboleth remain identity-provider configuration in Cognito, not separate production application integrations.

Implementation principles:

- Keep current local auth for development and fallback.
- Add Cognito as the production auth provider.
- Keep the existing `Authorization: Bearer` API contract.
- Keep thread/user ownership checks behind the existing user-resolution boundary.
- Map Cognito identity to the app's internal user identity on first login.
- Prefer Cognito `sub` as the stable external identity and email as display/contact information.
- Add group/role mapping later only when authorization roles are needed.

## Login and Security Model

This section defines the expected login behavior and security controls for local development, EC2 production-lite, and managed production.

### Current Login Architecture

```mermaid
flowchart TD
    USER["User"]
    FE["Next.js login UI"]
    API["FastAPI auth routes"]
    LOCAL["Local email or username password login"]
    LOCALAUTH["FastAPI authenticates user"]
    APPVERIFY["App email verification"]
    APPRESET["App password reset"]
    GOOGLE["Google OAuth"]
    SESSION["AsyncSessionManager"]
    DB["SQLite users and auth identities"]
    EMAIL["SMTP email service"]
    JWT["App-issued JWT"]
    APP["Workspace and API calls"]

    USER --> FE
    FE --> API
    API --> LOCAL
    LOCAL --> LOCALAUTH
    LOCAL --> APPVERIFY
    LOCAL --> APPRESET
    API --> GOOGLE
    LOCALAUTH --> SESSION
    APPVERIFY --> SESSION
    APPRESET --> SESSION
    GOOGLE --> SESSION
    SESSION --> DB
    API --> EMAIL
    SESSION --> JWT
    JWT --> FE
    FE --> APP
```

Current login architecture notes:

- The current app supports local email/username password login.
- The current app owns local email verification and password reset.
- The current app supports direct Google/Gmail OAuth.
- Both successful login paths create or resolve a local app user.
- Both successful login paths result in an app-issued JWT.
- The frontend sends that JWT to REST APIs, uploads, and WebSocket flows.
- Email verification and password reset use the app's email/SMTP flow in local auth mode.

### Current Login Flow

```mermaid
flowchart TD
    START["User opens login page"]
    CHOICE{"Login method"}

    EMAILLOGIN["Email or username password login"]
    CHECKPASS["FastAPI validates credentials"]
    VERIFYEMAIL["App email verification if required"]
    RESETPASS["App password reset if requested"]
    EMAILOK["Local user authenticated"]

    GOOGLELOGIN["Sign in with Google"]
    GOOGLEVERIFY["Google verifies Gmail account"]
    GOOGLEUSER["FastAPI creates or updates app user"]

    ISSUEJWT["Backend issues app JWT"]
    STOREJWT["Frontend stores token"]
    REQUESTS["API and WebSocket requests use Bearer token"]
    OWNER["Backend checks user and thread ownership"]
    WORKSPACE["Workspace opens"]

    START --> CHOICE
    CHOICE --> EMAILLOGIN
    CHOICE --> GOOGLELOGIN
    EMAILLOGIN --> CHECKPASS
    EMAILLOGIN --> RESETPASS
    CHECKPASS --> VERIFYEMAIL
    VERIFYEMAIL --> EMAILOK
    RESETPASS --> EMAILLOGIN
    EMAILOK --> ISSUEJWT
    GOOGLELOGIN --> GOOGLEVERIFY
    GOOGLEVERIFY --> GOOGLEUSER
    GOOGLEUSER --> ISSUEJWT
    ISSUEJWT --> STOREJWT
    STOREJWT --> REQUESTS
    REQUESTS --> OWNER
    OWNER --> WORKSPACE
```

Current flow notes:

- In local auth mode, the backend owns password validation, email verification, password reset, and JWT issuance.
- In current Google/Gmail OAuth mode, Google verifies the account, then FastAPI creates or updates the local app user and issues the app JWT.
- This current flow is useful for development and fallback, but production should move token issuance to Cognito.

### Cognito Login Architecture

```mermaid
flowchart TD
    USER["User"]
    FE["Next.js login UI"]
    COGUI["Cognito Hosted UI"]
    COG["Cognito User Pool"]
    COGLOCAL["Cognito email or username password login"]
    COGAUTH["Cognito authenticates user"]
    VERIFY["Cognito email verification"]
    RESET["Cognito password reset"]
    GOOGLE["Google/Gmail IdP"]
    OKTA["Optional Okta IdP"]
    SHIB["Optional Shibboleth IdP"]
    JWT["Cognito-issued JWT"]
    API["FastAPI backend"]
    JWKS["Cognito JWKS"]
    PROFILE["Internal user profile mapping"]
    APP["Workspace and API calls"]

    USER --> FE
    FE --> COGUI
    COGUI --> COG
    COGUI --> COGLOCAL
    COGLOCAL --> COGAUTH
    COGLOCAL --> VERIFY
    COGLOCAL --> RESET
    COGAUTH --> COG
    VERIFY --> COG
    RESET --> COG
    COGUI --> GOOGLE
    COGUI --> OKTA
    COGUI --> SHIB
    GOOGLE --> COG
    OKTA --> COG
    SHIB --> COG
    COG --> JWT
    JWT --> FE
    FE --> APP
    APP --> API
    API --> JWKS
    API --> PROFILE
```

Cognito architecture notes:

- Cognito becomes the production token issuer.
- Cognito can own production email/username password login and authentication.
- Cognito can own production email verification and password reset.
- Google/Gmail can be configured inside Cognito for production Google login.
- Okta and Shibboleth remain optional IdPs connected to Cognito only when required.
- FastAPI validates Cognito JWTs using Cognito issuer and JWKS.
- FastAPI does not need to parse Google, Okta, or Shibboleth tokens directly in this model.

### Cognito Login Flow

```mermaid
flowchart TD
    START["User opens login page"]
    MODE{"AUTH_PROVIDER"}
    LOCAL["Use current local login"]
    REDIRECT["Redirect to Cognito Hosted UI"]
    METHOD{"Cognito sign-in method"}

    COGEMAIL["Cognito email or username password login"]
    COGVERIFY["Cognito email verification if required"]
    COGRESET["Cognito password reset if requested"]
    COGGOOGLE["Google/Gmail through Cognito"]
    COGSSO["Optional Okta or Shibboleth"]

    AUTH["Cognito authenticates user"]
    TOKEN["Cognito issues JWT"]
    CALLBACK["Redirect back to Insightella"]
    STORE["Frontend stores or uses token"]
    APIREQ["API and WebSocket requests use Bearer token"]
    VALIDATE["FastAPI validates JWT with Cognito JWKS"]
    MAP["Map Cognito identity to app user"]
    OWNER["Check user and thread ownership"]
    WORKSPACE["Workspace opens"]

    START --> MODE
    MODE --> LOCAL
    MODE --> REDIRECT
    REDIRECT --> METHOD
    METHOD --> COGEMAIL
    METHOD --> COGGOOGLE
    METHOD --> COGSSO
    COGEMAIL --> COGVERIFY
    COGEMAIL --> COGRESET
    COGVERIFY --> AUTH
    COGRESET --> COGEMAIL
    COGGOOGLE --> AUTH
    COGSSO --> AUTH
    AUTH --> TOKEN
    TOKEN --> CALLBACK
    CALLBACK --> STORE
    STORE --> APIREQ
    APIREQ --> VALIDATE
    VALIDATE --> MAP
    MAP --> OWNER
    OWNER --> WORKSPACE
```

Cognito flow notes:

- `AUTH_PROVIDER=local` keeps the current local login path.
- `AUTH_PROVIDER=cognito` sends production users to Cognito Hosted UI.
- Cognito can handle email/password, email verification, password reset, Google/Gmail, and optional enterprise IdPs.
- The backend receives a Cognito JWT and validates it before allowing API, upload, or WebSocket access.

### Login Modes

| Mode | Environment | Login experience | Token issuer | Backend validation |
|---|---|---|---|---|
| Local auth | Local development | Current username/password login | Insightella backend | App JWT secret |
| Direct Google/Gmail OAuth | Current app and local/staging fallback | Google login, then app-issued JWT | Insightella backend after Google verification | App JWT secret |
| Google/Gmail via Cognito | Production Google login | Google login through Cognito Hosted UI | AWS Cognito after Google federation | Cognito issuer and JWKS |
| Cognito auth | Staging/production | Cognito Hosted UI | AWS Cognito | Cognito issuer and JWKS |
| Okta SSO | Optional enterprise | Okta login through Cognito | AWS Cognito after federation | Cognito issuer and JWKS |
| Shibboleth SSO | Optional institution SSO | Shibboleth login through Cognito | AWS Cognito after federation | Cognito issuer and JWKS |

The backend should continue to receive tokens through:

```text
Authorization: Bearer <token>
```

This keeps API calls, uploads, and WebSocket authentication consistent across local and production modes.

### Auth Feature Behavior

| Feature | Current local auth | Cognito production auth |
|---|---|---|
| Email/password login | Yes, through current FastAPI auth | Yes, if enabled in Cognito |
| Email verification | Yes, current app flow | Yes, Cognito should handle verification |
| Password reset | Yes, current app flow | Yes, Cognito should handle password reset |
| Gmail/Google login | Yes, current direct Google OAuth | Yes, if Google is configured as a Cognito identity provider |
| JWT used by backend | App-issued JWT | Cognito-issued JWT |

Recommended behavior:

```text
Development:
  current email/password login
  current email verification
  current password reset
  current Gmail/Google OAuth
  app-issued JWT

Production:
  Cognito email/password login if needed
  Cognito email verification
  Cognito password reset
  Google/Gmail login through Cognito if needed
  Cognito-issued JWT
```

In production with Cognito, Cognito should own the primary email verification and password reset flows. The current app-owned email verification and password reset flows should remain available for local auth mode and fallback use.

### Local Login Flow

```text
User -> Insightella login form -> FastAPI auth endpoint
     -> backend validates username/password
     -> backend issues app JWT
     -> frontend sends app JWT on API/WebSocket requests
```

Current direct Google/Gmail OAuth flow:

```text
User -> Sign in with Google
     -> Google OAuth verifies Gmail/Google account
     -> FastAPI creates or updates local app user
     -> backend issues app JWT
     -> frontend sends app JWT on API/WebSocket requests
```

Use this for:

- local development
- offline testing
- fallback/staging scenarios where Cognito is not enabled

Do not use local auth as the long-term enterprise production identity system.

### Cognito Production Login Flow

```text
User -> Insightella login page -> Cognito Hosted UI
     -> Cognito authenticates user
     -> Cognito redirects back to Insightella
     -> frontend stores/uses Cognito token
     -> FastAPI validates Cognito JWT
     -> app maps Cognito identity to internal user identity
```

Use this for:

- production login
- hosted auth
- MFA/password policy support
- production Google/Gmail login through Cognito
- future Okta/Shibboleth federation

Production Google/Gmail through Cognito:

```text
User -> Cognito Hosted UI
     -> Continue with Google
     -> Google verifies Gmail/Google account
     -> Cognito receives Google identity
     -> Cognito issues Cognito JWT
     -> FastAPI validates Cognito JWT
```

### Enterprise SSO Flow

```text
Corporate/institution IdP -> Cognito -> Insightella
```

For Okta:

```text
Okta -> Cognito -> Cognito JWT -> FastAPI
```

For Shibboleth:

```text
Shibboleth SAML -> Cognito -> Cognito JWT -> FastAPI
```

FastAPI should still validate only Cognito JWTs. It should not parse Okta SAML or Shibboleth SAML directly unless a customer explicitly forbids Cognito federation.

### Identity Mapping

Recommended identity mapping:

| Claim/source | Use |
|---|---|
| Cognito `sub` | Stable external identity |
| email | Display/contact and optional user lookup |
| `cognito:username` | Provider username/debugging |
| groups | Optional role mapping |
| internal user ID/username | Existing thread/session ownership |

Rules:

- Do not rely on email as the only permanent user identifier if Cognito `sub` is available.
- Keep internal ownership checks stable even if the user's email changes.
- Create or link the local app user profile on first Cognito login.
- Preserve thread/session ownership semantics.

### Token Handling

Requirements:

- Validate token signature.
- Validate issuer.
- Validate audience/client ID.
- Validate expiry.
- Validate token use when applicable.
- Reject missing, invalid, expired, or mismatched tokens in production.
- Keep WebSocket token validation equivalent to REST token validation.

Recommended behavior:

| Case | Behavior |
|---|---|
| Missing token in production | Reject request |
| Expired token | Redirect frontend to login or refresh if refresh flow exists |
| Invalid issuer/audience | Reject request |
| Valid token but wrong thread owner | Deny access |
| Local development without strict auth | Allow configured local fallback only if explicitly enabled |

### Security Controls

Required for EC2 production-lite:

- HTTPS only.
- Secure reverse proxy configuration.
- WebSocket upgrade support.
- Restricted SSH or SSM Session Manager.
- Secrets outside git.
- EBS encryption.
- Daily EBS snapshots.
- CloudWatch logs and disk/CPU alarms.
- Auth rate limiting or proxy/WAF-level protection.

Required for managed production:

- Cognito production auth.
- Secrets Manager or SSM for secrets/config.
- RDS encryption and backups.
- S3 encryption and lifecycle policy.
- ECS task roles with least privilege.
- CloudWatch logs and alarms.
- ALB HTTPS with ACM.
- WAF when public production traffic begins.
- Audit events for login, upload, database connection test, and session deletion.

### Logout and Deprovisioning

Logout behavior:

- Local mode clears the local app token.
- Cognito mode should redirect to Cognito logout and then return to the app login page.
- Frontend should clear local token storage after logout.

Deprovisioning behavior:

- Local users are disabled/deleted inside Insightella.
- Cognito users are disabled/deleted in Cognito.
- Okta/Shibboleth users should be deprovisioned in the upstream IdP.
- On next login attempt, deprovisioned enterprise users should fail at the IdP/Cognito layer.

### Login and Logout Feature Plan

| Feature | Priority | Why |
|---|---|---|
| Auth mode switch | Now | Enables `local` for development and `cognito` for production |
| Cognito login redirect | Now | Required for production login |
| Cognito callback handling | Now | Required after Cognito Hosted UI authentication |
| Clear local logout | Now | Required for current local auth |
| Cognito logout redirect | Now | Required to end Cognito session cleanly |
| Frontend token clearing | Now | Prevents stale local/session storage tokens |
| Token expiry handling | Now | Expired token should redirect to login cleanly |
| `/auth/me` normalized profile | Now | Frontend needs consistent user profile across local and Cognito auth |
| WebSocket auth failure handling | Now | Streaming chat/EDA should fail cleanly when auth expires |
| Google/Gmail through Cognito | Now if production Google login is needed | Preserves Gmail login experience under Cognito-issued JWTs |
| Group/role mapping | Later | Needed when admin/analyst/viewer roles are introduced |
| MFA | Later or Cognito policy | Cognito can enforce MFA without custom app ownership |
| Enterprise single logout | Later | Useful for Okta/Shibboleth, not required for first launch |
| Audit login/logout events | Later but recommended | Useful for enterprise compliance and support |

Minimum production login/logout checklist:

```text
1. Login redirects to Cognito when AUTH_PROVIDER=cognito.
2. Cognito callback returns user to Insightella.
3. App stores or uses Cognito token.
4. API requests send Authorization: Bearer <token>.
5. Backend validates Cognito JWT.
6. /auth/me returns a normalized user profile.
7. Logout clears frontend token storage.
8. Logout redirects to Cognito logout URL.
9. Expired token redirects user to login.
10. WebSocket auth failure is handled cleanly.
```

### Security Acceptance Criteria

- Local development auth still works.
- Production auth uses Cognito.
- Invalid JWTs are rejected.
- Expired JWTs are rejected.
- WebSocket auth is enforced.
- Logout clears local frontend token state.
- Cognito logout redirects correctly.
- `/auth/me` works consistently for local and Cognito auth.
- Users cannot access threads they do not own.
- Secrets are not committed to git or baked into images.
- HTTPS is enforced.
- Backup and restore paths are documented.

## Rough Monthly Cost Ranges

These are planning estimates, not quotes. Pricing varies by region, traffic, storage, backups, public IPv4 usage, data transfer, log volume, and reserved/savings-plan choices. Use the AWS Pricing Calculator before purchase approval.

Assumption for rough numbers:

- Region: US East, N. Virginia style pricing.
- Linux containers.
- Low to moderate early traffic.
- No heavy data transfer.
- No enterprise support plan included.

### Required Services for Insightella: EC2 First Deployment

This is the recommended first AWS deployment for the current project.

| Service | Required? | Why Insightella needs it | Suggested starting configuration |
|---|---|---|---|
| EC2 | Yes | Runs both Next.js frontend and FastAPI backend containers | 1 Linux instance, start with `t3.medium` or `t3.large` |
| EBS gp3 | Yes | Persists `data/`, SQLite/session state, uploads, generated artifacts | Separate encrypted 100-300 GB volume mounted at `/opt/insightella/data` |
| EBS snapshots | Yes | Backup and recovery for app state | Daily snapshots, tested restore process |
| Elastic IP or DNS target | Yes if no load balancer | Stable public endpoint for the single EC2 instance | 1 public IPv4/Elastic IP for EC2-first setup |
| Route 53 | Recommended | Production domain routing | 1 hosted zone if AWS manages DNS |
| ACM certificate | Recommended | TLS certificate | Use with ALB later; for direct EC2 use Caddy/Certbot instead |
| Nginx or Caddy | Yes | HTTPS reverse proxy and WebSocket routing | Runs on EC2, routes frontend and `/api` traffic |
| CloudWatch | Recommended | Logs, CPU/disk/memory alarms | Basic logs plus disk and health alarms |
| Secrets Manager or SSM Parameter Store | Recommended | Keeps LLM/API/SMTP/auth secrets out of git | Store production env values |
| Cognito | Production auth | Production login and future SSO broker | Add when production auth is enabled |

### EC2 First Deployment Estimate

| Component | Example choice | Rough monthly range |
|---|---|---:|
| EC2 instance | `t3.medium` or `t3.large` | USD 30-65 |
| EBS gp3 data volume | 100-300 GB | USD 8-24 |
| EBS snapshots | Depends on changed data | USD 2-20 |
| Elastic IP / public IPv4 | Depends on AWS public IPv4 billing | USD 3-8 |
| CloudWatch logs/metrics | Low volume | USD 5-20 |
| Route 53 hosted zone | 1 hosted zone | About USD 1 |
| Secrets Manager or SSM | Small number of secrets | USD 0-10 |
| Cognito | Small early user base | Usually low at early stage |
| Data transfer | Low traffic | USD 0-25 |

Estimated EC2 total:

```text
EC2 staging/private beta without Cognito: USD 60-150/month
EC2 production-lite with Cognito:         USD 80-220/month
Larger EC2 private beta:                  USD 150-350/month
```

This is the lowest-friction path and is cost-effective while usage is small. It is also the closest fit to the current app because Insightella currently uses local-style app state.

For Insightella, the lower end assumes one modest EC2 instance, 100 GB EBS, low logs, low data transfer, and no ALB/RDS/S3. The upper end assumes a larger instance, larger EBS volume, more snapshots/logs, more data transfer, and production auth enabled.

### Optional EC2 Add-ons

| Service | When to add | Cost impact |
|---|---|---:|
| Application Load Balancer | Add when you want AWS-managed TLS, cleaner health checks, or later multi-instance migration | Adds fixed monthly cost plus usage |
| RDS PostgreSQL | Add before broad production usage or higher concurrency | Medium monthly cost |
| S3 | Add when uploaded CSVs/artifacts grow or need better durability | Low to medium depending on data volume |
| WAF | Add when public production traffic needs managed protection | Low to medium depending on rules/traffic |
| Redis/ElastiCache | Add if rate limiting/cache/session coordination must be shared | Medium monthly cost |

### Required Services for Managed Production Target

This is the later target once the product needs stronger scaling, deploys, and durability.

| Service | Required? | Why Insightella needs it | Suggested starting configuration |
|---|---|---|---|
| VPC | Yes | Network boundary for ALB, ECS, RDS, and private services | 2 public subnets, 2 private subnets across 2 AZs |
| ECS Fargate | Yes | Runs managed frontend and backend containers without managing servers | 1 frontend service, 1 backend service |
| ECR | Yes | Stores frontend and backend Docker images | 2 repositories: frontend and backend |
| Application Load Balancer | Yes | Public HTTPS entry point, routes frontend/API/WebSocket traffic | 1 internet-facing ALB with HTTPS listener |
| Target groups | Yes | Health checks and routing for frontend/backend services | Separate target groups for frontend and backend |
| RDS PostgreSQL | Yes | Replaces SQLite for users, sessions, metadata, auth identity links | Start single-AZ for staging, Multi-AZ for production SLA |
| S3 | Yes | Replaces local/EBS files for uploads, generated artifacts, user workspaces | 1 encrypted bucket with lifecycle policies |
| Secrets Manager or SSM | Yes | Stores JWT/Cognito/LLM/SMTP/database secrets outside containers | Use Secrets Manager for sensitive secrets, SSM for non-secret config |
| CloudWatch Logs | Yes | Centralized container logs for debugging and auditability | Log groups for frontend, backend, and ALB access logs if enabled |
| CloudWatch Alarms | Yes | Alerts for failures and capacity problems | 5xx, task restarts, CPU, memory, RDS storage, disk-like S3 growth |
| Cognito User Pool | Yes for production auth | Hosted login and JWT issuer for the app | 1 user pool, 1 app client, hosted UI enabled |
| Cognito federation | Optional/customer-driven | Connects Okta and Shibboleth without direct app-side SAML | Add only when a customer requires enterprise SSO |
| Route 53 | Recommended | DNS for app domain | `app.example.com` or environment-specific domains |
| ACM | Recommended | Managed TLS certificates for ALB | Certificate in the same region as ALB |
| IAM roles | Yes | Least-privilege access from ECS tasks to S3, logs, secrets | Separate task execution role and app task role |
| WAF | Optional but recommended | Protects public ALB from common abuse patterns | Add managed rules when production traffic is public |
| NAT Gateway | Optional/cost-sensitive | Allows private ECS tasks to reach internet APIs | Avoid initially if public-subnet ECS or VPC endpoints are acceptable |
| VPC endpoints | Optional/cost optimization | Private access to S3, ECR, CloudWatch, Secrets Manager | Add to reduce NAT dependency in private subnet design |

Recommended managed production shape:

```text
Route 53 + ACM
  -> Application Load Balancer
    -> ECS Fargate frontend service
    -> ECS Fargate backend service
      -> RDS PostgreSQL
      -> S3
      -> Secrets Manager / SSM
      -> CloudWatch
      -> Cognito JWT validation
```

Services that can wait until after the first managed release:

| Service | Why it can wait |
|---|---|
| WAF | Useful for public hardening, but not required to prove ECS/RDS/S3 deployment |
| NAT Gateway | Can be avoided initially with careful network design, but revisit for private subnet production |
| ElastiCache/Redis | Needed only if shared cache/rate limiting/session coordination becomes necessary |
| Multi-AZ RDS | Important for production SLA, but single-AZ is acceptable for staging/cost-controlled validation |
| OpenSearch or log analytics | CloudWatch logs are enough at first |

### Managed Production Estimate

| Component | Example choice | Rough monthly range |
|---|---|---:|
| ECS Fargate frontend/backend | 2-4 small always-on tasks | USD 70-250 |
| ECR | Small image storage | USD 1-10 |
| Application Load Balancer | 1 ALB plus usage | USD 20-40+ |
| RDS PostgreSQL | Small single-AZ instance plus storage | USD 60-180 |
| S3 | Uploads/artifacts | USD 5-50+ |
| Secrets Manager | Several secrets | USD 5-20 |
| CloudWatch | Logs, metrics, alarms | USD 10-50+ |
| Cognito | Depends on monthly active users and federation | USD 0-100+ early stage |
| NAT Gateway, if used | Per gateway plus data | USD 30-100+ |

Estimated managed production total:

```text
Lean managed production:   USD 250-600/month
Resilient production:      USD 600-1,500+/month
```

Cost control notes:

- Avoid NAT Gateway in the first managed setup if architecture allows it; NAT can become a meaningful fixed cost.
- Use Graviton/ARM where compatible.
- Start with single-AZ RDS for staging, then move production to Multi-AZ when uptime requirements justify the cost.
- Set CloudWatch log retention explicitly.
- Keep EBS/S3 lifecycle policies for old artifacts.
- Review costs weekly during the first month after launch.

Pricing references:

- [Amazon EC2 On-Demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/)
- [Amazon EBS pricing](https://aws.amazon.com/ebs/pricing/)
- [Elastic Load Balancing pricing](https://aws.amazon.com/elasticloadbalancing/pricing/)
- [Amazon RDS for PostgreSQL pricing](https://aws.amazon.com/rds/postgresql/pricing/)
- [Amazon Cognito pricing](https://aws.amazon.com/cognito/pricing/)
- [AWS Fargate pricing](https://aws.amazon.com/fargate/pricing/)
- [AWS Pricing Calculator](https://calculator.aws/)

## Phased Roadmap

This roadmap is split into three tracks so the team can move quickly without confusing the EC2-first launch with the later managed-production target.

```text
Track A: EC2-first deployment
Track B: Dual auth and enterprise SSO
Track C: Managed production migration
```

Recommended order:

```text
Phase 0 -> Phase 1 -> Phase 2 -> Phase 3 -> Phase 4
                         |
                         +-> Phase 5 -> Phase 6 -> Phase 7
                                      |
                                      +-> Phase 8 -> Phase 9
```

### Phase 0: Decisions and Baseline

Goal: lock the deployment and auth decisions before implementation starts.

Owner: engineering lead with product/management input.

Tasks:

- Confirm first AWS target: single EC2 with Docker Compose and encrypted EBS.
- Confirm long-term target: ECS Fargate, ALB, RDS PostgreSQL, S3, Cognito.
- Confirm auth strategy:
  - local auth for development
  - Cognito for production
  - Okta/Shibboleth federated into Cognito only if required
- Confirm environments:
  - local
  - staging
  - production
- Confirm domain strategy:
  - single domain with `/api` routing, or
  - separate app/API domains
- Confirm stable user identity strategy:
  - Cognito `sub` as external stable identity
  - email for display/contact
  - internal username/user ID retained for app ownership checks
- Draft production environment variable contract.

Deliverables:

- Approved deployment target.
- Approved auth target.
- Environment variable list.
- Domain/DNS decision.

Exit criteria:

- Team agrees that EC2 is the first deployment step.
- Team agrees that Cognito is production auth.
- No open blocker on domain, AWS account, or owner access.

### Phase 1: Containerize Insightella

Goal: make the app deployable the same way locally, on EC2, and later on ECS.

Owner: engineering.

Tasks:

- Add backend Dockerfile for FastAPI/Uvicorn.
- Add frontend Dockerfile for Next.js production runtime.
- Add `.dockerignore` files.
- Add `docker-compose.yml` for:
  - frontend
  - backend
  - mounted `/app/data` volume
  - optional PostgreSQL for future local testing
  - optional Redis for future shared rate limiting/cache testing
- Add health checks for frontend and backend.
- Ensure backend can read production env vars from container environment.
- Verify WebSocket chat works through container networking.
- Verify uploads write to the mounted data directory.

Deliverables:

- Dockerfiles.
- Docker Compose file.
- Container environment documentation.
- Local container run instructions.

Exit criteria:

- `docker compose up` runs frontend and backend locally.
- Login, session creation, upload, chat, EDA, and WebSocket streaming work locally.
- Data persists through container restart via mounted volume.

### Phase 2: EC2 Staging or Private Beta Deployment

Goal: launch a real AWS environment quickly with persistent storage and HTTPS.

Owner: DevOps/engineering.

Tasks:

- Create one EC2 instance.
- Attach encrypted `gp3` EBS volume.
- Mount EBS at `/opt/insightella/data`.
- Install Docker and Docker Compose.
- Deploy frontend and backend containers on the same instance.
- Configure Nginx or Caddy for:
  - HTTPS
  - frontend routing
  - `/api` routing to FastAPI
  - WebSocket upgrade headers
  - upload size limits
- Configure security group:
  - 443 open to users
  - 80 only for redirect/certificate flow
  - SSH restricted or replaced with SSM Session Manager
- Store production env values outside git.
- Configure CloudWatch logs and alarms.
- Configure daily EBS snapshots.
- Document restore process from snapshot.

Deliverables:

- Working EC2 staging/private beta URL.
- EBS-mounted data path.
- HTTPS reverse proxy config.
- Snapshot and restore runbook.
- Basic monitoring and log access.

Exit criteria:

- App is reachable over HTTPS.
- Frontend and backend run on the same EC2 instance in separate containers.
- Uploads, sessions, local auth, chat, and WebSockets work.
- EC2 reboot does not lose data.
- EBS snapshot restore process is documented and tested at least once.

Go/no-go decision after Phase 2:

- Continue on EC2 if usage is small and downtime risk is acceptable.
- Move to managed production track if multiple users, stronger uptime, or enterprise customer requirements are active.

### Phase 3: Dual Auth Foundation

Goal: support local auth in development and Cognito auth in production without removing the current implementation.

Owner: engineering.

Tasks:

- Add auth mode configuration:
  - `AUTH_PROVIDER=local`
  - `AUTH_PROVIDER=cognito`
  - `NEXT_PUBLIC_AUTH_PROVIDER=local`
  - `NEXT_PUBLIC_AUTH_PROVIDER=cognito`
- Keep current local username/password login for development.
- Keep current direct Google/Gmail OAuth for development/fallback if desired.
- Create Cognito User Pool.
- Create Cognito app client for the frontend.
- Configure Cognito Hosted UI domain.
- Configure callback URLs:
  - local development callback if needed
  - staging callback
  - production callback
- Configure logout URLs:
  - local development logout if needed
  - staging logout
  - production logout
- Add Cognito login redirect behavior when `AUTH_PROVIDER=cognito`.
- Add Cognito callback handling.
- Add Cognito logout redirect behavior.
- Ensure logout clears frontend token storage.
- Ensure expired tokens redirect to login cleanly.
- Configure Cognito sign-in options:
  - Cognito username/email users if needed
  - Google/Gmail as a Cognito identity provider if production Google login is needed
- Configure Google/Gmail federation in Cognito:
  - Google OAuth client ID/secret
  - authorized redirect URI from Cognito
  - scopes such as `openid`, `email`, and `profile`
  - attribute mapping for email, name, and provider subject
- Add production Cognito environment variables:
  - `COGNITO_REGION`
  - `COGNITO_USER_POOL_ID`
  - `COGNITO_CLIENT_ID`
  - `COGNITO_ISSUER`
  - `COGNITO_JWKS_URL`
  - `COGNITO_DOMAIN`
  - `COGNITO_REDIRECT_URI`
  - `COGNITO_LOGOUT_URI`
- Validate Cognito JWTs in production mode:
  - signature
  - issuer
  - audience/client ID
  - expiry
  - token use when applicable
- Map Cognito identity to internal app user identity:
  - use Cognito `sub` as stable external identity
  - use email for display/contact
  - preserve existing thread/session ownership behavior
- Preserve the existing `Authorization: Bearer` API contract.
- Keep WebSocket token validation equivalent to REST token validation.
- Handle WebSocket auth failures cleanly in the frontend.
- Ensure `/auth/me` returns a normalized user profile in both local and Cognito modes.
- Verify existing thread ownership checks still work.

Deliverables:

- Local auth mode still working.
- Cognito auth mode working in staging.
- Google/Gmail through Cognito working if production Google login is required.
- Auth mode environment documentation.
- First-login user mapping behavior documented.
- Cognito setup notes for user pool, app client, Hosted UI, Google provider, callback URLs, and logout URLs.
- Production login/logout checklist completed.

Exit criteria:

- Local development can use current auth.
- Staging/production can use Cognito.
- Cognito Hosted UI redirects back to Insightella correctly.
- Cognito logout redirects back to Insightella correctly.
- Frontend token storage is cleared on logout.
- Expired tokens redirect to login cleanly.
- Google/Gmail login through Cognito works if enabled.
- Invalid/expired Cognito tokens are rejected.
- Tokens with wrong issuer/audience are rejected.
- REST and WebSocket auth behave consistently.
- `/auth/me` returns a consistent profile in local and Cognito modes.
- Existing sessions and thread ownership checks remain correct.

### Phase 4: EC2 Production-Lite Hardening

Goal: make the EC2 deployment acceptable for controlled production or private beta while the managed target is prepared.

Owner: DevOps/engineering.

Tasks:

- Enable Cognito for production-like auth if required.
- Add production domain and HTTPS certificate flow.
- Add CloudWatch alarms for:
  - CPU
  - memory if agent is enabled
  - disk usage
  - app health endpoint
  - container restarts
- Add log retention policy.
- Confirm EBS snapshot schedule.
- Restrict instance access.
- Document deploy and rollback steps.
- Document known EC2 limitations.

Deliverables:

- Production-lite runbook.
- Monitoring dashboard or alarm list.
- Backup/restore instructions.
- Deployment/rollback instructions.

Exit criteria:

- Controlled production/private beta can run on EC2.
- Operational owner can restore service from backup.
- Team understands single-instance downtime risk.

### Phase 5: Optional Okta SSO Through Cognito

Goal: support corporate SSO when a customer requires Okta, without adding direct Okta auth logic to the app.

Owner: engineering plus customer/IT admin.

Preferred path:

- Okta to Cognito using OIDC when possible.
- Okta to Cognito using SAML if customer requires SAML.

Tasks:

- Create Okta application.
- Configure Cognito identity provider for Okta.
- Map attributes into Cognito claims:
  - email
  - name
  - groups if needed
- Test login and logout.
- Confirm user identity mapping in Insightella.
- Confirm group/role claims if authorization roles are enabled.

Deliverables:

- Okta SSO setup guide.
- Attribute mapping notes.
- Test user validation.

Exit criteria:

- Okta users can log in through Cognito.
- Insightella receives stable identity and email.
- No app-side Okta-specific auth branch is required.

Skip criteria:

- No current customer requires Okta.
- Cognito-only login is acceptable for production users.

### Phase 6: Optional Shibboleth SSO Through Cognito

Goal: support university/research/government SAML federation through Cognito when an institution requires it.

Owner: engineering plus institution IdP admin.

Tasks:

- Exchange SAML metadata with Shibboleth IdP administrator.
- Configure Cognito SAML identity provider.
- Map required attributes into Cognito claims:
  - stable user identifier, such as `eduPersonPrincipalName` if available
  - email
  - display name
  - affiliation/group claims if available
- Validate signing certificate and metadata refresh process.
- Test login, logout, and deprovisioning behavior.
- Confirm Insightella user identity mapping.

Deliverables:

- Shibboleth setup guide.
- Required SAML attributes list.
- Metadata/certificate owner notes.

Exit criteria:

- Shibboleth users can log in through Cognito.
- Required identity attributes are present.
- Stable user mapping is confirmed.

Skip criteria:

- No university/research/government customer requires Shibboleth.
- Cognito-only login is acceptable for current production users.

### Phase 7: Managed Production Foundation

Goal: prepare the AWS managed runtime without changing product behavior.

Owner: DevOps/engineering.

Tasks:

- Create VPC across two Availability Zones.
- Create public and private subnets.
- Create ECR repositories for frontend and backend images.
- Create ECS Fargate cluster.
- Create Application Load Balancer with HTTPS listener.
- Create frontend and backend ECS services.
- Create target groups and health checks.
- Add CloudWatch log groups.
- Add Secrets Manager/SSM configuration.
- Add IAM task execution role and app task role.

Deliverables:

- ECS foundation deployed.
- Frontend/backend services running.
- ALB routing working.
- Logs visible in CloudWatch.

Exit criteria:

- ECS deployment is reachable through ALB.
- Rolling deploy works.
- Failed tasks are replaced automatically.
- Secrets are not stored in images or git.

### Phase 8: RDS and S3 Migration

Goal: remove single-instance state dependency by moving durable state to managed services.

Owner: engineering.

Tasks:

- Add configurable database URL for app metadata.
- Move users, identities, sessions, messages, and metadata from SQLite to PostgreSQL.
- Create migration process from current SQLite data.
- Add S3-backed storage abstraction for:
  - uploaded CSVs
  - generated EDA outputs
  - thread workspace artifacts
  - persisted history artifacts if still file-based
- Keep local filesystem mode for development.
- Add backup and retention policies for RDS and S3.
- Test migration with staging data.

Deliverables:

- PostgreSQL-backed metadata/session storage.
- S3-backed workspace artifact storage.
- Migration runbook.
- Backup/retention policy.

Exit criteria:

- ECS tasks can be replaced without data loss.
- User sessions survive redeploys.
- Uploaded files survive redeploys.
- Migration from EC2/EBS data is tested.

### Phase 9: Authorization, Security, and Operations

Goal: make the platform manageable for real customers.

Owner: engineering, DevOps, and security stakeholders.

Tasks:

- Add role model if needed:
  - admin
  - analyst
  - viewer
- Map Cognito/Okta/Shibboleth groups to roles.
- Add audit logging for:
  - login
  - logout
  - upload
  - database connection test
  - session creation/deletion
- Add WAF rules for ALB when public production traffic starts.
- Add alarms for:
  - 5xx errors
  - high latency
  - ECS task restarts
  - RDS CPU/storage
  - failed auth spikes
- Add backup and restore runbook.
- Add incident rollback process.
- Add cost review checklist.

Deliverables:

- Role/group mapping design.
- Audit event list.
- Monitoring and alerting checklist.
- Backup and incident runbooks.

Exit criteria:

- Production has monitoring, backups, and access control.
- Admin can control access through IdP groups if roles are enabled.
- Deployment rollback is documented and tested.
- Cost review cadence is defined.

## Recommended Timeline

| Week | Focus | Output |
|---|---|---|
| 0 | Decisions and access | AWS access, domain decision, auth strategy, env contract |
| 1 | Containerization | Dockerfiles, compose file, local container validation |
| 2 | EC2 staging/private beta | HTTPS EC2 deployment with EBS persistence and snapshots |
| 3 | Dual auth foundation | Local auth remains, Cognito auth works in staging |
| 4 | EC2 production-lite hardening | Monitoring, backups, runbooks, rollback, production domain |
| 5 | Okta SSO if needed | Okta federation into Cognito and claim validation |
| 6 | Shibboleth SSO if needed | Shibboleth federation into Cognito and attribute validation |
| 7 | Managed production foundation | ECS, ECR, ALB, IAM, CloudWatch, Secrets Manager/SSM |
| 8 | RDS/S3 migration | PostgreSQL metadata and S3 workspace/artifact storage |
| 9 | Security and operations | Roles, WAF, audit logging, alerts, restore/rollback testing |

Timeline notes:

- Weeks 5 and 6 are customer-driven. If no enterprise SSO customer is waiting, Okta/Shibboleth can move later.
- Phases 7 and 8 can start earlier in parallel if a DevOps owner is available.
- EC2 production-lite is a stepping stone, not the long-term high-availability architecture.

## Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Single EC2 failure | App downtime until restore/replacement | EBS snapshots, documented restore process, later ECS/RDS/S3 migration |
| SQLite contention with concurrent users | Slow or failed writes | Move metadata/session DB to RDS PostgreSQL before broad production usage |
| Local/EBS file growth | Disk pressure and operational burden | Monitor EBS, set alarms, migrate artifacts/uploads to S3 |
| SSO provider differences | Delayed enterprise onboarding | Use Cognito as broker and standardize app-side JWT validation |
| Secret leakage | Security incident | Use Secrets Manager/SSM and avoid committing production env files |
| WebSocket proxy misconfiguration | Broken streaming chat | Test WebSocket upgrade through Nginx/Caddy and later ALB |

## Team Deliverables

| Deliverable | Owner | Output |
|---|---|---|
| Docker deployment package | Engineering | Dockerfiles, compose file, environment contract |
| EC2 infrastructure | DevOps/Engineering | EC2, EBS, security groups, HTTPS reverse proxy |
| Backup and restore runbook | DevOps/Engineering | Snapshot schedule and tested restore steps |
| Cognito integration | Engineering | Production auth with Cognito Hosted UI and JWT validation |
| Optional Okta/Shibboleth setup | Engineering + customer/IT admin | IdP configuration and attribute mapping only when required |
| Production migration | Engineering/DevOps | RDS, S3, ECS, monitoring, alarms |

## Management-Level Milestones

| Milestone | Success criteria |
|---|---|
| M1: Containerized app | App runs locally using Docker Compose |
| M2: EC2 staging/private beta | App runs on AWS over HTTPS with EBS persistence |
| M3: Production auth | Cognito login works and backend validates Cognito JWTs |
| M4: Optional enterprise SSO | Okta and/or Shibboleth users can log in through Cognito when required |
| M5: Durable production storage | RDS/S3 replace local SQLite/EBS dependency |
| M6: Managed production runtime | ECS Fargate deployment with monitoring and rollback |

## Final Recommendation

Use this path:

```text
Local development:
  current JWT auth + local storage

Staging:
  EC2 + Docker Compose + HTTPS

Production:
  ECS Fargate + ALB + RDS PostgreSQL + S3 + Secrets Manager + CloudWatch

Production auth:
  Cognito JWT validation

Enterprise SSO:
  optional Okta/Shibboleth federation through Cognito when required
```

This gives a fast near-term deployment while keeping the architecture aligned with enterprise SSO and production scaling.
