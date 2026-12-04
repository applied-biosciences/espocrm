---
title: "High-Level Architecture Overview"
wiki_page_id: "page-architecture-overview"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [index.php](index.php)
- [application/Espo/Core/Utils/ClientManager.php](application/Espo/Core/Utils/ClientManager.php)
- [application/Espo/Tools/EntityManager/EntityManager.php](application/Espo/Tools/EntityManager/EntityManager.php)
- [html/main.html](html/main.html)
- [composer.json](composer.json)
- [schema/metadata/app/client.json](schema/metadata/app/client.json)
</details>

# High-Level Architecture Overview

EspoCRM is a web application structured as a Single-Page Application (SPA) on the frontend with a REST API backend written in PHP. The system follows SOLID principles and utilizes a metadata-driven approach to define business logic, entities, and user interface layouts. This architecture enables extensive customization through JSON-based configuration without modifying the core codebase.

The platform operates within a Docker-based environment, coordinating several services including MariaDB for relational data, MinIO for S3-compatible object storage, and Mailpit for SMTP capture. The backend uses the Slim framework for routing and a custom ORM for data persistence.

Sources: [README.md:144-150](README.md#L144-L150), [README.md:200-210](README.md#L200-L210), [composer.json:19-21](composer.json#L19-L21)

## Frontend Architecture

The frontend is an SPA built on a custom framework utilizing nested views and service-based Dependency Injection (DI). It is partially written in TypeScript and renders primarily via Handlebars templates. The client-side application initializes by loading a minimal HTML shell and then fetches metadata and scripts to build the interface dynamically.

```mermaid
flowchart TD
    subgraph Browser
        HTML[main.html Shell] --> Loader[Require.js/Loader]
        Loader --> AppInit[App Initialization]
        AppInit --> View[Nested Views]
    end
    subgraph Server
        API[REST API /api/v1]
        Meta[Metadata Manager]
    end
    AppInit -- Fetch Config/Meta --> API
    API -- Return JSON --> AppInit
    View -- User Action --> API
```

The diagram shows the initialization flow from the initial HTML shell to the dynamic rendering of nested views via API interaction.
Sources: [README.md:214-216](README.md#L214-L216), [application/Espo/Core/Utils/ClientManager.php:57-60](application/Espo/Core/Utils/ClientManager.php#L57-L60), [html/main.html:20-40](html/main.html#L20-L40)

### Client Initialization
The `ClientManager` class renders the main HTML entry point (`html/main.html`). It injects critical configuration variables, such as the API URL, cache timestamps, and script lists, into the global application state. In [blocked: developer mode], it bypasses standard bundles to include individual source files for easier debugging.

Sources: [application/Espo/Core/Utils/ClientManager.php:143-170](application/Espo/Core/Utils/ClientManager.php#L143-L170), [application/Espo/Core/Utils/ClientManager.php:180-210](application/Espo/Core/Utils/ClientManager.php#L180-L210)

## Backend Architecture

The backend is built with PHP 8.3+ and employs a robust metadata system. The application lifecycle begins at the web server (Apache or Nginx), which routes requests to the public directory. The backend handles REST API calls, scheduled jobs (Cron), and WebSocket communications for real-time updates.

### System Components

| Component | Responsibility | Source Reference |
| :--- | :--- | :--- |
| **Slim Framework** | Provides PSR-7 compliant routing and middleware. | [composer.json:19-20](composer.json#L19-L20) |
| **Entity Manager** | Manages custom entity creation, fields, and relationships. | [application/Espo/Tools/EntityManager/EntityManager.php:50-60](application/Espo/Tools/EntityManager/EntityManager.php#L50-L60) |
| **Metadata** | Defines scopes, entity definitions, and client-side layouts. | [schema/metadata/app/metadata.json:1-10](schema/metadata/app/metadata.json#L1-L10) |
| **Client Manager** | Handles HTML rendering and security headers (CSP, HSTS). | [application/Espo/Core/Utils/ClientManager.php:83-110](application/Espo/Core/Utils/ClientManager.php#L83-L110) |
| **Doctrine DBAL** | Provides the database abstraction layer. | [composer.json:33](composer.json#L33) |

### Data Flow and Persistence
The system supports MySQL, MariaDB, and PostgreSQL. The `EntityManager` is responsible for translating metadata into physical database structures and application controllers. When a custom entity is created, the system generates the necessary PHP classes in the `custom/` directory to preserve upgradeability.

```mermaid
sequenceDiagram
    participant Admin as "Administrator"
    participant EM as "EntityManager"
    participant Meta as "Metadata File System"
    participant DB as "Database"
    participant Cache as "DataManager/Cache"

    Admin->>EM: Create Entity "NvBooking"
    EM->>Meta: Save JSON Defs (scopes, entityDefs)
    EM->>DB: Rebuild Schema (DDL)
    EM->>Cache: Clear & Rebuild Cache
    EM-->>Admin: Entity Created
```

The sequence diagram illustrates the steps involved when an administrator creates a new entity, highlighting the interaction between metadata, the database, and the cache system.
Sources: [application/Espo/Tools/EntityManager/EntityManager.php:75-100](application/Espo/Tools/EntityManager/EntityManager.php#L75-L100), [application/Espo/Tools/EntityManager/EntityManager.php:130-150](application/Espo/Tools/EntityManager/EntityManager.php#L130-L150), [README.md:154-158](README.md#L154-L158)

## Metadata and Customization

Metadata is the core of EspoCRM's extensibility. It is structured as JSON files located in `application/Espo/Resources/metadata` and can be overridden in the `custom/` directory.

### Metadata Categories
*  **Scopes:** Define the high-level modules (e.g., Accounts, Contacts).
*  **EntityDefs:** Specify database fields, types (Varchar, Bool, Currency), and relationships (Link, LinkMultiple).
*  **ClientDefs:** Define UI behavior, icons, and color schemes.
*  **Layouts:** Control the arrangement of fields in List, Detail, and Edit views.

Sources: [application/Espo/Resources/i18n/en_US/Admin.json:118-150](application/Espo/Resources/i18n/en_US/Admin.json#L118-L150), [application/Espo/Tools/EntityManager/EntityManager.php:165-185](application/Espo/Tools/EntityManager/EntityManager.php#L165-L185), [schema/metadata/app/client.json:1-10](schema/metadata/app/client.json#L1-L10)

## Security Implementation

The `ClientManager` implements defense-in-depth via HTTP security headers. It generates a unique cryptographic `nonce` for every request to support strict Content Security Policy (CSP) rules, preventing unauthorized script execution.

```php
// Security header injection in ClientManager.php
public function writeHeaders(Response $response, ?SecurityParams $params = null): void
{
    if ($this->config->get('clientSecurityHeadersDisabled')) {
        return;
    }
    $response->setHeader('X-Content-Type-Options', 'nosniff');
    $this->writeContentSecurityPolicyHeader($response, $params);
    $this->writeStrictTransportSecurityHeader($response);
}
```

Sources: [application/Espo/Core/Utils/ClientManager.php:83-110](application/Espo/Core/Utils/ClientManager.php#L83-L110)

## Summary

The EspoCRM architecture separates concerns by using a metadata-driven backend to serve a highly dynamic SPA frontend. This design allows the NuriVoyage fork to implement complex travel management features—such as multi-city itineraries and private document storage—using standard customization paths while maintaining compatibility with upstream releases.

Sources: [README.md:10-20](README.md#L10-L20), [CHANGELOG.md:10-25](CHANGELOG.md#L10-L25)
