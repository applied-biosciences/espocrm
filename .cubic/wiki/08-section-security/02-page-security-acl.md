---
title: "Roles and Access Control (ACL)"
wiki_page_id: "page-security-acl"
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
</details>

# Roles and Access Control (ACL)

The Access Control List (ACL) system governs user permissions for scopes (entity types), specific records, and fields. It determines the actions a user can perform, such as creating, reading, editing, or deleting data. The system merges multiple roles assigned to a user into a unified permission table that the application queries during runtime.

## Architecture and Components

The ACL architecture utilizes a centralized manager to coordinate access checks across the backend (PHP) and frontend (JavaScript). The system relies on metadata definitions and a table-based permission structure.

### Core Backend Classes
*  **AclManager**: Acts as the central entry point for access checking. It creates access checkers, ownership checkers, and permission tables for users.
*  **AccessChecker**: Executes scope-level and action-level checks.
*  **OwnershipChecker**: Determines if a user owns a record or belongs to the team assigned to the record.
*  **DefaultTable**: Generates a merged permission table for a specific user based on their assigned roles.

Sources: `[application/Espo/Core/AclManager.php:57-80]`, `[application/Espo/Core/Acl/Table/DefaultTable.php:39-45]`

### Client-Side Components
*  **AclManager (Client)**: Manages local access data for the single-page application. It caches forbidden fields and attributes to optimize UI rendering.
*  **Acl (Client)**: Provides internal logic for checking access to scopes and models within the browser.

Sources: `[client/src/acl-manager.js:33-58]`, `[client/src/acl.js:18-25]`

### Data Flow Overview

The following diagram illustrates how the `AclManager` coordinates with other components to resolve an access request.

```mermaid
flowchart TD
    UserRequest[Access Check Request] --> Manager[AclManager]
    Manager --> UserObj[Get User Object]
    Manager --> TableFac[TableFactory: Create User Table]
    TableFac --> RoleProv[RoleListProvider: Get Assigned Roles]
    RoleProv --> Merge[Merge Roles into Table]
    Merge --> Manager
    Manager --> Checker[AccessChecker: Execute Action Logic]
    Checker --> Result{Access Allowed?}
    Result -- Yes --> Grant[Allow Action]
    Result -- No --> Deny[Deny Action]
```

Sources: `[application/Espo/Core/AclManager.php:82-130]`, `[application/Espo/Core/Acl/Table/DefaultTable.php:127-155]`

## Access Levels and Actions

The system defines specific levels that quantify the extent of access granted for various actions.

### Action Types
The standard set of actions controlled by ACL includes:
*  `create`
*  `read`
*  `edit`
*  `delete`
*  `stream`

Sources: `[schema/metadata/scopes.json:96-102]`, `[client/src/acl-manager.js:28]`

### Level Definitions
Levels represent the visibility and modification scope available to the user.

| Level | Description |
| :--- | :--- |
| `all` | Access to all records within the scope. |
| `team` | Access to records assigned to the user's teams. |
| `own` | Access only to records assigned to the user or created by the user. |
| `yes` | Boolean grant (used for actions like 'create' or specific permissions). |
| `no` | Access explicitly denied. |

Sources: `[schema/metadata/app/acl.json:54-58]`, `[application/Espo/Core/Acl/Table/DefaultTable.php:66-72]`

## Permission Merging Logic

When a user has multiple roles, the `DefaultTable` class merges these roles into a single set of permissions. The merging logic follows a "most permissive" rule: if any role grants a higher level of access, that level is applied to the user's effective permissions.

### Merging Sequence
1.  **Retrieve Roles**: The `RoleListProvider` fetches all roles assigned to the user.
2.  **Merge Scopes**: For each scope, the system compares the access levels across roles.
3.  **Apply Defaults**: If access is not defined in roles, the `strictDefault` metadata is applied.
4.  **Apply Mandatory**: The system forcibly applies `mandatory` permissions, which override role settings.
5.  **Admin Override**: For administrator users, the system applies the highest levels or `adminMandatory` settings.

Sources: `[application/Espo/Core/Acl/Table/DefaultTable.php:118-175]`

## Field-Level Security

ACL controls access to specific fields within an entity. This prevents users from viewing or editing sensitive data even if they have access to the record itself.

*  **Forbidden Fields**: The `getScopeForbiddenFieldList` function returns a list of fields a user cannot access for a given action (read or edit).
*  **Metadata Configuration**: The `entityAcl.json` schema defines field properties like `forbidden`, `internal` (write-only), and `onlyAdmin`.
*  **System Restrictions**: Fields can be marked as `readOnly` for all users or `nonAdminReadOnly`.

Sources: `[client/src/acl-manager.js:338-379]`, `[schema/metadata/entityAcl.json:8-37]`, `[application/Espo/Core/AclManager.php:511-536]`

## Ownership and Team Verification

The system validates access to specific records by checking relationship fields.

```mermaid
sequenceDiagram
    participant Manager as AclManager
    participant OwnChecker as OwnershipChecker
    participant Entity as Record/Entity
    Manager->>OwnChecker: checkOwnershipOwn(User, Entity)
    OwnChecker->>Entity: Get assignedUserId / createdById
    Entity-->>OwnChecker: ID Value
    alt User ID matches
        OwnChecker-->>Manager: true (Is Owner)
    else No Match
        OwnChecker-->>Manager: false
    end
```

Sources: `[application/Espo/Core/AclManager.php:346-373]`, `[client/src/acl.js:154-188]`

### Ownership Logic Details
*  **Assigned User**: Checked via the `assignedUserId` field.
*  **Created By**: Checked via the `createdById` field if `assignedUser` is not present or not set.
*  **Team Access**: The `checkInTeam` function compares the user's `teamsIds` with the record's `teamsIds`. If there is an intersection, access is granted at the `team` level.
*  **Collaborators**: The `checkIsShared` function checks if the user is listed in the record's collaborators link.

Sources: `[client/src/acl.js:197-226]`, `[application/Espo/Core/AclManager.php:388-399]`

## Configuration Metadata

ACL behavior is configured through JSON metadata files.

| File Path | Purpose |
| :--- | :--- |
| `schema/metadata/app/acl.json` | Global ACL parameters, mandatory levels, and strict defaults. |
| `schema/metadata/scopes.json` | Defines if a scope has ACL enabled and which actions/levels are available. |
| `schema/metadata/aclDefs.json` | Maps access checker and ownership checker classes to specific scopes. |
| `schema/metadata/entityAcl.json` | Defines field-level and link-level restrictions for entities. |

Sources: `[schema/metadata/app/acl.json]`, `[schema/metadata/scopes.json:96-180]`, `[schema/metadata/aclDefs.json]`, `[schema/metadata/entityAcl.json]`

The ACL system ensures that data security is maintained by combining rigid metadata-driven rules with flexible, role-based user assignments. It effectively manages permissions from the broad scope level down to individual field attributes.
