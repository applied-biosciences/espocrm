---
title: "Local Docker Setup"
wiki_page_id: "infrastructure-docker"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [tests/nurivoyage/smoke.py](tests/nurivoyage/smoke.py)
- [scripts/nurivoyage/credentials.py](scripts/nurivoyage/credentials.py)
- [composer.json](composer.json)
- [Gruntfile.js](Gruntfile.js)
- [AGENTS.md](AGENTS.md)
</details>

# Local Docker Setup

NuriVoyage provides a localized Docker-based development environment to manage travel operations. This setup bundles EspoCRM v10.0.11 with custom travel-management modules, supporting a full stack including MariaDB, MinIO for object storage, and Mailpit for email testing. The environment is designed for local acceptance testing and development before any AWS deployment occurs.

Sources: [README.md:1-15](README.md#L1-L15), [AGENTS.md:1-15](AGENTS.md#L1-L15)

## Architecture Overview

The local stack operates as a suite of containerized services orchestrated by Docker Compose. The core application is a Single Page Application (SPA) with a REST API backend written in PHP 8.3. It interfaces with MariaDB for relational data and MinIO (S3-compatible) for private document storage.

### Service Stack

The following diagram illustrates the relationship between the primary components of the local environment:

```mermaid
flowchart TD
    User[Web Browser] -->|Port 8080| CRM[EspoCRM / Apache]
    CRM -->|SQL| DB[(MariaDB)]
    CRM -->|S3 API| MinIO[MinIO Object Store]
    CRM -->|SMTP| Mailpit[Mailpit Email Capture]
    CRM -->|WS| Websocket[Websocket Server]
    Daemon[Espo Daemon] --> CRM
```

*The local architecture ensures all critical business logic and storage are contained within private Docker volumes.*
Sources: [README.md:17-40](README.md#L17-L40), [tests/nurivoyage/smoke.py:110-140](tests/nurivoyage/smoke.py#L110-L140)

## Prerequisites and Configuration

The local environment requires Docker Desktop/Engine with Compose v2, Git, and Python 3. The system consumes specific ports on the localhost to expose services.

| Port | Service | Purpose |
| :--- | :--- | :--- |
| 8080 | EspoCRM | Main Application Web UI and REST API |
| 8081 | WebSocket | Real-time notifications and updates |
| 8025 | Mailpit | Web UI for inspecting captured emails |
| 9000 | MinIO API | S3-compatible file storage API |
| 9001 | MinIO Console | Object storage management interface |

Sources: [README.md:17-25](README.md#L17-L25)

### Environment Initialization

Configuration is managed via a `.env` file generated from `.env.example`.
1. Run `scripts/local configure` to generate random local passwords and set file permissions to 0600.
2. The `DOCKER_SUBNET` defaults to `10.231.0.0/24` to avoid address pool exhaustion.
3. Access credentials for role-based users are generated into `.local/test-credentials.md`.

Sources: [README.md:27-45](README.md#L27-L45), [scripts/nurivoyage/credentials.py:5-15](scripts/nurivoyage/credentials.py#L5-L15)

## Local Management Operations

The `scripts/local` utility provides the primary interface for managing the lifecycle of the Docker stack.

### Deployment Commands

| Command | Action |
| :--- | :--- |
| `start` | Builds and starts containers, reconciles bootstrap settings, and rebuilds metadata. |
| `stop` | Stops containers while retaining data in Docker named volumes. |
| `health-check` | Verifies the status of all long-running services. |
| `bootstrap` | Reconciles local defaults, roles, and users without reseeding existing data. |
| `reset-local` | Destructive command that deletes all local volumes after confirmation. |

Sources: [README.md:46-65](README.md#L46-L65)

### Data Persistence and Backups

The setup uses Docker named volumes for MariaDB data, Espo runtime configuration, and MinIO objects. The `scripts/local backup` command creates a snapshot containing:
- SQL database dump (`database.sql`).
- Runtime and object storage archives (`volumes.tar.gz`).
- A `manifest.json` with SHA-256 checksums for integrity verification.

Sources: [README.md:66-75](README.md#L66-L75), [tests/nurivoyage/smoke.py:145-160](tests/nurivoyage/smoke.py#L145-L160)

## Testing and Verification

Automated "smoke tests" validate the integrity of the local setup. These tests are executed via `scripts/local smoke` and cover the entire lifecycle of the application.

```mermaid
sequenceDiagram
    participant Test as Smoke Script
    participant API as CRM API
    participant DB as MariaDB
    participant Storage as MinIO
    
    Test->>API: POST /Account (Create Customer)
    API->>DB: INSERT Record
    Test->>API: POST /Attachment (Upload Image)
    API->>Storage: PUT Object (S3)
    Test->>API: GET /Attachment/file (Download)
    Storage-->>Test: Verify Bytes
    Test->>API: PUT /Account (Update)
    Test->>API: DELETE /Attachment (Remove)
    API->>Storage: DELETE Object
```

*The smoke test ensures that database persistence, S3-compatible storage, and role-based access controls function as intended.*
Sources: [tests/nurivoyage/smoke.py:100-140](tests/nurivoyage/smoke.py#L100-L140), [README.md:85-95](README.md#L85-L95)

## Role-Based Access and Personas

NuriVoyage configures seven distinct roles to test multi-tenancy and permission boundaries. The System Administrator username is `admin@nuri.local`.

| Role | Access Scope |
| :--- | :--- |
| Management | Full visibility of all 19 travel modules and reporting. |
| Finance | Access to exchange rates, invoices, payments, and settlements. |
| Sales Agent | Creation/edit of customers and enquiries; visibility of own commissions. |
| Operations | Management of itineraries, travellers, and travel documents. |
| Hybrid Roles | Combined Sales and Operations functionality for commercial workflows. |

Sources: [scripts/nurivoyage/credentials.py:10-15](scripts/nurivoyage/credentials.py#L10-L15), [tests/nurivoyage/smoke.py:195-215](tests/nurivoyage/smoke.py#L195-L215)

## Development Guidelines

The local setup is governed by specific development rules to ensure stability:
- **Core Modification**: Do not edit EspoCRM core files unless unavoidable; use `custom/` directories.
- **Dependencies**: PHP versions are pinned between 8.3.0 and 8.5.0; MariaDB is pinned to 11.4.5.
- **Secrets**: Never commit `.env`, database exports, or runtime secrets to the repository.
- **Data**: Use only synthetic development data; never use real customer or passport information.

Sources: [AGENTS.md:1-12](AGENTS.md#L1-L12), [composer.json:5-10](composer.json#L5-L10)

The NuriVoyage local Docker setup facilitates a rapid, isolated development cycle. By leveraging containerized services and automated smoke testing, it ensures that travel-management features are fully validated against business requirements before promoting to cloud infrastructure.
