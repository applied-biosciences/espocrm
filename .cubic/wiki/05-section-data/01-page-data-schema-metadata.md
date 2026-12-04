---
title: "Metadata and Data Schema"
wiki_page_id: "page-data-schema-metadata"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Core/Utils/Metadata.php](application/Espo/Core/Utils/Metadata.php)
- [application/Espo/ORM/Metadata.php](application/Espo/ORM/Metadata.php)
- [schema/metadata/fields.json](schema/metadata/fields.json)
- [application/Espo/Tools/EntityManager/EntityManager.php](application/Espo/Tools/EntityManager/EntityManager.php)
- [client/src/metadata.js](client/src/metadata.js)
- [schema/metadata/app/metadata.json](schema/metadata/app/metadata.json)
- [application/Espo/Tools/ExportCustom/ExportCustom.php](application/Espo/Tools/ExportCustom/ExportCustom.php)
</details>

# Metadata and Data Schema

Metadata defines the structure, behavior, and visual representation of the EspoCRM application. It acts as a configuration layer that describes entity types, fields, relationships, and client-side views. The system uses JSON-based definitions to drive the backend ORM mapping and frontend rendering logic.

The metadata system allows for extensive customization through a hierarchical structure where core definitions are merged with custom overrides located in the `custom/` directory. This architecture enables developers to create new entities and modify existing ones without altering core system files.

