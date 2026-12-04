---
title: "Calendars, Activities, and Tasks"
wiki_page_id: "page-core-crm-activities"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Modules/Crm/Entities/Call.php](application/Espo/Modules/Crm/Entities/Call.php)
- [application/Espo/Modules/Crm/Entities/Meeting.php](application/Espo/Modules/Crm/Entities/Meeting.php)
- [application/Espo/Modules/Crm/Entities/Task.php](application/Espo/Modules/Crm/Entities/Task.php)
- [application/Espo/Modules/Crm/Resources/metadata/app/entityManagerParams.json](application/Espo/Modules/Crm/Resources/metadata/app/entityManagerParams.json)
- [application/Espo/Resources/i18n/en_US/Admin.json](application/Espo/Resources/i18n/en_US/Admin.json)
</details>

# Calendars, Activities, and Tasks

Activities represent time-based interactions and actionable items within the CRM. This module encompasses three primary entity types: **Calls**, **Meetings**, and **Tasks**. These entities allow users to schedule engagements, track history, and manage pending workloads.

These components integrate with the Calendar system to provide a visual timeline of scheduled events. Users manage these entities through specialized views such as Kanban for Tasks or activity lists for Meetings and Calls. Sources: [application/Espo/Modules/Crm/Resources/i18n/el_GR/Global.json](application/Espo/Modules/Crm/Resources/i18n/el_GR/Global.json), [application/Espo/Resources/i18n/en_US/Admin.json:115](application/Espo/Resources/i18n/en_US/Admin.json#L115)

## Activity Architecture

The system categorizes Calls and Meetings under a broader `@Event` template in the metadata. This template defines shared behavior for time-bound events, including status lists for activities, history, and cancellations.

### Entity Relationship Diagram
The following diagram illustrates the relationship between the core activity entities and their common attributes managed via the Entity Manager.

```mermaid
erDiagram
    ACTIVITY {
        string status
        datetime dateStart
        datetime dateEnd
    }
    EVENT {
        string activityStatusList
        string historyStatusList
    }
    CALL ||--|> EVENT : inherits
    MEETING ||--|> EVENT : inherits
    TASK ||--|> ACTIVITY : implements
    EVENT ||--|> ACTIVITY : implements
```

Sources: [application/Espo/Modules/Crm/Resources/metadata/app/entityManagerParams.json:444-500](application/Espo/Modules/Crm/Resources/metadata/app/entityManagerParams.json#L444-L500)

## Calls and Meetings

Calls and Meetings represent scheduled engagements. They share a status-based lifecycle that determines if an item appears in the "Activities" (planned) or "History" (past/completed) panels.

### Lifecycle Management
The `EntityManager` defines specific parameters for these entities to categorize their state:
*  **activityStatusList**: Statuses that keep the record in the active calendar and activity list.
*  **historyStatusList**: Statuses that move the record to the history panel.
*  **completedStatusList**: Statuses marking the event as successfully finished.
*  **canceledStatusList**: Statuses marking the event as void.

| Parameter | Call | Meeting | Description |
| :--- | :--- | :--- | :--- |
| `activityStatusList` | Supported | Supported | Determines active visibility in dashboards. |
| `historyStatusList` | Supported | Supported | Determines visibility in historical logs. |
| `lockable` | True | True | Prevents concurrent editing if enabled. |

Sources: [application/Espo/Modules/Crm/Resources/metadata/app/entityManagerParams.json:344-406](application/Espo/Modules/Crm/Resources/metadata/app/entityManagerParams.json#L344-L406), [application/Espo/Modules/Crm/Entities/Call.php:33](application/Espo/Modules/Crm/Entities/Call.php#L33), [application/Espo/Modules/Crm/Entities/Meeting.php:33](application/Espo/Modules/Crm/Entities/Meeting.php#L33)

## Tasks

Tasks represent actionable items that may or may not have a specific duration but focus on completion. Unlike Meetings or Calls, Tasks utilize a `completedStatusList` to drive the "Closed" state in Kanban and list views.

### Task Attributes
Tasks include metadata for:
*  **Collaborators**: Allows multiple users to work on a single task. Sources: [application/Espo/Modules/Crm/Resources/metadata/app/entityManagerParams.json:417](application/Espo/Modules/Crm/Resources/metadata/app/entityManagerParams.json#L417)
*  **Assigned Users**: Defines the primary owners of the task. Sources: [application/Espo/Modules/Crm/Resources/metadata/app/entityManagerParams.json:425](application/Espo/Modules/Crm/Resources/metadata/app/entityManagerParams.json#L425)
*  **Status Management**: Uses `completedStatusList` and `canceledStatusList` to manage the record lifecycle. Sources: [application/Espo/Modules/Crm/Resources/metadata/app/entityManagerParams.json:409-416](application/Espo/Modules/Crm/Resources/metadata/app/entityManagerParams.json#L409-L416)

### Task State Flow
The following flowchart describes how a Task transitions based on its status metadata.

```mermaid
flowchart TD
    New[New Task] --> Active{Status in Activity List?}
    Active -- Yes --> Dashboard[Display in My Tasks]
    Active -- No --> CheckComp{In Completed List?}
    CheckComp -- Yes --> History[Move to History]
    CheckComp -- No --> Cancelled[Mark Canceled]
```

Sources: [application/Espo/Modules/Crm/Resources/metadata/app/entityManagerParams.json:408-442](application/Espo/Modules/Crm/Resources/metadata/app/entityManagerParams.json#L408-L442)

## Configuration and Administration

System administrators configure Activities through the **Entity Manager** and **Working Time Calendars**. 

### Metadata Parameters
The system uses `entityManagerParams.json` to define how these entities behave in the UI. For instance, the `@Event` group applies common ACL (Access Control List) links to both Meetings and Calls, specifically for `contactLink` and `accountLink`. Sources: [application/Espo/Modules/Crm/Resources/metadata/app/entityManagerParams.json:480-496](application/Espo/Modules/Crm/Resources/metadata/app/entityManagerParams.json#L480-L496)

| Admin Label | Key | Purpose |
| :--- | :--- | :--- |
| **Scheduled Jobs** | `Scheduled Jobs` | Executes background tasks like reminders. |
| **Working Time Calendars** | `Working Time Calendars` | Defines available hours for scheduling activities. |
| **Kanban** | `kanban` | View mode for managing Tasks by status columns. |

Sources: [application/Espo/Resources/i18n/en_US/Admin.json:23, 102, 115](application/Espo/Resources/i18n/en_US/Admin.json#L23)

### Summary
The Activity module provides a unified framework for time management and task execution. By utilizing shared metadata templates like `@Event`, the system ensures consistent status tracking for Meetings and Calls while allowing Tasks to operate on a distinct completion-oriented lifecycle. This structure supports collaborative work through assigned users and integrated calendar views.
