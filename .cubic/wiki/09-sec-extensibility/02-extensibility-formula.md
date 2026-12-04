---
title: "Dynamic Logic and Formulas"
wiki_page_id: "extensibility-formula"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Core/Record/Formula/Processor.php](application/Espo/Core/Record/Formula/Processor.php)
- [application/Espo/Controllers/Formula.php](application/Espo/Controllers/Formula.php)
- [client/src/views/fields/formula.js](client/src/views/fields/formula.js)
- [schema/metadata/app/formula.json](schema/metadata/app/formula.json)
- [application/Espo/Core/Utils/Metadata/AdditionalBuilder/LogicDefsBc.php](application/Espo/Core/Utils/Metadata/AdditionalBuilder/LogicDefsBc.php)
- [client/src/views/fields/complex-expression.js](client/src/views/fields/complex-expression.js)
- [application/Espo/Resources/i18n/en_US/Admin.json](application/Espo/Resources/i18n/en_US/Admin.json)
</details>

# Dynamic Logic and Formulas

Dynamic Logic and Formulas provide a mechanism to automate field behavior and record calculations. Dynamic Logic defines conditions that control field visibility, requirement status, and read-only states in the user interface. Formulas execute script-based logic to calculate values or perform actions during record creation and updates.

## Formula System Architecture

The Formula system consists of a backend processor that executes scripts and a frontend editor for script composition. The backend uses a `FormulaManager` to run scripts against specific entities, while the frontend integrates the Ace editor to provide syntax highlighting and autocompletion for attributes and functions.

### Backend Processing
The `Espo\Core\Record\Formula\Processor` handles formula execution during the API lifecycle. It executes scripts defined in metadata before a record is created or updated.

```mermaid
flowchart TD
    API[API Request] --> Processor[Formula Processor]
    Processor --> GetScript[Retrieve beforeSaveApiScript]
    GetScript --> Run[Formula Manager Run]
    Run --> Entity[Update Entity State]
    Entity --> Save[Save to Database]
```

The processor sets internal variables like `__skipDuplicateCheck` and `__isRecordService` during execution to inform the script context.
Sources: [application/Espo/Core/Record/Formula/Processor.php:51-87](application/Espo/Core/Record/Formula/Processor.php#L51-L87)

### Frontend Formula Editor
The `FormulaFieldView` provides the user interface for editing formulas. It utilizes the Ace library for a code-editing experience.

*  **Autocompletion:** Suggests entity attributes (e.g., `link.attribute`) and functions defined in `app/formula` metadata.
*  **Syntax Checking:** Sends the current expression to the `Formula/action/checkSyntax` API endpoint to validate the script.
*  **Attribute Insertion:** Allows users to pick attributes from the target entity or related entities through a modal.

Sources: [client/src/views/fields/formula.js:192-358](client/src/views/fields/formula.js#L192-L358), [schema/metadata/app/formula.json:11-30](schema/metadata/app/formula.json#L11-L30)

## Dynamic Logic

Dynamic Logic controls the behavior of UI elements based on defined conditions. It primarily affects fields and panels. As of version 9.1, dynamic logic definitions are migrated from `clientDefs` to `logicDefs`.

### Logic Categories
Dynamic logic is categorized by the effect it has on a field:

| Logic Type | Description |
| :--- | :--- |
| `visible` | Determines if a field or panel is shown to the user. |
| `required` | Determines if a field must be populated before saving. |
| `readOnly` | Determines if a field is non-editable. |
| `invalid` | Marks a field as invalid based on specific conditions. |
| `options` | Controls conditional availability of enum options. |

Sources: [application/Espo/Core/Utils/Metadata/AdditionalBuilder/LogicDefsBc.php:73-86](application/Espo/Core/Utils/Metadata/AdditionalBuilder/LogicDefsBc.php#L73-L86), [application/Espo/Resources/i18n/en_US/Admin.json:206-212](application/Espo/Resources/i18n/en_US/Admin.json#L206-L212)

### Backward Compatibility
The `LogicDefsBc` builder ensures that dynamic logic defined in legacy `clientDefs` is correctly mapped to the newer `logicDefs` structure, unless overridden by custom metadata.

```mermaid
flowchart TD
    Start[Metadata Build] --> CheckClientDefs{clientDefs exists?}
    CheckClientDefs -- Yes --> LoopScopes[Loop through Scopes]
    LoopScopes --> CheckLegacy{dynamicLogic exists?}
    CheckLegacy -- Yes --> CheckCustom{Overridden in custom?}
    CheckCustom -- No --> Map[Map fields/panels to logicDefs]
    Map --> Next[Next Scope]
```

Sources: [application/Espo/Core/Utils/Metadata/AdditionalBuilder/LogicDefsBc.php:45-120](application/Espo/Core/Utils/Metadata/AdditionalBuilder/LogicDefsBc.php#L45-L120)

## Formula API Endpoints

The system provides specific endpoints for administrative formula operations. Access is restricted to users with effective administrator privileges.

| Endpoint | Method | Parameters | Description |
| :--- | :--- | :--- | :--- |
| `Formula/action/checkSyntax` | POST | `expression` (string) | Validates the syntax of a formula string. |
| `Formula/action/run` | POST | `expression`, `targetType`, `targetId` | Executes a formula against a specific record for testing. |

Sources: [application/Espo/Controllers/Formula.php:63-99](application/Espo/Controllers/Formula.php#L63-L99)

## Complex Expressions

Complex expressions are a specialized version of formulas used in specific UI contexts. The `ComplexExpressionFieldView` implements a more compact editor (default height 46px) compared to the standard formula editor. It excludes certain field types like `map`, `linkMultiple`, and `attachmentMultiple` from its attribute list.

Sources: [client/src/views/fields/complex-expression.js:33-46](client/src/views/fields/complex-expression.js#L33-L46), [client/src/views/fields/complex-expression.js:154-170](client/src/views/fields/complex-expression.js#L154-L170)

## Summary

The Formula and Dynamic Logic systems enable low-code automation within the CRM. Dynamic Logic manages the conditional state of UI components (visibility, requirement, editability), while the Formula system provides a scripting environment for backend record processing and data transformation. Administrative tools like the Formula Sandbox and syntax checkers ensure scripts are valid before deployment.