Sources: [README.md](README.md), [application/Espo/Core/Utils/Metadata.php:40-50](application/Espo/Core/Utils/Metadata.php#L40-L50), [application/Espo/Tools/EntityManager/EntityManager.php:83-95](application/Espo/Tools/EntityManager/EntityManager.php#L83-L95)

## Metadata Architecture

The application handles metadata through specialized utility classes for both the general application core and the Object-Relational Mapping (ORM) layer.

### Application Metadata Utility
The `Espo\Core\Utils\Metadata` class manages the lifecycle of application-level metadata. It builds the complete metadata object by merging core, module-specific, and custom definitions. It supports caching mechanisms to optimize performance and provides methods to get, set, and delete metadata parameters.

Sources: [application/Espo/Core/Utils/Metadata.php:44-70](application/Espo/Core/Utils/Metadata.php#L44-L70)

### ORM Metadata Utility
The `Espo\ORM\Metadata` class provides the ORM with information about entity structures. It translates high-level metadata definitions into specific database schemas and mapping data used by the `EntityManager`.

Sources: [application/Espo/ORM/Metadata.php:38-55](application/Espo/ORM/Metadata.php#L38-L55)

### Data Flow for Metadata Operations

The following diagram illustrates how the system retrieves and updates metadata between the server and the client.

```mermaid
sequenceDiagram
    participant Client as "Frontend Client"
    participant API as "Metadata API"
    participant Cache as "System Cache"
    participant Builder as "Metadata Builder"
    participant Files as "JSON Schema Files"

    Client->>API: GET /Metadata
    API->>Cache: Fetch cached metadata
    alt Cache Miss
        Cache-->>Builder: Trigger Build
        Builder->>Files: Load Core/Module/Custom JSON
        Files-->>Builder: Return JSON segments
        Builder-->>Cache: Store merged result
    end
    Cache-->>API: Return unified metadata
    API-->>Client: JSON Response
```

The client retrieves unified metadata from the server, typically caching it locally in the browser's cache for subsequent use.
Sources: [client/src/metadata.js:80-105](client/src/metadata.js#L80-L105), [application/Espo/Core/Utils/Metadata.php:65-75](application/Espo/Core/Utils/Metadata.php#L65-L75)

## Entity and Field Definitions

Metadata is categorized into specific sections that define various aspects of the data schema.

### Scopes
A "scope" represents a business entity or a specific module. The `scopes` metadata section defines if an entity is disabled, its type (e.g., Base, Person, Company), and whether it is a custom entity.

Sources: [application/Espo/Tools/EntityManager/EntityManager.php:155-175](application/Espo/Tools/EntityManager/EntityManager.php#L155-L175), [schema/metadata/app/metadata.json:45-55](schema/metadata/app/metadata.json#L45-L55)

### Field Definitions
Fields are defined with specific types and attributes that control validation, searchability, and UI rendering.

| Property | Type | Description |
| :--- | :--- | :--- |
| `type` | string | The data type (varchar, text, enum, link, etc.). |
| `notCreatable` | boolean | If true, the field cannot be created via Entity Manager. |
| `readOnly` | boolean | Prevents editing of the field. |
| `fullTextSearch` | boolean | Enables full-text search for the field. |
| `view` | string | Specifies the frontend view class for rendering. |
| `validationList` | array | List of server-side validation rules. |

Sources: [schema/metadata/fields.json:15-130](schema/metadata/fields.json#L15-L130)

### Relationship Definitions
Relationships define how entities connect. The `relationships` metadata identifies link converters that translate high-level link definitions into ORM-compatible mappings.

Sources: [schema/metadata/app/relationships.json:10-20](schema/metadata/app/relationships.json#L10-L20)

## Customization and Entity Manager

The `EntityManager` tool is the primary actor for modifying the data schema. It manages the creation, update, and deletion of custom entities and fields.

### Entity Creation Process
When creating a new entity, the `EntityManager` performs several actions:
1. Validates the entity name and type.
2. Generates a PHP controller class in `custom/Espo/Custom/Controllers/`.
3. Creates internationalization (i18n) JSON files.
4. Populates metadata sections: `scopes`, `entityDefs`, and `clientDefs`.
5. Rebuilds the system database and clear caches.

Sources: [application/Espo/Tools/EntityManager/EntityManager.php:97-200](application/Espo/Tools/EntityManager/EntityManager.php#L97-L200)

```mermaid
flowchart TD
    Start[User Create Request] --> Validate[Validate Name & Type]
    Validate --> GenCode[Generate Controller Class]
    GenCode --> GenI18n[Generate Language Files]
    GenI18n --> WriteMeta[Write Custom Metadata JSON]
    WriteMeta --> SaveMeta[Metadata Utility Save]
    SaveMeta --> Rebuild[Rebuild Database Schema]
    Rebuild --> End[Entity Ready]
```

Sources: [application/Espo/Tools/EntityManager/EntityManager.php:100-240](application/Espo/Tools/EntityManager/EntityManager.php#L100-L240)

### Metadata Merging and Overrides
The system uses an `__APPEND__` constant in arrays to signify that custom values should be added to existing lists rather than replacing them. This is common in `scriptList`, `cssList`, and `aclDependencies`.

Sources: [schema/metadata/app/client.json:10-40](schema/metadata/app/client.json#L10-L40), [schema/metadata/app/metadata.json:10-25](schema/metadata/app/metadata.json#L10-L25)

## Metadata Lifecycle Management

Metadata is persisted in JSON format. The `Metadata` utility provides specialized handling for saving and deleting definitions.

*  **Internal Buffering:** Changes are tracked in `changedData` and `deletedData` arrays before being written to disk.
*  **File Persistence:** The `save()` method merges JSON contents into files within the `custom/Espo/Custom/Resources/metadata/` directory.
*  **Permissions:** File saving requires appropriate write permissions; failure results in a `RuntimeException` identifying the "problem path."

Sources: [application/Espo/Core/Utils/Metadata.php:230-285](application/Espo/Core/Utils/Metadata.php#L230-L285)

### Exporting Customizations
Custom entities and their metadata can be bundled into extensions using the `ExportCustom` tool. This tool filters the `custom/` directory to include only the relevant metadata, layouts, and controllers for the specified module.

Sources: [application/Espo/Tools/ExportCustom/ExportCustom.php:54-90](application/Espo/Tools/ExportCustom/ExportCustom.php#L54-L90)

## Frontend Metadata Handling

The frontend client uses a `Metadata` class to interact with the backend API.

*  **Loading:** It fetches the entire metadata object from the `/Metadata` endpoint.
*  **Caching:** It stores the data in a local cache (e.g., browser storage) to avoid redundant network requests.
*  **Accessors:** It provides a `get()` method supporting dot-notation paths (e.g., `get('recordDefs.Lead.fields')`) to retrieve specific definitions.

Sources: [client/src/metadata.js:58-85](client/src/metadata.js#L58-L85), [frontend/test/spec/test.metadata.js:55-65](frontend/test/spec/test.metadata.js#L55-L65)

## Conclusion

The metadata and data schema system provides a robust, file-based configuration layer that decouples the application logic from the data structure. By utilizing JSON schemas and a hierarchical directory structure, the platform ensures that system-wide architectural changes and local customizations can coexist, allowing for a highly extensible CRM environment.
