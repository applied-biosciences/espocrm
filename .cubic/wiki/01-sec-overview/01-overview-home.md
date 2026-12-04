---
title: "Welcome to NuriVoyage"
wiki_page_id: "overview-home"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
- [AGENTS.md](AGENTS.md)
- [branding/README.md](branding/README.md)
- [scripts/nurivoyage/bootstrap.php](scripts/nurivoyage/bootstrap.php)
- [client/custom/nurivoyage-head.js](client/custom/nurivoyage-head.js)
- [tests/nurivoyage/release_1001.py](tests/nurivoyage/release_1001.py)
</details>

# Welcome to NuriVoyage

NuriVoyage is a local travel management platform built as a fork of EspoCRM v10.0.11. The system serves Nuri's Travel by providing specialized modules for travel enquiries, bookings, itineraries, and financial settlements. It uses a white-label branding system, custom role-based access controls, and local infrastructure powered by Docker.

The platform version `v10.0.11.00` reconciles the upstream EspoCRM baseline with custom NuriVoyage features including multi-city itinerary management, passport identity tracking, and automated commission calculations. Development follows a staged approach, with Stage 7 currently focus on booking and itinerary foundations.

Sources: [README.md:1-12](README.md#L1-L12), [CHANGELOG.md:3-8](CHANGELOG.md#L3-L8), [client/custom/nurivoyage-head.js:4](client/custom/nurivoyage-head.js#L4)

## System Architecture

NuriVoyage operates as a web application with a single-page application (SPA) frontend and a PHP REST API backend. The local development environment uses Docker Compose to orchestrate multiple services, including MariaDB for data, MinIO for private object storage, and Mailpit for local email capture.

### Service Stack

The following diagram illustrates the local service relationships and communication flows.

```mermaid
flowchart TD
    Client[Browser/SPA] -->|HTTPS 8080| CRM[EspoCRM/Apache]
    CRM -->|SQL| DB[(MariaDB)]
    CRM -->|S3 API| MinIO[MinIO Object Store]
    CRM -->|SMTP| Mailpit[Mailpit Email Capture]
    CRM -->|WS 8081| WSS[WebSocket Server]
    CRM -->|PHP| Daemon[Job Scheduler]
```

The CRM service acts as the central hub, managing API requests, file storage via MinIO, and communication via SMTP to Mailpit.

Sources: [README.md:14-25](README.md#L14-L25), [README.md:113-116](README.md#L113-L116), [scripts/nurivoyage/bootstrap.php:36-40](scripts/nurivoyage/bootstrap.php#L36-L40)

### Data Persistence
The system uses Docker named volumes to persist data across container restarts. Supported customizations are stored in `custom/` and `client/custom/` directories, which are bind-mounted to the CRM container.

Sources: [README.md:65-70](README.md#L65-L70)

## Visual Identity and Branding

NuriVoyage implements a custom visual theme defined in Stage 3. This theme overrides default EspoCRM styles to align with Nuri's Travel brand guidelines.

### Palette and Assets
| Element | Value | Usage |
| :--- | :--- | :--- |
| Web Canvas | #C2F9FF | Background color for all web pages |
| Primary Action | #123B7A | Royal blue for links and buttons |
| Theme Hint | #C9A227 | Gold browser theme-color and accents |
| Logo | utnt-logo.png | Company branding |
| Favicon | plane.png | Browser tab icon |

Sources: [branding/README.md:7-15](branding/README.md#L7-L15), [AGENTS.md:5-7](AGENTS.md#L5-L7)

The `client/custom/nurivoyage-head.js` script injects the version badge and ensures the viewport is configured for responsive access by removing upstream zoom restrictions.

Sources: [client/custom/nurivoyage-head.js:6-23](client/custom/nurivoyage-head.js#L6-L23)

## Access Control and Roles

The platform defines seven distinct authorization roles that govern access to travel and financial entities. Permissions are managed via ACL scopes within the `scripts/nurivoyage/bootstrap.php` file.

### Role Definitions
- **Sales Agent:** Focuses on enquiries, bookings, and customers. Sees only own commissions.
- **Operations:** Manages itineraries, flights, hotels, and travel documents.
- **Finance:** Administers purchase orders, supplier bills, and settlements. Has full visibility of commissions.
- **Management:** Has global visibility across all operational and financial dashboards.
- **System Administrator:** Manages users, email accounts, and system configuration.

Sources: [scripts/nurivoyage/bootstrap.php:97-111](scripts/nurivoyage/bootstrap.php#L97-L111), [scripts/nurivoyage/bootstrap.php:143-149](scripts/nurivoyage/bootstrap.php#L143-L149)

### Permission Logic

```mermaid
flowchart TD
    User[User Session] --> Role[Assigned Role]
    Role --> Scopes{ACL Scopes}
    Scopes -->|Read/Edit| Ops[Operational Data]
    Scopes -->|Read-Only| Audit[Security Audit]
    Scopes -->|Full Access| Mgmt[Governance Records]
    
    subgraph Restrictions
    Sales[Sales Agent] -.->|Read: Own| Comm[Commissions]
    Hybrid[Hybrid Role] -.->|Read/Edit| Proc[Procurement]
    end
```

Security audit events are immutable and read-only for most roles. Finance and Management roles administer governance checks and access reviews.

Sources: [scripts/nurivoyage/bootstrap.php:133-146](scripts/nurivoyage/bootstrap.php#L133-L146), [CHANGELOG.md:46-52](CHANGELOG.md#L46-L52)

## Core Entities and Modules

NuriVoyage introduces several custom entities (prefixed with `Nv`) to support travel management workflows.

### Entity Relationships
| Entity | Description |
| :--- | :--- |
| `NvEnquiry` | Initial lead and travel request capture. |
| `NvBooking` | The central record linking customers, itineraries, and quotes. |
| `NvItinerarySegment` | Individual segments of a trip (e.g., City Stops). |
| `NvTraveller` | Individual person records, including passport photos and documents. |
| `NvCommission` | Financial records for agent earnings. |
| `NvAgent` | Profiles for sales staff with commission rates. |

Sources: [scripts/nurivoyage/bootstrap.php:97-101](scripts/nurivoyage/bootstrap.php#L97-L101), [CHANGELOG.md:83-116](CHANGELOG.md#L83-L116)

### Itinerary Management
Stage 7 introduced a multi-city itinerary foundation. A `NvBooking` can have multiple `City Stops`. Each stop tracks:
- Arrival and departure dates.
- Associated transfers (Car, Bus, Plane, Train).
- Multiple hotel stays with check-in/out dates and costs.

Sources: [CHANGELOG.md:76-82](CHANGELOG.md#L76-L82), [README.md:204-209](README.md#L204-L209)

## Development and Deployment

The project enforces strict development rules to ensure stability and compatibility with future AWS deployments.

### Development Guidelines
1. **No Core Edits:** Modify `custom/Espo/Custom` or `client/custom` only; do not edit EspoCRM core.
2. **Pinned Versions:** Service versions (MariaDB 11.4.5, EspoCRM 10.0.11) are pinned in Compose and must not be upgraded silently.
3. **Synthetic Data:** Use only synthetic data for development and UAT; never use production passport data.
4. **AWS Region:** All regional resources must be created in `eu-north-1`.

Sources: [AGENTS.md:4-15](AGENTS.md#L4-L15), [AGENTS.md:38-40](AGENTS.md#L38-L40)

### Local Operations
The `scripts/local` utility manages the environment lifecycle:
- `scripts/local start`: Builds and starts the containers.
- `scripts/local smoke`: Runs integration tests for API, DB, and file storage.
- `scripts/local backup`: Creates snapshots of SQL data and MinIO objects.
- `scripts/local bootstrap`: Reconciles roles, users, and metadata.

Sources: [README.md:45-56](README.md#L45-L56)

## Summary
NuriVoyage provides a structured framework for travel agencies to manage the lifecycle of a booking from enquiry to commission settlement. By leveraging EspoCRM's metadata-driven architecture, it maintains a clean separation between core CRM functionality and custom travel business logic. The system is currently focused on Stage 7 features, providing a robust itinerary and traveller manifest foundation while preparing for future AWS infrastructure integration.

Sources: [README.md:202-212](README.md#L202-L212), [CHANGELOG.md:71-75](CHANGELOG.md#L71-L75)
