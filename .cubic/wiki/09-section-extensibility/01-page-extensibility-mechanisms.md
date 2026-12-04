---
title: "Extensibility Mechanisms: Hooks and Logic"
wiki_page_id: "page-extensibility-mechanisms"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Tools/EntityManager/EntityManager.php](application/Espo/Tools/EntityManager/EntityManager.php)
- [application/Espo/Core/Utils/Metadata/AdditionalBuilder/LogicDefsBc.php](application/Espo/Core/Utils/Metadata/AdditionalBuilder/LogicDefsBc.php)
- [client/src/views/fields/formula.js](client/src/views/fields/formula.js)
- [schema/metadata/fields.json](schema/metadata/fields.json)
- [application/Espo/Resources/i18n/en_US/Admin.json](application/Espo/Resources/i18n/en_US/Admin.json)
- [application/Espo/Tools/EntityManager/Hook/UpdateHook.php](application/Espo/Tools/EntityManager/EntityManager.php)
</details>

# Extensibility Mechanisms: Hooks and Logic

Extensibility in the platform allows developers to modify system behavior through structured hooks and logic definitions. These mechanisms enable custom entity lifecycle management, dynamic field behavior, and scriptable formula evaluations without altering the core application codebase.

Sources: [application/Espo/Tools/EntityManager/EntityManager.php](application/Espo/Tools/EntityManager/EntityManager.php), [README.md](README.md)

## Entity Lifecycle Hooks

The Entity Manager uses a dedicated hook system to execute custom code during entity creation, update, and deletion. These hooks are defined as class strings in the metadata and are instantiated via the `InjectableFactory`.

### Hook Execution Flow

When an administrator performs operations in the Entity Manager, the system triggers specific hook types:

*  **Create Hooks:** Execute after a new entity type is defined and its initial files/metadata are generated.
*  **Update Hooks:** Execute both before (`beforeUpdateHook`) and after (`updateHook`) an existing entity type is modified.
*  **Delete Hooks:** Execute after an entity type and its associated resources are removed.

```mermaid
flowchart TD
    Start[Admin Request] --> Action{Action Type}
    Action -->|Create| Create[EntityManager::create]
    Action -->|Update| Update[EntityManager::update]
    Action -->|Delete| Delete[EntityManager::delete]

    Create --> CH[processCreateHook]
    Update --> BUH[processBeforeUpdateHook]
    BUH --> Save[Save Metadata]
    Save --> AUH[processUpdateHook]
    Delete --> DH[processDeleteHook]
    
    CH --> End[Rebuild Data Manager]
    AUH --> End
    DH --> End
```

