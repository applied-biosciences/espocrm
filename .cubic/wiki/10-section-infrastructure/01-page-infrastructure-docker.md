---
title: "Local Docker Setup & Administration"
wiki_page_id: "page-infrastructure-docker"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [AGENTS.md](AGENTS.md)
- [tests/nurivoyage/smoke.py](tests/nurivoyage/smoke.py)
- [scripts/nurivoyage/credentials.py](scripts/nurivoyage/credentials.py)
- [infrastructure/terraform/main.tf](infrastructure/terraform/main.tf)
- [CHANGELOG.md](CHANGELOG.md)
</details>

# Local Docker Setup & Administration

Local Docker Setup & Administration defines the containerized development environment for NuriVoyage, a local travel management platform based on EspoCRM. This system orchestrates multiple services including the CRM application, a MariaDB database, MinIO object storage, and Mailpit for email capture. It provides a standardized stack for developers to implement features across various development stages while ensuring data persistence and security boundaries.

The administration framework includes a suite of local scripts located in `scripts/local` that manage the lifecycle of the stack, including configuration, health monitoring, and automated integration testing. Developers use these tools to reconcile metadata changes, manage synthetic test data, and verify system integrity through smoke tests before committing code.
Sources: [README.md:1-20](README.md#L1-L20), [AGENTS.md:1-15](AGENTS.md#L1-L15)

## Architecture & Service Orchestration

The NuriVoyage local stack consists of six primary services managed via Docker Compose. The architecture ensures that the CRM backend, frontend SPA, and supporting infrastructure are isolated yet interconnected within a private Docker subnet.

### Component Overview

| Service | Purpose | Port(s) |
| :--- | :--- | :--- |
| **crm** | Apache/PHP process for EspoCRM application | 8080 |
| **db** | MariaDB 11.4.5 database for relational data | Internal |
| **minio** | AGPLv3 S3-compatible object storage for documents | 9000, 9001 |
| **mailpit** | SMTP capture and web interface for email testing | 1025, 8025 |
| **daemon** | Background scheduler for cron and jobs | Internal |
| **websocket** | WebSocket server for real-time notifications | 8081 |

Sources: [README.md:22-30](README.md#L22-L30), [CHANGELOG.md:160-165](CHANGELOG.md#L160-L165), [tests/nurivoyage/smoke.py:100-115](tests/nurivoyage/smoke.py#L100-L115)

### Service Relationship Diagram

The following diagram illustrates the network flow and service dependencies within the local environment.

```mermaid
flowchart TD
    User([Developer Browser]) -->|HTTP 8080| CRM[CRM Apache/PHP]
    User -->|HTTP 8025| Mailpit[Mailpit UI]
    User -->|HTTP 9001| MinIO_UI[MinIO Console]
    
    CRM -->|SQL| DB[(MariaDB)]
    CRM -->|S3 API| MinIO[MinIO Storage]
    CRM -->|SMTP 1025| Mailpit
    CRM -->|WAMP| WS[WebSocket Server]
    
    Daemon[Job Scheduler] -->|PHP| CRM
    MinIO_Init[MinIO Bootstrap] -->|Setup| MinIO
```

The diagram shows how the user interacts with various management interfaces while the CRM service acts as the central coordinator for data and storage.
Sources: [README.md:40-60](README.md#L40-L60), [tests/nurivoyage/smoke.py:90-130](tests/nurivoyage/smoke.py#L90-L130)

## Setup & Configuration

Installation requires Docker Desktop/Engine with Compose v2 and Python 3. The setup process is strictly controlled by local scripts to prevent credential leakage and environment drift.

### Initialization Sequence

1.  **Configure**: `scripts/local configure` generates a `.env` file from `.env.example`. This file contains random local passwords and is restricted to mode `0600`.
2.  **Start**: `scripts/local start` builds the environment. This step includes building MinIO from a pinned upstream source commit because community registry endpoints for the required version are no longer available.
3.  **Credentials**: `scripts/local credentials` generates a private sheet at `.local/test-credentials.md` containing the usernames and passwords for the seven system roles.

Sources: [README.md:25-45](README.md#L25-L45), [scripts/nurivoyage/credentials.py:5-20](scripts/nurivoyage/credentials.py#L5-L20)

### Security Constraints
*  **Local Binding**: All published ports bind to `127.0.0.1` by default.
*  **No Commits**: Files containing secrets, such as `.env` and `.local/test-credentials.md`, are explicitly ignored by Git.
*  **Networking**: `DOCKER_SUBNET` defaults to `10.231.0.0/24` to prevent address pool exhaustion on specific host hardware.
*  **Volume Persistence**: Docker named volumes persist database, MinIO, and Mailpit data. `custom/` directories are bind-mounted from the Git repository to allow immediate reflection of metadata changes.

Sources: [README.md:75-90](README.md#L75-L90), [AGENTS.md:8-12](AGENTS.md#L8-L12)

## Administrative Commands

The `scripts/local` utility provides a comprehensive administrative interface for managing the development lifecycle.

| Command | Action |
| :--- | :--- |
| `start` | Builds, starts containers, and performs a metadata rebuild. |
| `stop` | Stops containers while retaining all data volumes. |
| `health-check` | Validates that all services are responsive. |
| `smoke` | Runs full synthetic integration tests, including backup/restore cycles. |
| `backup` | Creates a snapshot in `backups/` with SQL, objects, and checksums. |
| `restore [path]` | Replaces current local data with a specific backup snapshot. |
| `bootstrap` | Reconciles local defaults, roles, and users without reseeding data. |
| `reset-local` | Destructive command that deletes all volumes; requires confirmation. |

Sources: [README.md:50-70](README.md#L50-L70), [tests/nurivoyage/smoke.py:10-25](tests/nurivoyage/smoke.py#L10-L25)

## Automated Testing & Health Monitoring

The system uses `tests/nurivoyage/smoke.py` to perform end-to-end synthetic checks. This script verifies the entire stack before any code is committed.

### Integration Test Flow

```mermaid
sequenceDiagram
    participant Script as Smoke Script
    participant Docker as Docker Compose
    participant API as CRM API
    participant Storage as MinIO
    
    Script->>Docker: up -d
    Docker-->>Script: Healthy
    Script->>API: POST /Account (Create Synthetic)
    API-->>Script: Account ID
    Script->>API: POST /Attachment (Upload Image)
    API->>Storage: Store Object
    Script->>Storage: Verify Private Access (403/404)
    Script->>Docker: restart minio
    Script->>API: GET /Attachment
    API-->>Script: Matching Bytes
```

The sequence demonstrates the verification of data persistence and authorized access to private storage objects during service interruptions.
Sources: [tests/nurivoyage/smoke.py:85-115](tests/nurivoyage/smoke.py#L85-L115)

### Monitoring and Logs
Administrators monitor system health using standard Docker Compose logging commands. Application-specific exceptions are found in `data/logs/*.log` within the CRM container.
*  **CRM**: `docker compose logs -f crm`
*  **Database**: `docker compose logs -f db`
*  **Object Store**: `docker compose logs -f minio`
*  **Jobs**: `docker compose logs -f daemon`

Sources: [README.md:110-125](README.md#L110-L125)

## Backup & Recovery

The backup system generates timestamps snapshots containing the MariaDB SQL dump and a compressed archive of all Docker volumes (MinIO objects, Mailpit files, and Espo runtime data).

### Restore Logic
The `restore` command performs a destructive replacement of current data. It stops writers, replaces volumes and the database, and validates the operation against a `manifest.json` file containing SHA-256 checksums. Snapshots do not modify the Git checkout state.
Sources: [README.md:65-75](README.md#L65-L75), [tests/nurivoyage/smoke.py:135-150](tests/nurivoyage/smoke.py#L135-L150)

## Conclusion
Local Docker Setup & Administration provides a rigorous, containerized framework for NuriVoyage development. By pinning service versions and utilizing standardized management scripts, the project maintains high environment parity and enables reliable automated testing across all development stages.
