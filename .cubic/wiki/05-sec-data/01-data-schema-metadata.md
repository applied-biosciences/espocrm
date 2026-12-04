---
title: "Metadata and Data Schema"
wiki_page_id: "data-schema-metadata"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Core/Utils/Metadata.php](application/Espo/Core/Utils/Metadata.php)
- [application/Espo/ORM/Metadata.php](application/Espo/ORM/Metadata.php)
- [application/Espo/Tools/EntityManager/EntityManager.php](application/Espo/Tools/EntityManager/EntityManager.php)
- [client/src/metadata.js](client/src/metadata.js)
- [schema/metadata/app/metadata.json](schema/metadata/app/metadata.json)
- [schema/metadata/fields.json](schema/metadata/fields.json)
- [application/Espo/ORM/MetadataDataProvider.php](application/Espo/ORM/MetadataDataProvider.php)
</details>

# Metadata and Data Schema

Metadata defines the behavior, structure, and appearance of the EspoCRM application. It serves as a central configuration layer that describes entities, fields, relationships, and client-side layouts. The system utilizes JSON files to store these definitions, allowing for extensive customization without modifying the core PHP code.

The metadata system spans both the backend (PHP) and the frontend (JavaScript). The backend manages the persistence and merging of core and custom metadata, while the frontend fetches and caches this data to render the Single Page Application (SPA) interface.

## Metadata Architecture

The metadata architecture relies on a hierarchical structure where JSON definitions from the core application, modules, and custom directories merge into a single consolidated object. 

### Core Components

The system utilizes several key classes to manage metadata lifecycle:

*  **`Espo\Core\Utils\Metadata`**: The primary utility for accessing and modifying application-wide metadata. It handles merging changes and saving them to the `custom/` directory.
*  **`Espo\ORM\Metadata`**: Provides entity-specific definitions to the Object-Relational Mapping (ORM) layer, enabling data validation and database interactions.
*  **`MetadataDataProvider`**: An interface used by the ORM to fetch raw metadata arrays.
*  **`Metadata (Frontend)`**: A JavaScript class that handles fetching metadata via the `Metadata` API endpoint and manages local browser caching.

### Metadata Data Flow

The following diagram illustrates how metadata is built in the backend and delivered to the frontend client.

```mermaid
flowchart TD
    A[Core JSON Files] --> E[Metadata Builder]
    B[Module JSON Files] --> E
    C[Custom JSON Files] --> E
    E --> F[PHP Metadata Object]
    F --> G[Data Cache]
    G --> H[REST API: /Metadata]
    H --> I[Frontend Metadata JS]
    I --> J[Browser Cache]
    I --> K[UI Rendering]
```