Sources: [application/Espo/Tools/EntityManager/EntityManager.php:327-330](application/Espo/Tools/EntityManager/EntityManager.php#L327-L330), [application/Espo/Tools/EntityManager/EntityManager.php:572-613](application/Espo/Tools/EntityManager/EntityManager.php#L572-L613)

### Hook Metadata Configuration
Hooks are registered in the application metadata under `app.entityManager`.

| Hook Type | Metadata Path | Interface/Base Class |
| :--- | :--- | :--- |
| Before Update | `app.entityManager.beforeUpdateHookClassNameList` | `Espo\Tools\EntityManager\Hook\UpdateHook` |
| After Update | `app.entityManager.updateHookClassNameList` | `Espo\Tools\EntityManager\Hook\UpdateHook` |
| After Create | `app.entityManager.createHookClassNameList` | `Espo\Tools\EntityManager\Hook\CreateHook` |
| After Delete | `app.entityManager.deleteHookClassNameList` | `Espo\Tools\EntityManager\Hook\DeleteHook` |

Sources: [application/Espo/Tools/EntityManager/EntityManager.php:574](application/Espo/Tools/EntityManager/EntityManager.php#L574), [application/Espo/Tools/EntityManager/EntityManager.php:584](application/Espo/Tools/EntityManager/EntityManager.php#L584), [application/Espo/Tools/EntityManager/EntityManager.php:604](application/Espo/Tools/EntityManager/EntityManager.php#L604)

## Logic Definitions (LogicDefs)

`LogicDefs` define dynamic behavior for fields and panels based on specific conditions. This system replaced the legacy `dynamicLogic` previously stored in `clientDefs`.

### Dynamic Field Logic
The system evaluates logic definitions to determine the state of UI components. Common sub-keys for field logic include:
*  **visible:** Controls if a field or panel is displayed.
*  **required:** Determines if a field must have a value.
*  **readOnly:** Restricts a field to view-only mode.
*  **invalid:** Marks a field as failing validation.

Sources: [application/Espo/Core/Utils/Metadata/AdditionalBuilder/LogicDefsBc.php:58-70](application/Espo/Core/Utils/Metadata/AdditionalBuilder/LogicDefsBc.php#L58-L70), [application/Espo/Resources/i18n/en_US/Admin.json:164-168](application/Espo/Resources/i18n/en_US/Admin.json#L164-L168)

### Backward Compatibility Builder
The `LogicDefsBc` class establishes compatibility by migrating legacy `dynamicLogic` definitions from `clientDefs` into the `logicDefs` structure during the metadata build process. It prevents core definitions from being overwritten by custom logic stored in `custom/Espo/Custom/Resources/metadata/logicDefs/{scope}.json`.

```mermaid
flowchart TD
    Build[Metadata Build] --> Check{clientDefs exist?}
    Check -->|Yes| Process[Process Scopes]
    Process --> DL{dynamicLogic set?}
    DL -->|Yes| Map[Map fields/panels/options to logicDefs]
    Map --> Custom{Overridden in custom?}
    Custom -->|No| Apply[Apply to logicDefs]
    Apply --> End[Build Complete]
```

Sources: [application/Espo/Core/Utils/Metadata/AdditionalBuilder/LogicDefsBc.php:36-54](application/Espo/Core/Utils/Metadata/AdditionalBuilder/LogicDefsBc.php#L36-L54), [application/Espo/Core/Utils/Metadata/AdditionalBuilder/LogicDefsBc.php:97-104](application/Espo/Core/Utils/Metadata/AdditionalBuilder/LogicDefsBc.php#L97-L104)

## Formula System

Formulas provide a scriptable way to automate calculations and logic within entities. The frontend uses the Ace editor to allow administrators to write JavaScript-like expressions.

### Formula Components
*  **Attributes:** Field values from the target entity (e.g., `name`, `amount`).
*  **Functions:** Built-in logic operations (e.g., `string\concatenate`, `datetime\today`).
*  **Syntax Checker:** A server-side validation endpoint (`Formula/action/checkSyntax`) that verifies the correctness of expressions.

Sources: [client/src/views/fields/formula.js:283-300](client/src/views/fields/formula.js#L283-L300), [client/src/views/fields/formula.js:358-360](client/src/views/fields/formula.js#L358-L360)

### Autocomplete Logic
The formula field implementation generates completion lists by retrieving attributes from the `FieldManager` and functions from the system metadata.

```mermaid
sequenceDiagram
    participant User as "Formula Editor"
    participant FM as "FieldManager"
    participant Meta as "Metadata"
    
    User->>FM: getEntityTypeAttributeList(scope)
    FM-->>User: List of Attributes
    User->>Meta: get(['app', 'formula', 'functionList'])
    Meta-->>User: List of Functions
    Note over User: Combine and filter by prefix
    User-->>User: Show Autocomplete Suggestions
```

Sources: [client/src/views/fields/formula.js:237-279](client/src/views/fields/formula.js#L237-L279), [client/src/views/fields/formula.js:303-315](client/src/views/fields/formula.js#L303-L315)

## Field-Level Extensibility

Fields themselves support extensibility through metadata definitions in `fields.json`. This allows for custom validation and sanitization logic per field type.

| Property | Description | Source |
| :--- | :--- | :--- |
| `hookClassName` | Class called after a field is created/edited in Entity Manager. | [schema/metadata/fields.json:57](schema/metadata/fields.json#L57) |
| `validationList` | Array of server-side validations applied to the field. | [schema/metadata/fields.json:136](schema/metadata/fields.json#L136) |
| `sanitizerClassName` | Class used to clean field input (implements `Sanitizer` interface). | [schema/metadata/fields.json:160](schema/metadata/fields.json#L160) |
| `valueFactoryClassName` | Factory that creates value-objects for the field. | [schema/metadata/fields.json:109](schema/metadata/fields.json#L109) |

Sources: [schema/metadata/fields.json](schema/metadata/fields.json)

## Summary
The extensibility architecture relies on a metadata-driven approach where PHP classes (Hooks, Sanitizers, Validators) are linked to system events and entity structures. UI-level behavior is controlled by `LogicDefs` for conditional visibility and requirements, while complex data automation is handled by the Formula system and its associated evaluation engine.
