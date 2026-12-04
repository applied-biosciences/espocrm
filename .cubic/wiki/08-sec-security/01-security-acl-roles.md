---
title: "Roles and ACL"
wiki_page_id: "security-acl-roles"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Core/AclManager.php](application/Espo/Core/AclManager.php)
- [application/Espo/Core/Acl/Table/DefaultTable.php](application/Espo/Core/Acl/Table/DefaultTable.php)
- [client/src/acl-manager.js](client/src/acl-manager.js)
- [client/src/acl.js](client/src/acl.js)
- [schema/metadata/app/acl.json](schema/metadata/app/acl.json)
- [schema/metadata/scopes.json](schema/metadata/scopes.json)
- [schema/metadata/aclDefs.json](schema/metadata/aclDefs.json)
- [client/src/views/role/record/table.js](client/src/views/role/record/table.js)
</details>

# Roles and ACL

The Access Control List (ACL) system manages user permissions within the application. It defines what actions users can perform on specific scopes (entity types) and fields based on assigned Roles. The system evaluates permissions at three primary levels: Scope, Record (Entity), and Field.

Sources: [application/Espo/Core/AclManager.php:73-82](application/Espo/Core/AclManager.php#L73-L82), [schema/metadata/app/acl.json:11-20](schema/metadata/app/acl.json#L11-L20)

## Architecture and Core Components

The ACL architecture consists of a backend PHP framework for server-side validation and a frontend JavaScript framework for UI enforcement.

### Backend Structure
The `AclManager` class serves as the central access point for permission checks. It utilizes several specialized components to determine access:

*  **AccessChecker**: Evaluates action-based permissions (create, read, edit, delete, stream) for a scope.
*  **OwnershipChecker**: Determines if a user owns a record, belongs to the record's team, or has shared access.
*  **Table**: Represents a merged set of permissions for a specific user, combining all their assigned roles.
*  **Map**: Formats ACL data for frontend consumption.

Sources: [application/Espo/Core/AclManager.php:84-110](application/Espo/Core/AclManager.php#L84-L110), [application/Espo/Core/Acl/Table/DefaultTable.php:49-54](application/Espo/Core/Acl/Table/DefaultTable.php#L49-L54)

### Frontend Structure
The frontend `AclManager` mirrors the backend logic to control UI elements. It manages a `data` object containing permission tables and uses `Acl` implementation classes for specific scopes.

Sources: [client/src/acl-manager.js:50-70](client/src/acl-manager.js#L50-L70), [client/src/acl.js:37-65](client/src/acl.js#L37-L65)

## Access Levels and Actions

Permissions are defined by actions and the extent (level) to which those actions are allowed.

### Supported Actions
The system recognizes standard actions for most scopes:
*  **Create**: Permission to create new records.
*  **Read**: Permission to view existing records.
*  **Edit**: Permission to modify records.
*  **Delete**: Permission to remove records.
*  **Stream**: Permission to access the activity stream.

Sources: [schema/metadata/scopes.json:96-102](schema/metadata/scopes.json#L96-L102), [client/src/views/role/record/table.js:52-52](client/src/views/role/record/table.js#L52)

### Permission Levels
Access levels determine the scope of a user's authority over records:

| Level | Description |
| :--- | :--- |
| `all` | Access to all records in the scope. |
| `team` | Access to records assigned to the user's teams. |
| `own` | Access only to records assigned to the user. |
| `yes` | Boolean access (used for Create or specific system permissions). |
| `no` | Access is forbidden. |

Sources: [schema/metadata/app/acl.json:54-63](schema/metadata/app/acl.json#L54-L63), [client/src/views/role/record/table.js:56-56](client/src/views/role/record/table.js#L56)

## Data Flow and Evaluation Logic

When a user requests access to an entity, the system follows a specific evaluation flow.

```mermaid
flowchart TD
    Start[Access Request] --> AdminCheck{Is User Admin?}
    AdminCheck -- Yes --> AdminMandatory[Apply Admin Mandatory ACL]
    AdminCheck -- No --> RoleMerge[Merge User Roles]
    
    AdminMandatory --> Allowed((Access Allowed))
    
    RoleMerge --> DefaultCheck{Is Action Defined?}
    DefaultCheck -- No --> StrictDefault[Apply Strict Defaults]
    DefaultCheck -- Yes --> MandatoryApply[Apply Mandatory ACL Overrides]
    
    StrictDefault --> LevelCheck
    MandatoryApply --> LevelCheck
    
    LevelCheck{Evaluate Level}
    LevelCheck -- all --> Allowed
    LevelCheck -- team --> TeamCheck{Is in User Team?}
    LevelCheck -- own --> OwnerCheck{Is User Owner?}
    LevelCheck -- no --> Denied((Access Denied))
    
    TeamCheck -- Yes --> Allowed
    TeamCheck -- No --> Denied
    OwnerCheck -- Yes --> Allowed
    OwnerCheck -- No --> Denied
```

The diagram illustrates the hierarchy of permission evaluation, starting from administrator overrides to specific role-based ownership checks.

Sources: [application/Espo/Core/Acl/Table/DefaultTable.php:127-160](application/Espo/Core/Acl/Table/DefaultTable.php#L127-L160), [client/src/acl.js:82-135](client/src/acl.js#L82-L135)

## Metadata Configuration

ACL behavior is driven by JSON metadata files. Developers configure scope availability and default behaviors through these schemas.

### Scope Definitions
The `scopes.json` file determines if an entity type participates in the ACL system.

*  `acl`: Enables/disables ACL for the scope.
*  `aclActionList`: Lists actions available for configuration in Roles.
*  `aclLevelList`: Lists levels available for the scope.
*  `aclFieldLevelDisabled`: Disables field-level security for the specific scope.

Sources: [schema/metadata/scopes.json:80-94](schema/metadata/scopes.json#L80-L94), [schema/metadata/scopes.json:115-118](schema/metadata/scopes.json#L115-L118)

### ACL Definitions
`aclDefs.json` identifies the specific classes used for custom logic:
*  `accessCheckerClassName`: Custom logic for scope-level access.
*  `ownershipCheckerClassName`: Custom logic for identifying record owners.
*  `readOwnerUserField`: Specifies which database field (e.g., `assignedUserId`) defines ownership.

Sources: [schema/metadata/aclDefs.json:10-25](schema/metadata/aclDefs.json#L10-L25)

## Field Level Security

The system supports granular control over individual fields within an entity. Users can be restricted from reading or editing specific attributes even if they have access to the record.

*  **Forbidden Fields**: The `getScopeForbiddenFieldList` function returns fields a user cannot access.
*  **Global Restrictions**: Metadata can mark fields as `onlyAdmin`, `readOnly`, or `internal` (writing allowed, reading forbidden).

Sources: [client/src/acl-manager.js:287-323](client/src/acl-manager.js#L287-L323), [schema/metadata/entityAcl.json:10-33](schema/metadata/entityAcl.json#L10-L33)

## Ownership and Team Logic

Ownership is determined by checking the record's assignment against the user's ID or Team IDs.

### Owner Identification
A user is considered an owner if their ID matches the `assignedUserId` or `createdById` fields, or if they are in the `assignedUsersIds` list for multi-user assignments.

Sources: [client/src/acl.js:210-244](client/src/acl.js#L210-L244)

### Team Identification
The system checks if any of the User's `teamIdList` intersect with the record's `teamsIds`. If the `teams` field is missing from the record and the user has no access to view teams, the system may default to allowing or denying based on `teamsFieldIsForbidden` settings.

Sources: [client/src/acl.js:252-278](client/src/acl.js#L252-L278)

## Summary

The Roles and ACL system provides a robust framework for managing multi-tenant and multi-user permissions. By combining metadata-driven configuration with dynamic ownership evaluation, it ensures that users only interact with data they are authorized to access. The system maintains strict separation between frontend UI enforcement and backend data validation to prevent unauthorized access via API.

Sources: [application/Espo/Core/AclManager.php:62-71](application/Espo/Core/AclManager.php#L62-L71), [client/src/acl-manager.js:46-49](client/src/acl-manager.js#L46-L49)
