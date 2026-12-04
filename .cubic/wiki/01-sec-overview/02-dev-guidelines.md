---
title: "Development Guidelines"
wiki_page_id: "dev-guidelines"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [README.md](README.md)
- [application/Espo/Tools/EntityManager/EntityManager.php](application/Espo/Tools/EntityManager/EntityManager.php)
- [Gruntfile.js](Gruntfile.js)
- [tests/nurivoyage/smoke.py](tests/nurivoyage/smoke.py)
- [tests/nurivoyage/stage3.py](tests/nurivoyage/stage3.py)
</details>

# Development Guidelines

These guidelines define the architectural standards, workflow rules, and technical constraints for developing the NuriVoyage travel management platform on the EspoCRM fork. The project emphasizes maintaining core integrity while extending functionality through supported custom resources and rigorous automated testing.

## Environment and Workflow Rules

Development occurs on specific stage-based branches. You must use `codex/nurivoyage-stage-1-2` for foundation work and `codex/nurivoyage-stage-3` (or subsequent stage branches) for UI and branding tasks. Do not modify the `master` branch directly.

### Core Integrity
You must avoid editing EspoCRM core files unless it is unavoidable. If you must edit the core, you must explain the reason and the impact on future upgrades first. Use the supported `custom/Espo/Custom` and `client/custom` directories for all extensions.
Sources: [AGENTS.md:6-8](AGENTS.md#L6-L8)

### Data and Security
*  **Credentials**: Never commit `.env` files, credentials, runtime configurations, or database exports.
*  **Synthetic Data**: Use only synthetic development data. You must never use production customer or passport data.
*  **AWS Constraints**: All Regional resources must reside in `eu-north-1`. Do not create Regional resources like Lambda or API Gateway outside this region.
Sources: [AGENTS.md:9-10](AGENTS.md#L9-L10), [AGENTS.md:32-35](AGENTS.md#L32-L35)

## Local Development Lifecycle

The project provides a `scripts/local` utility to manage the Docker-based development stack.

### Daily Operations
The following sequence diagram illustrates the standard local environment setup and verification flow:

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Script as scripts/local
    participant Docker as Docker Compose
    participant Env as .env File

    Dev->>Script: configure
    Script->>Env: Generate from .env.example
    Dev->>Script: start
    Script->>Docker: up -d
    Docker-->>Script: Containers Healthy
    Dev->>Script: smoke
    Script->>Dev: Validation Results
```

Sources: [README.md:16-20](README.md#L16-L20), [tests/nurivoyage/smoke.py:64-70](tests/nurivoyage/smoke.py#L64-L70)

### Build Commands
| Command | Description |
| :--- | :--- |
| `scripts/local configure` | Creates `.env` with random passwords and restricted permissions (0600). |
| `scripts/local start` | Builds/starts containers and reconciles bootstrap. |
| `scripts/local bootstrap` | Rebuilds metadata and reconciles supported config/templates. |
| `scripts/local smoke` | Runs synthetic integration tests and checks service health. |
| `scripts/local backup` | Creates a snapshot including SQL, MinIO, and Mailpit files. |
Sources: [README.md:23-24](README.md#L23-L24), [README.md:43-55](README.md#L43-L55)

## Backend Architecture

The backend follows SOLID principles and utilizes a metadata-driven approach for entity management.

### Entity Management
The `Espo\Tools\EntityManager\EntityManager` class handles the creation, update, and deletion of entity types. It utilizes a template system to generate custom controllers and resources.

```mermaid
flowchart TD
    A[EntityManager::create] --> B{Validations}
    B -->|Success| C[Generate Controller PHP]
    C --> D[Generate i18n JSON]
    D --> E[Set Metadata: scopes, entityDefs, clientDefs]
    E --> F[Process Create Hooks]
    F --> G[Rebuild DataManager]
```

Sources: [application/Espo/Tools/EntityManager/EntityManager.php:79-224](application/Espo/Tools/EntityManager/EntityManager.php#L79-L224)

### Extension Hooks
The system supports lifecycle hooks that execute during entity management operations. These are configured in application metadata:
*  `beforeUpdateHookClassNameList`
*  `updateHookClassNameList`
*  `createHookClassNameList`
*  `deleteHookClassNameList`
Sources: [application/Espo/Tools/EntityManager/EntityManager.php:511-549](application/Espo/Tools/EntityManager/EntityManager.php#L511-L549)

## Frontend and Asset Pipeline

The frontend is a single-page application (SPA). Development primarily involves modifying LESS files and custom JavaScript assets.

### Asset Building
Grunt manages the build pipeline, including LESS compilation and JavaScript bundling. 
*  **Themes**: Themes are located in `frontend/less/` and compiled to `client/css/espo/`.
*  **Branding**: Custom assets like the `plane.png` favicon and `utnt-logo.png` must be placed in `client/custom/branding/`.
Sources: [Gruntfile.js:68-85](Gruntfile.js#L68-L85), [tests/nurivoyage/stage3.py:64-67](tests/nurivoyage/stage3.py#L64-L67)

### Branding Constraints
For the NuriVoyage implementation, the following palette is mandatory:
*  **Canvas Background**: `#C2F9FF`
*  **Browser Theme/Accents**: `#C9A227` (Gold)
*  **Navigation/Controls**: Royal Blue
Sources: [AGENTS.md:4-5](AGENTS.md#L4-L5), [README.md:200-203](README.md#L200-L203)

## Testing and Quality Assurance

Automated tests are mandatory and must be run before any commit.

### Smoke Testing
The `smoke.py` script performs end-to-end checks on the local environment. It validates:
1.  **Service Health**: MariaDB, MinIO, WebSocket, and Cron.
2.  **Persistence**: Data remains after container restarts.
3.  **Security**: Role boundaries (e.g., Sales Agent cannot see `purchaseCost`).
4.  **Integration**: Email delivery to Mailpit.
Sources: [tests/nurivoyage/smoke.py:84-184](tests/nurivoyage/smoke.py#L84-L184)

### Testing Constraints
| Requirement | Detail |
| :--- | :--- |
| **Pre-commit** | Run `scripts/local smoke` and include result in commit message. |
| **UAT** | Automated tests do not replace Human UAT. UAT is pending until a human records completion. |
| **Email** | Local development must remain Mailpit-only. No external email is sent during tests. |
Sources: [AGENTS.md:11](AGENTS.md#L11), [AGENTS.md:17](AGENTS.md#L17), [README.md:237-240](README.md#L237-L240)

## Conclusion

Developing for NuriVoyage requires strict adherence to the stage-based workflow and regional AWS constraints. By leveraging the `EntityManager` for backend extensions and the `scripts/local` utility for lifecycle management, developers ensure a consistent, secure, and testable environment. Always verify changes using the provided smoke test suites before proceeding to human acceptance.
