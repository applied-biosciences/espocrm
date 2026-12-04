---
title: "Directory Structure & Modules"
wiki_page_id: "page-directory-structure"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [composer.json](composer.json)
- [Gruntfile.js](Gruntfile.js)
- [js/scripts/prepare-lib-original.js](js/scripts/prepare-lib-original.js)
- [application/Espo/Core/Utils/ClientManager.php](application/Espo/Core/Utils/ClientManager.php)
- [package.json](package.json)
- [index.php](index.php)
</details>

# Directory Structure & Modules

EspoCRM uses a decoupled architecture consisting of a PHP-based REST API backend and a Single-Page Application (SPA) frontend. The project organizes code into core application logic, client-side resources, and modular extensions to maintain a clear separation between the platform engine and custom business logic.

Sources: [README.md:144-146](README.md#L144-L146), [application/Espo/Core/Utils/ClientManager.php:57-59](application/Espo/Core/Utils/ClientManager.php#L57-L59)

## High-Level Architecture

The system operates as a web application where the frontend communicates with the backend via a REST API. The backend follows SOLID principles and utilizes Dependency Injection (DI) for service management.

```mermaid
graph TD
    subgraph Frontend_SPA
        C[Client Assets] --> V[Views/Templates]
        V --> M[Models/Collections]
    end
    subgraph Backend_PHP
        API[REST API] --> CTRL[Controllers]
        CTRL --> SERV[Services]
        SERV --> DB[(Database)]
    end
    M <--> API
```

The diagram shows the interaction between the frontend SPA and the PHP backend via the REST API.
Sources: [README.md:144-146](README.md#L144-L146), [README.md:175-177](README.md#L175-L177)

## Primary Directory Structure

The repository organizes files based on their role in the execution environment (backend vs. frontend) and their provenance (core vs. custom).

| Directory | Description |
| :--- | :--- |
| `application/` | Contains core PHP backend logic, including the `Espo` namespace. |
| `client/` | Holds the frontend SPA framework, core views, and libraries. |
| `custom/` | Reserved for user-defined backend extensions and overrides. |
| `client/custom/` | Reserved for user-defined frontend extensions and overrides. |
| `data/` | Stores runtime data, including logs, uploads, and cache. |
| `public/` | The web server document root containing entry points for API and portals. |
| `vendor/` | External PHP dependencies managed by Composer. |
| `node_modules/` | External JavaScript development tools and libraries. |

Sources: [README.md:73-77](README.md#L73-L77), [composer.json:101-105](composer.json#L101-L105), [index.php:68-73](index.php#L68-L73), [Gruntfile.js:218-245](Gruntfile.js#L218-L245)

## Backend Module Organization

Backend logic is organized into namespaces to support autoloading and modularity. The system distinguishes between core code and custom extensions.

### Core Namespace (`Espo\`)
The `application/Espo/` directory contains the core platform logic. It includes:
*  **Core/**: Utility classes, DI container, and base platform logic.
*  **Resources/**: Default configurations, metadata schemas, and translations.
*  **Modules/**: Core business modules provided by the platform.

### Custom and Extension Namespaces
The system allows extending functionality through the `custom/` directory without modifying core files.
*  `Espo\Custom\`: Mapped to `custom/Espo/Custom/`.
*  `Espo\Modules\`: Mapped to `custom/Espo/Modules/`.

Sources: [composer.json:101-105](composer.json#L101-L105), [application/Espo/Core/Utils/ClientManager.php:1-40](application/Espo/Core/Utils/ClientManager.php#L1-L40)

## Frontend Structure & Assets

The frontend is a custom framework utilizing nested views and service DI. It is primarily located in the `client/` directory.

### Asset Management
The project uses Grunt and Rollup to bundle frontend assets. Key directories include:
*  `client/src/`: Source JavaScript files for the frontend framework.
*  `client/res/`: Static resources like templates (`.tpl`) and CSS.
*  `client/lib/`: Bundled and external libraries used by the browser.
*  `client/modules/`: Frontend logic for specific business modules (e.g., `crm`).

### Frontend Initialization Flow
The `ClientManager` class handles the rendering of the main HTML page and includes necessary scripts and styles based on metadata.

```mermaid
sequenceDiagram
    participant Browser
    participant Server as ClientManager.php
    participant Meta as Metadata
    Browser->>Server: Request Main Page
    Server->>Meta: Fetch scriptList & cssList
    Meta-->>Server: JSON Asset Config
    Server->>Server: Generate Nonce & CSP Headers
    Server-->>Browser: Render HTML with <script> tags
```

This diagram illustrates how `ClientManager` uses metadata to determine which assets to load for the SPA.
Sources: [application/Espo/Core/Utils/ClientManager.php:185-225](application/Espo/Core/Utils/ClientManager.php#L185-L225), [Gruntfile.js:275-290](Gruntfile.js#L275-L290)

## Build and Dependency Configuration

The project relies on standard package managers to handle external dependencies and build processes.

*  **Composer**: Manages PHP dependencies defined in `composer.json`. It handles autoloading for the `Espo` namespace.
*  **NPM**: Manages JavaScript build tools (Grunt, Rollup, Jasmine) and frontend libraries.
*  **Grunt**: Orchestrates the build process, including LESS compilation, JS minification, and bundling.

### Key Build Commands
| Command | Action |
| :--- | :--- |
| `grunt` | Performs a full production build. |
| `grunt dev` | Builds for development, skipping some minification steps. |
| `grunt internal` | Builds only libraries and CSS. |

Sources: [package.json:11-18](package.json#L11-L18), [Gruntfile.js:33-40](Gruntfile.js#L33-L40), [composer.json:1-100](composer.json#L1-L100)

## Module Metadata and Schemas

Metadata is central to EspoCRM's modularity. All parameters are described with JSON Schemas, enabling IDE autocompletion and dynamic system behavior.

*  **Path**: Core metadata resides in `application/Espo/Resources/metadata/`.
*  **Client Metadata**: `schema/metadata/app/client.json` defines properties for frontend asset inclusion, such as `scriptList`, `cssList`, and `favicon`.

Sources: [README.md:179-183](README.md#L179-L183), [schema/metadata/app/client.json:1-68](schema/metadata/app/client.json#L1-L68)

## Summary

EspoCRM's directory structure facilitates a clear separation of concerns. The `application/` and `client/` directories house the core engine, while `custom/` directories provide a safe space for modifications. This architecture ensures that core updates can be applied with minimal impact on custom implementations, provided developers adhere to the established module and namespace conventions.

Sources: [README.md:167-173](README.md#L167-L173), [AGENTS.md:7-10](AGENTS.md#L7-L10)