Sources: [application/Espo/Core/Utils/Metadata.php:60-80](application/Espo/Core/Utils/Metadata.php#L60-L80), [client/src/metadata.js:80-95](client/src/metadata.js#L80-L95), [application/Espo/ORM/Metadata.php:48-52](application/Espo/ORM/Metadata.php#L48-L52)

## Data Schema Definitions

Entity and field schemas are defined in specific metadata sections. These definitions govern how the ORM interacts with the database and how the frontend displays data.

### Entity Definitions (`entityDefs`)
This section contains the core database schema for each entity type, including fields, links (relationships), and collection settings like default sorting.
Sources: [application/Espo/Tools/EntityManager/EntityManager.php:165-175](application/Espo/Tools/EntityManager/EntityManager.php#L165-L175), [schema/metadata/fields.json](schema/metadata/fields.json)

### Field Types and Parameters
Fields are defined with specific types (e.g., `varchar`, `enum`, `link`) and attributes that control their behavior.

| Attribute | Type | Description |
| :--- | :--- | :--- |
| `notCreatable` | boolean | If true, the field cannot be created via the Entity Manager. |
| `readOnly` | boolean | Prevents the field from being edited. |
| `composite` | boolean | Indicates the field groups other fields (e.g., Address). |
| `view` | string | Specifies the frontend view used to render the field. |
| `actualFields` | array | List of database attributes containing useful data. |
| `validatorClassNameMap` | object | Map of server-side validator classes. |

Sources: [schema/metadata/fields.json:11-50](schema/metadata/fields.json#L11-L50), [schema/metadata/fields.json:135-150](schema/metadata/fields.json#L135-L150)

## Entity Management Logic

The `EntityManager` class manages the creation, update, and deletion of entity types. It automates the generation of metadata files and physical PHP files in the `custom/` directory.

### Entity Creation Process
When a new entity is created, the system performs the following actions:
1. Validates the entity name for length and disallowed characters.
2. Creates a Controller class in `custom/Espo/Custom/Controllers/`.
3. Generates i18n (internationalization) JSON files for labels.
4. populates `scopes`, `entityDefs`, and `clientDefs` metadata files.
5. Copies default layouts for the entity type.
6. Triggers a `DataManager` rebuild to apply schema changes to the database.

```mermaid
sequenceDiagram
    participant Admin as Admin User
    participant EM as EntityManager
    participant FS as File System
    participant MD as Metadata Utility
    Admin->>EM: create(name, type, params)
    EM->>EM: validateName()
    EM->>FS: Write Controller.php
    EM->>FS: Write i18n JSON
    EM->>MD: set(scopes, name, data)
    EM->>MD: set(entityDefs, name, data)
    EM->>MD: save()
    EM->>FS: Copy Layouts
    EM->>EM: rebuildDatabase()
```

Sources: [application/Espo/Tools/EntityManager/EntityManager.php:97-220](application/Espo/Tools/EntityManager/EntityManager.php#L97-L220)

## Access Control and Dependencies

Metadata visibility can be restricted based on user permissions or scope access.

### ACL Dependencies
The `aclDependencies` property in `app/metadata` allows making specific metadata sections available even if a user lacks full access to a scope, provided they meet certain conditions.
*  **`scope`**: Grants access to metadata if the user has access to this scope.
*  **`field`**: Grants access if the user has access to a specific field within a scope.
*  **`anyScopeList`**: Grants access if the user has access to any of the listed scopes.

### Frontend Visibility
The system maintains lists to hide metadata from the client:
*  `frontendHiddenPathList`: Paths hidden from all frontend users.
*  `frontendNonAdminHiddenPathList`: Paths hidden from non-administrator users.

Sources: [schema/metadata/app/metadata.json:10-60](schema/metadata/app/metadata.json#L10-L60), [tests/integration/Espo/Tools/App/MetadataTest.php:40-55](tests/integration/Espo/Tools/App/MetadataTest.php#L40-L55)

## Metadata Persistence

Changes made via the `Metadata` utility are initially stored in memory as "changed" or "deleted" data. These changes are only written to the file system when the `save()` method is called.

### Persistence Logic
*  **Merging**: New data is merged into existing JSON files using `fileManager->mergeJsonContents`.
*  **Deletion**: Specific keys are removed from JSON files using `fileManager->unsetJsonContents`.
*  **Custom Path**: All manual or Entity Manager changes are stored in `custom/Espo/Custom/Resources/metadata/`.

Sources: [application/Espo/Core/Utils/Metadata.php:240-285](application/Espo/Core/Utils/Metadata.php#L240-L285), [application/Espo/Core/Utils/Metadata.php:33-35](application/Espo/Core/Utils/Metadata.php#L33-L35)

## Summary

The Metadata and Data Schema system provides a robust framework for defining the EspoCRM platform. By separating structural definitions into JSON-based metadata, the project achieves a high degree of flexibility. The `EntityManager` ensures that changes to these schemas are safely persisted and reflected across the application's PHP backend and JavaScript frontend, while the ORM utilizes this metadata to maintain data integrity at the database level.
