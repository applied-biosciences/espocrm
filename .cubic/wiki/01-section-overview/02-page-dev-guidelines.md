---
title: "Development Guidelines & Stages"
wiki_page_id: "page-dev-guidelines"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
- [tests/nurivoyage/smoke.py](tests/nurivoyage/smoke.py)
- [tests/nurivoyage/stage3.py](tests/nurivoyage/stage3.py)
- [application/Espo/Tools/EntityManager/EntityManager.php](application/Espo/Tools/EntityManager/EntityManager.php)
</details>

# Development Guidelines & Stages

NuriVoyage development follows a multi-stage roadmap on an EspoCRM fork to deliver travel management features. The project enforces strict isolation between development stages, mandatory automated smoke tests, and human User Acceptance Testing (UAT) before code merges.

Development occurs on feature-specific branches (e.g., `codex/nurivoyage-stage-3`). You must base new work on the specific approved commit of the previous stage. Developers must use the `custom/Espo/Custom` and `client/custom` directories to avoid modifying the EspoCRM core.

Sources: [AGENTS.md:3-8](AGENTS.md#L3-L8), [README.md:10-12](README.md#L10-L12)

## General Development Rules

The project establishes core constraints to maintain environment integrity and security:
*  **Core Preservation:** Do not edit EspoCRM core files unless unavoidable.
*  **Secrets Management:** Never commit credentials, `.env` files, or database exports to the repository.
*  **Data Integrity:** Use only synthetic development data; do not use real customer or passport data.
*  **Infrastructure:** Maintain Terraform files in `infrastructure/terraform` but do not perform AWS deployments during early stages.
*  **Storage:** Use Espo's storage interface with MinIO for local development and S3-compatible storage for later phases.

Sources: [AGENTS.md:9-18](AGENTS.md#L9-L18)

## Roadmap Stages

The development is divided into sequential stages, each adding specific functional modules to the CRM.

| Stage | Focus Area | Key Entities/Features |
| :--- | :--- | :--- |
| 1–2 | Local Foundation | Docker stack, MariaDB, MinIO, Seven roles, synthetic seed data. |
| 3 | Branding & UI | UTNT logo, cyan canvases, royal-blue controls, gold accents. |
| 4 | Leads & Enquiries | `NvEnquiry` source, destination, budget, and follow-up fields. |
| 5 | Travellers & Docs | Passport identity fields, travel document verification metadata. |
| 6 | Sales Pipeline | Quote numbers, option names, sales-pipeline labels. |
| 7 | Bookings & Itinerary | Itineraries, city stops, transfers, hotel stays, passport photos. |
| 8 | Product Catalogue | Supplier contacts, airline/hotel/activity product reusable rows. |
| 9 | Procurement | Purchase Order (PO) numbers, supplier references, confirmation lifecycle. |
| 10 | Finance & Payments | Invoices, deposits, payments, refunds, and allocation references. |
| 11 | Commissions | Commission numbers, frozen rule snapshots, approval/settlement. |

Sources: [CHANGELOG.md:12-117](CHANGELOG.md#L12-L117), [README.md:155-212](README.md#L155-L212)

### Itinerary and Booking Logic (Stage 7)
Stage 7 introduces a complex relationship model for bookings. A Booking acts as the central hub linking one Customer (billing account) to a Lead Traveller and multiple member Travellers. Itineraries consist of City Stops, where each stop links to specific transfers (Car, Bus, Plane, Train) and one or more hotel stays.

```mermaid
erDiagram
    CUSTOMER ||--o{ BOOKING : pays
    BOOKING ||--|| TRAVELLER : "has Lead"
    BOOKING ||--o{ TRAVELLER : manifest
    BOOKING ||--|| ITINERARY : follows
    ITINERARY ||--|{ CITY_STOP : contains
    CITY_STOP ||--o{ HOTEL : includes
    CITY_STOP ||--o{ TRANSFER : arrives_via
```

The diagram shows the hierarchical relationship from high-level customer accounts down to specific city-stop services.

Sources: [README.md:181-197](README.md#L181-L197), [CHANGELOG.md:83-93](CHANGELOG.md#L83-L93)

## Local Development Workflow

The `scripts/local` utility provides the primary interface for managing the development lifecycle.

### Command Execution Flow
When starting a local environment or preparing a commit, you must follow a specific sequence of commands to ensure metadata and assets are correctly reconciled.

```mermaid
flowchart TD
    Start[scripts/local configure] --> Build[scripts/local start]
    Build --> Bootstrap[scripts/local bootstrap]
    Bootstrap --> Smoke[scripts/local smoke]
    Smoke --> UAT[Human UAT Checklist]
    UAT --> Commit[Git Commit]
```

This flow ensures the local stack is healthy and custom metadata is published before testing.

Sources: [README.md:43-52](README.md#L43-L52), [README.md:162-166](README.md#L162-L166)

### Testing and Validation
Every stage requires automated smoke tests. The `smoke.py` script validates:
1.  **Service Health:** Docker container status and API availability.
2.  **Persistence:** Data survival after stack restarts.
3.  **Storage:** Authorized MinIO upload/download paths (verifying Sales cannot access private documents).
4.  **Role Boundaries:** API-level cost read/write denials for Sales and Operations roles.

Sources: [tests/nurivoyage/smoke.py:100-140](tests/nurivoyage/smoke.py#L100-L140), [tests/nurivoyage/smoke.py:180-210](tests/nurivoyage/smoke.py#L180-L210)

## Customization via Entity Manager

The `EntityManager` class manages the creation and modification of custom entities. It uses templates located in `application/Espo/Core/Templates` to generate files in the `custom/` directory.

### Entity Creation Process
When you create an entity, the system performs the following actions:
1.  **Namespace Setup:** Creates a controller in `Espo\Custom\Controllers`.
2.  **Translation:** Copies i18n JSON files from the template to `custom/Espo/Custom/Resources/i18n`.
3.  **Metadata Definition:** Sets `scopes`, `entityDefs`, and `clientDefs` in the metadata manager.
4.  **Layout Deployment:** Copies layout files to `custom/Espo/Custom/Resources/layouts`.

Sources: [application/Espo/Tools/EntityManager/EntityManager.php:97-158](application/Espo/Tools/EntityManager/EntityManager.php#L97-L158)

### Security and Role Configuration
The system uses seven distinct roles with defined boundaries. `Management` has broad visibility, while `Sales` and `Operations` have restricted access to financial fields like `purchaseCost` and `commissionAmount`.

| Role | Access Level |
| :--- | :--- |
| System Administrator | Full access, user management, system config. |
| Management | All modules readable, governance administration. |
| Finance | Financial records, commission approval, settlements. |
| Sales Agent | Lead/Customer management, own-commission visibility only. |
| Operations | Traveller/Itinerary management, no financial edit rights. |

Sources: [tests/nurivoyage/smoke.py:183-205](tests/nurivoyage/smoke.py#L183-L205), [CHANGELOG.md:45-47](CHANGELOG.md#L45-L47)

## Summary
NuriVoyage development is structured into 19 discrete stages that transform a baseline EspoCRM installation into a specialized travel management platform. By adhering to the `scripts/local` workflow and maintaining strict role-based access control (RBAC) in custom metadata, developers ensure a secure and stable path toward AWS production readiness.
