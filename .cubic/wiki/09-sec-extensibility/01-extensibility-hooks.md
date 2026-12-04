---
title: "Record Hooks"
wiki_page_id: "extensibility-hooks"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Core/Record/HookManager.php](application/Espo/Core/Record/HookManager.php)
- [schema/metadata/recordDefs.json](schema/metadata/recordDefs.json)
- [schema/metadata/app/record.json](schema/metadata/app/record.json)
- [application/Espo/Classes/RecordHooks/Note/AssignmentCheck.php](application/Espo/Classes/RecordHooks/Note/AssignmentCheck.php)
- [tests/unit/Espo/Core/Record/HookManagerTest.php](tests/unit/Espo/Core/Record/HookManagerTest.php)
- [application/Espo/Tools/EntityManager/EntityManager.php](application/Espo/Tools/EntityManager/EntityManager.php)
</details>

# Record Hooks

Record Hooks execute custom business logic during specific stages of an entity's lifecycle. They allow developers to intercept and modify record operations such as creating, updating, reading, deleting, and managing relationships (linking/unlinking). These hooks are configured via metadata and processed by a central manager to ensure consistent application of logic across the system.

Sources: [application/Espo/Core/Record/HookManager.php:40-165](application/Espo/Core/Record/HookManager.php#L40-L165), [schema/metadata/recordDefs.json:173-263](schema/metadata/recordDefs.json#L173-L263)

## Architecture and Hook Management

The `HookManager` serves as the primary engine for executing record hooks. It utilizes a `Provider` to retrieve lists of hook implementations defined in the system metadata. The manager identifies hooks based on the entity type and the specific trigger event (e.g., `BEFORE_CREATE`, `AFTER_UPDATE`).

### Core Hook Components

The system relies on several specialized interfaces to define hook behavior:

*  **HookManager**: Coordinates the execution of hooks for all record operations.
*  **Provider**: Fetches the list of hook classes from metadata for a specific entity type and hook type.
*  **Hook Interfaces**: Standardized interfaces like `SaveHook`, `CreateHook`, `UpdateHook`, `DeleteHook`, `ReadHook`, `LinkHook`, and `UnlinkHook` that implementations must satisfy.

Sources: [application/Espo/Core/Record/HookManager.php:41-43](application/Espo/Core/Record/HookManager.php#L41-L43), [tests/unit/Espo/Core/Record/HookManagerTest.php:84-100](tests/unit/Espo/Core/Record/HookManagerTest.php#L84-L100)

### Logic Flow Diagram

The following diagram illustrates how the `HookManager` processes a request to create a record:

```mermaid
flowchart TD
    Start[Record Operation Triggered] --> EarlyBefore[Process EarlyBefore hooks]
    EarlyBefore --> Validation[System Validation]
    Validation --> Before[Process Before hooks]
    Before --> Persist[Persistence to Database]
    Persist --> After[Process After hooks]
    After --> End[Operation Complete]
    
    subgraph HookManager
    EarlyBefore
    Before
    After
    end
```

Sources: [application/Espo/Core/Record/HookManager.php:50-86](application/Espo/Core/Record/HookManager.php#L50-L86)

## Hook Lifecycle Events

Hooks are categorized by when they run relative to the primary database operation. The system supports "Early-before" triggers which execute prior to standard validation, "Before" triggers for pre-persistence logic, and "After" triggers for post-persistence actions.

### Registration via Metadata

Hook classes are registered in `recordDefs` or global `app/record` metadata. Each entity type maintains its own lists of class names for various hook points.

| Metadata Key | Description | Interface Required |
| :--- | :--- | :--- |
| `beforeReadHookClassNameList` | Runs before a record is read. | `ReadHook` |
| `earlyBeforeCreateHookClassNameList` | Runs before validation during creation. | `CreateHook` or `SaveHook` |
| `beforeCreateHookClassNameList` | Runs before record creation. | `CreateHook` or `SaveHook` |
| `afterCreateHookClassNameList` | Runs after record creation. | `CreateHook` or `SaveHook` |
| `beforeUpdateHookClassNameList` | Runs before record update. | `UpdateHook` or `SaveHook` |
| `afterUpdateHookClassNameList` | Runs after record update. | `UpdateHook` or `SaveHook` |
| `beforeDeleteHookClassNameList` | Runs before record deletion. | `DeleteHook` |
| `afterDeleteHookClassNameList` | Runs after record deletion. | `DeleteHook` |
| `beforeLinkHookClassNameList` | Runs before linking two records. | `LinkHook` |
| `afterLinkHookClassNameList` | Runs after linking two records. | `LinkHook` |

Sources: [schema/metadata/recordDefs.json:173-263](schema/metadata/recordDefs.json#L173-L263), [schema/metadata/app/record.json:34-118](schema/metadata/app/record.json#L34-L118)

## Implementation Example: AssignmentCheck

The `AssignmentCheck` class illustrates a practical implementation of a `SaveHook`. It validates permissions when a `Note` record is saved, ensuring the current user has the authority to post to specific targets (Teams, Portals, or other Users).

### Validation Logic

1.  **Target Verification**: Identifies if the note is intended for specific users, teams, or portals.
2.  **Permission Check**: Queries the `Acl` service to determine the user's `MESSAGE` and `PORTAL` permission levels.
3.  **Exception Handling**: Throws `Forbidden` or `BadRequest` exceptions if the operation violates business rules, which are caught by the `HookManager`.

Sources: [application/Espo/Classes/RecordHooks/Note/AssignmentCheck.php:54-150](application/Espo/Classes/RecordHooks/Note/AssignmentCheck.php#L54-L150)

### Relationship Hook Sequence

Linking operations involve the primary entity and a foreign entity. The sequence diagram below shows the interaction during a link operation.

```mermaid
sequenceDiagram
    participant HM as HookManager
    participant H as Hook Implementation
    participant E as Entity
    participant FE as Foreign Entity

    HM->>H: process(Entity, linkName, ForeignEntity)
    activate H
    H->>E: getEntityType()
    H->>FE: getEntityType()
    Note over H: Perform validation/logic
    H-->>HM: Return void (or throw Exception)
    deactivate H
```

Sources: [application/Espo/Core/Record/HookManager.php:143-165](application/Espo/Core/Record/HookManager.php#L143-L165)

## Specialized Hook Managers

While `RecordHooks` handle entity data lifecycle, other managers handle structural changes to the system:

*  **EntityManager Hooks**: Executed when creating, updating, or deleting entity types themselves within the administration tool.
*  **LinkManager Hooks**: Triggered when creating or deleting relationships between entities in the metadata.

Sources: [schema/metadata/app/entityManager.json:9-52](schema/metadata/app/entityManager.json#L9-L52), [schema/metadata/app/linkManager.json:9-30](schema/metadata/app/linkManager.json#L9-L30), [application/Espo/Tools/EntityManager/EntityManager.php:611-653](application/Espo/Tools/EntityManager/EntityManager.php#L611-L653)

## Summary

Record Hooks provide a robust framework for extending EspoCRM's core functionality. By decoupling business logic from the central ORM and persistence layers, they allow for clean, maintainable, and testable code. The `HookManager` ensures that these hooks are executed in the correct order, providing hooks for every significant interaction with a record, including its creation, modification, retrieval, and relational associations.
