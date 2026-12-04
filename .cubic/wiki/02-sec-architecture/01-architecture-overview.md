---
title: "System Architecture"
wiki_page_id: "architecture-overview"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [application/Espo/Core/Utils/ClientManager.php](application/Espo/Core/Utils/ClientManager.php)
- [application/Espo/Tools/EntityManager/EntityManager.php](application/Espo/Tools/EntityManager/EntityManager.php)
- [application/Espo/Tools/Layout/CustomLayoutService.php](application/Espo/Tools/Layout/CustomLayoutService.php)
- [composer.json](composer.json)
- [index.php](index.php)

</details>

# System Architecture

EspoCRM employs a decoupled web architecture consisting of a Single-Page Application (SPA) frontend and a RESTful API backend written in PHP. The system follows SOLID principles, utilizing dependency injection, interfaces, and static typing to manage complexity. The NuriVoyage fork specifically extends this architecture with localized travel management modules while maintaining upstream compatibility.

Sources: [README.md:154-157](README.md#L154-L157), [README.md:188-190](README.md#L188-L190), [composer.json](composer.json)

## High-Level Component Overview

The application functions through the interaction of four primary layers: the Client (Frontend), the Web Server, the PHP Application Logic, and the Data Storage layer.

```mermaid
flowchart TD
    subgraph Client_Layer [Client Layer]
        Browser[SPA Frontend]
    end

    subgraph Web_Server [Web Server]
        Apache[Apache/Nginx]
    end

    subgraph App_Server [Application Server]
        Slim[Slim Framework/Routing]
        DI[Dependency Injection]
        Metadata[Metadata Manager]
        EM[Entity Manager]
    end

    subgraph Data_Layer [Data Layer]
        DB[(MariaDB/MySQL/Postgres)]
        MinIO[Object Storage/MinIO]
    end

    Browser -- REST API / JSON --> Apache
    Apache --> Slim
    Slim --> EM
    EM --> Metadata
    EM --> DB
    EM --> MinIO
```

*The diagram illustrates the flow from the SPA frontend through the PHP backend to persistent storage.*
Sources: [README.md:154-157](README.md#L154-L157), [README.md:161-164](README.md#L161-L164), [index.php:40-84](index.php#L40-L84)

## Core Backend Infrastructure

The backend relies on the Slim framework for request routing and PSR-compliant components for HTTP messaging and logging.

### Dependency Management and Requirements
The system requires PHP 8.3 through 8.5. It leverages Composer for managing library dependencies, including Doctrine DBAL for database abstraction and Monolog for logging.

| Category | Component | Source/Note |
| :--- | :--- | :--- |
| **Framework** | Slim Framework v4 | [composer.json:18](composer.json#L18) |
| **Database** | Doctrine DBAL v4 | [composer.json:44](composer.json#L44) |
| **Object Store** | Flysystem S3 (MinIO) | [composer.json:45](composer.json#L45) |
| **Security** | OpenSSL, OAuth2 Server | [composer.json:7, 72](composer.json#L7) |
| **Mail** | Symfony Mailer | [composer.json:54](composer.json#L54) |

Sources: [composer.json:6-73](composer.json#L6-L73), [README.md:161-164](README.md#L161-L164)

### Metadata-Driven Logic
Metadata is the central configuration mechanism in EspoCRM. It defines entity structures, relationship parameters, and UI layouts. The `EntityManager` class manages these definitions by reading and writing JSON files located in `custom/Espo/Custom/Resources/metadata/`.

Sources: [application/Espo/Tools/EntityManager/EntityManager.php:38-41](application/Espo/Tools/EntityManager/EntityManager.php#L38-L41), [application/Espo/Tools/EntityManager/EntityManager.php:798-812](application/Espo/Tools/EntityManager/EntityManager.php#L798-L812)

## Frontend Architecture

The frontend is a custom Single-Page Application (SPA) framework that utilizes service dependency injection and nested views.

### Client Rendering
The `ClientManager` class is responsible for rendering the main HTML wrapper (`html/main.html`). It injects security headers, determines the necessary JavaScript file list based on whether the system is in "[blocked: Developer Mode]," and manages cache busting using timestamps.

```mermaid
sequenceDiagram
    participant B as Browser
    participant CM as ClientManager
    participant M as Metadata
    participant C as Config

    B->>CM: Request index
    CM->>C: Check Developer Mode
    CM->>M: Fetch JS/CSS List
    CM->>CM: Generate CSP Nonce
    CM-->>B: Return HTML + script tags
```

*Sequence of the initial page load managed by ClientManager.*
Sources: [application/Espo/Core/Utils/ClientManager.php:83-110](application/Espo/Core/Utils/ClientManager.php#L83-L110), [application/Espo/Core/Utils/ClientManager.php:191-218](application/Espo/Core/Utils/ClientManager.php#L191-L218)

### Security Headers
The system implements strict Content Security Policy (CSP) and HTTP Strict Transport Security (HSTS) headers. `ClientManager` generates a unique nonce for every request to validate inline scripts.
Sources: [application/Espo/Core/Utils/ClientManager.php:112-160](application/Espo/Core/Utils/ClientManager.php#L112-L160)

## Entity and Layout Management

The system allows dynamic runtime modifications to the application schema through specialized service classes.

### Entity Creation Lifecycle
The `EntityManager` handles the creation of custom entities. This process involves:
1.  Validating the entity name and template type.
2.  Generating PHP controller classes in `custom/Espo/Custom/Controllers/`.
3.  Deploying localized labels and metadata definitions.
4.  Triggering a system "rebuild" to clear caches and update database schemas.

Sources: [application/Espo/Tools/EntityManager/EntityManager.php:131-155](application/Espo/Tools/EntityManager/EntityManager.php#L131-L155), [application/Espo/Tools/EntityManager/EntityManager.php:258-261](application/Espo/Tools/EntityManager/EntityManager.php#L258-L261)

### Custom Layouts
The `CustomLayoutService` enables the definition of additional views (e.g., custom list views) for existing scopes. It writes these definitions to JSON files in the `custom/` directory to ensure upgrades do not overwrite modifications.
Sources: [application/Espo/Tools/Layout/CustomLayoutService.php:57-84](application/Espo/Tools/Layout/CustomLayoutService.php#L57-L84)

## Data Persistence and Storage

EspoCRM supports multiple relational database backends and implements an abstraction layer for file storage.

### Database Support
The application supports MySQL 8.0+, MariaDB 10.6+, and PostgreSQL 15+. Configuration is handled during installation or via `.env` files in Docker environments.
Sources: [README.md:161-164](README.md#L161-L164), [index.php:40-45](index.php#L40-L45)

### File Storage Interface
Files are managed through an abstraction layer. In local development (NuriVoyage), MinIO is used as an S3-compatible object store.
*  **Local Staging:** `data/upload`
*  **Persistent Storage:** S3-compatible bucket (MinIO)
Sources: [README.md:46-50](README.md#L46-L50), [README.md:126-128](README.md#L126-L128), [composer.json:45](composer.json#L45)

## Conclusion

The system architecture of EspoCRM is designed for extensibility through its metadata-driven approach and SOLID backend principles. By separating the SPA frontend from a structured PHP REST API, it allows developers to create complex business logic and custom entities while maintaining a fast, minimalist user interface. The NuriVoyage implementation demonstrates this flexibility by layering travel-specific modules over the stable EspoCRM core.

Sources: [README.md:154-157](README.md#L154-L157), [README.md:188-195](README.md#L188-L195)
