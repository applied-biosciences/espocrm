---
title: "Welcome & Introduction"
wiki_page_id: "page-overview-home"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
- [AGENTS.md](AGENTS.md)
- [LICENSE.txt](LICENSE.txt)
- [index.php](index.php)
- [composer.json](composer.json)
- [application/Espo/Resources/i18n/en_US/Admin.json](application/Espo/Resources/i18n/en_US/Admin.json)
- [install/core/i18n/en_US/install.json](install/core/i18n/en_US/install.json)
</details>

# Welcome & Introduction

NuriVoyage is a local travel management platform built as a fork of EspoCRM v10.0.11. The application provides a business-specific implementation for Nuri Travel, incorporating custom entities for itineraries, bookings, and traveller management. It maintains the core EspoCRM architecture while applying localized white-label branding and specific operational workflows.

Sources: [README.md:3-9](README.md#L3-L9), [CHANGELOG.md:5-10](CHANGELOG.md#L5-L10)

## System Architecture

The platform operates as a web application consisting of a single-page application (SPA) frontend and a REST API backend written in PHP. It uses a metadata-driven approach where JSON schemas define application parameters, entity structures, and layouts.

### Core Components
*  **Backend:** Developed in PHP (8.3 - 8.5) utilizing the Slim framework, Doctrine DBAL, and Monolog.
*  **Frontend:** A custom SPA framework partially written in TypeScript, utilizing Backbone.js and Underscore.js.
*  **Storage:** Supports local storage via MinIO (S3-compatible) and standard file system staging.
*  **Database:** Compatible with MySQL 8.0+, MariaDB 10.6+, or PostgreSQL 15+.

Sources: [README.md:144-149](README.md#L144-L149), [composer.json:10-50](composer.json#L10-L50), [README.md:175-185](README.md#L175-L185)

### Technical Stack Relationship

The following diagram illustrates the interaction between the primary service components in a local development environment.

```mermaid
flowchart TD
    User[User Browser] --> WebServer[Apache/Nginx]
    WebServer --> PHP[PHP-FPM / API]
    PHP --> MariaDB[(MariaDB)]
    PHP --> MinIO[MinIO Object Store]
    PHP --> Mailpit[Mailpit SMTP Capture]
    PHP --> WebSocket[WebSocket Server]
    Daemon[Espo Daemon] --> PHP
```

*The diagram represents the local Docker-based infrastructure used for development and testing.*

Sources: [README.md:38-55](README.md#L38-L55), [CHANGELOG.md:144-148](CHANGELOG.md#L144-L148)

## Feature Roadmap & Development Stages

NuriVoyage development follows a staged approach, with each stage adding specific travel management capabilities.

| Stage | Focus Area | Key Entities/Features |
| :--- | :--- | :--- |
| 1-3 | Foundation & Branding | Docker stack, local services, UTNT branding, cyan canvas (#C2F9FF). |
| 4-6 | Sales Pipeline | Enquiries, Leads, Quotes, and status markers. |
| 7 | Booking & Itineraries | `NvBooking`, multi-city stops, transfers, and traveller manifest. |
| 8-10 | Procurement & Finance | Product catalogue, POs, Invoices, and payment tracking. |
| 11-15 | Operations & Accounting | Commissions, Performance Reports, and Multi-currency support. |
| 16-19 | Governance & Scale | Workflow controls, Security Audit, API Clients, and Production checks. |

Sources: [README.md:82-138](README.md#L82-L138), [CHANGELOG.md:15-142](CHANGELOG.md#L15-L142)

## Local Development & Installation

The project uses a Docker-based environment to ensure consistency across development instances.

### Setup Procedure
1.  **Configure:** `scripts/local configure` creates the `.env` file from `.env.example`.
2.  **Start:** `scripts/local start` builds and launches containers, including a pinned MinIO source build.
3.  **Credentials:** `scripts/local credentials` generates local role usernames and passwords.
4.  **Verification:** `scripts/local smoke` executes synthetic integration tests for API, database, and storage health.

Sources: [README.md:20-30](README.md#L20-L30), [README.md:58-64](README.md#L58-L64)

### Server Requirements
For manual installation outside of Docker, the webserver must be configured to point to the `public/` directory with `mod_rewrite` enabled for Apache.

```apache
DocumentRoot /path/to/espocrm/public/
Alias /client/ /path/to/espocrm/client/

<Directory /path/to/espocrm/public/>
  AllowOverride All
</Directory>
```

Sources: [index.php:40-66](index.php#L40-L66)

## Licensing and Governance

NuriVoyage is licensed under the **GNU Affero General Public License version 3 (AGPLv3)**. This license requires that the source code for modified versions remains available to users interacting with the software over a network.

*  **Legal Notices:** All modified interfaces must retain the "EspoCRM" word and display appropriate legal notices.
*  **Security:** The project implements immutable security audit events and access reviews. Audit records are read-only for operational roles.
*  **Data Integrity:** Synthetic data is mandated for development. Credentials and production secrets must never be committed to the repository.

Sources: [LICENSE.txt:1-15](LICENSE.txt#L1-L15), [index.php:24-30](index.php#L24-L30), [CHANGELOG.md:65-72](CHANGELOG.md#L65-L72), [AGENTS.md:5-15](AGENTS.md#L5-L15)

## Conclusion

NuriVoyage transforms EspoCRM into a specialized travel management system through a modular, staged development process. By leveraging a metadata-driven architecture and a robust local Docker environment, it provides a scalable platform for managing complex travel itineraries, financial settlements, and passenger data while adhering to open-source compliance.

Sources: [README.md:3-6](README.md#L3-L6), [CHANGELOG.md:140-148](CHANGELOG.md#L140-L148)
