---
title: "Background Jobs and Webhooks"
wiki_page_id: "backend-jobs-webhooks"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Resources/metadata/app/scheduledJobs.json](application/Espo/Resources/metadata/app/scheduledJobs.json)
- [schema/metadata/app/scheduledJobs.json](schema/metadata/app/scheduledJobs.json)
- [application/Espo/Classes/Jobs/ProcessWebhookQueue.php](application/Espo/Classes/Jobs/ProcessWebhookQueue.php)
- [application/Espo/Classes/AppInfo/Jobs.php](application/Espo/Classes/AppInfo/Jobs.php)
- [application/Espo/Modules/Crm/Jobs/ControlKnowledgeBaseArticleStatus.php](application/Espo/Modules/Crm/Jobs/ControlKnowledgeBaseArticleStatus.php)
- [README.md](README.md)
</details>

# Background Jobs and Webhooks

Background jobs and webhooks automate repetitive tasks and facilitate external system integrations within EspoCRM. The background job system executes asynchronous tasks using a cron-based scheduler, handling operations such as email notifications, data cleanup, and status updates. Webhooks provide a mechanism for real-time data synchronization by queuing and processing outgoing HTTP requests to external endpoints.

Sources: [README.md](README.md), [application/Espo/Resources/i18n/en_US/Admin.json](application/Espo/Resources/i18n/en_US/Admin.json)

## Background Jobs Architecture

EspoCRM uses a job management system to execute tasks in the background without blocking user interface operations. These jobs are typically triggered by a system crontab and are defined via metadata.

### Job Definitions and Types
Jobs are categorized into system-defined and administrator-defined tasks. A job definition requires a specific class implementation and optional scheduling information.

*  **Job Interfaces**: Jobs must implement either `Espo\Core\Job\Job` or `Espo\Core\Job\JobDataLess`. The `JobDataLess` interface is used for simple tasks that do not require external data preparation.
*  **Preparators**: An optional preparator class (implementing `Espo\Core\Job\Preparator`) can be used to create job records dynamically, such as generating individual jobs for multiple email accounts.

Sources: [schema/metadata/app/scheduledJobs.json:15-35](schema/metadata/app/scheduledJobs.json#L15-L35), [application/Espo/Modules/Crm/Jobs/ControlKnowledgeBaseArticleStatus.php:33](application/Espo/Modules/Crm/Jobs/ControlKnowledgeBaseArticleStatus.php#L33)

### Execution Flow
The following diagram illustrates how the system identifies and runs a scheduled job.

```mermaid
flowchart TD
    CRON[System Cron Trigger] --> JM[Job Manager]
    JM --> META{Check Metadata}
    META --> |JobDataLess| JDL[Execute run method]
    META --> |Job with Preparator| PREP[Execute Preparator]
    PREP --> JR[Create Job Records]
    JR --> JEXEC[Execute Job]
    JDL --> END[Job Finished]
    JEXEC --> END
```

The application checks metadata for available jobs and executes the corresponding class methods.

Sources: [schema/metadata/app/scheduledJobs.json](schema/metadata/app/scheduledJobs.json), [application/Espo/Classes/AppInfo/Jobs.php:39-50](application/Espo/Classes/AppInfo/Jobs.php#L39-L50)

## Scheduled Jobs Configuration

System jobs are defined in `application/Espo/Resources/metadata/app/scheduledJobs.json`. These include core maintenance tasks, sync operations, and queue processing.

| Job Name | Scheduling | Purpose |
| :--- | :--- | :--- |
| `ProcessJobQueueQ0` | `* * * * *` | High-frequency job queue processing. |
| `Cleanup` | `1 1 * * 0` | Weekly system data cleanup. |
| `AuthTokenControl` | `*/6 * * * *` | Management of active authentication sessions. |
| `SendEmailNotifications` | `*/2 * * * *` | Processing of outgoing system notifications. |
| `SyncCurrencyRates` | `2 0 * * *` | Daily synchronization of exchange rates. |
| `CheckEmailAccounts` | `*/1 * * * *` | Checking IMAP/SMTP accounts for new mail. |

Sources: [application/Espo/Resources/metadata/app/scheduledJobs.json:1-80](application/Espo/Resources/metadata/app/scheduledJobs.json#L1-L80)

## Webhook System

The webhook system manages outgoing signals to external services. Instead of immediate execution, webhooks are placed in a queue to ensure system stability and provide retry capabilities if the destination is unavailable.

### Webhook Queue Processing
Webhooks are processed by a dedicated background job. The `ProcessWebhookQueue` job triggers the `Queue` manager to send pending payloads.

```mermaid
sequenceDiagram
    participant S as System Event
    participant Q as Webhook Queue
    participant J as ProcessWebhookQueue Job
    participant E as External Endpoint
    S->>Q: Insert Webhook Record
    Note over J: Runs every 2 minutes
    J->>Q: process()
    Q->>E: POST Request (Payload)
    E-->>Q: 200 OK / Error
    alt Success
        Q->>Q: Mark as Sent
    else Failure
        Q->>Q: Schedule Retry
    end
```

The processing job `ProcessWebhookQueue` is scheduled to run every two minutes by default.

Sources: [application/Espo/Classes/Jobs/ProcessWebhookQueue.php:32-40](application/Espo/Classes/Jobs/ProcessWebhookQueue.php#L32-L40), [application/Espo/Resources/metadata/app/scheduledJobs.json:67-71](application/Espo/Resources/metadata/app/scheduledJobs.json#L67-L71)

## Implementation Example: Knowledge Base Article Control

The `ControlKnowledgeBaseArticleStatus` job demonstrates a practical application of the background job system. It automatically archives articles that have reached their expiration date.

1.  **Retrieve Metadata**: The job fetches active status options for Knowledge Base articles.
2.  **Filter Entities**: It queries the database for articles where `expirationDate` is less than or equal to the current system date.
3.  **Update Status**: It sets the status to `Archived` for each matching record and saves the entity.

Sources: [application/Espo/Modules/Crm/Jobs/ControlKnowledgeBaseArticleStatus.php:40-58](application/Espo/Modules/Crm/Jobs/ControlKnowledgeBaseArticleStatus.php#L40-L58)

## System Requirements and Monitoring

To ensure background jobs and webhooks function correctly, the system environment must meet specific criteria.

*  **Crontab Setup**: A system cron job must be configured to call the EspoCRM binary. Without this, inbound emails, notifications, and webhooks will not process.
*  **Logging**: Errors related to job execution are recorded in `data/logs/daemon.log` or via the application log in the Admin interface.
*  **Health Checks**: Local development tools provide scripts like `scripts/local health-check` to verify the state of the job runner.

Sources: [README.md](README.md), [application/Espo/Resources/i18n/en_US/Admin.json:200-205](application/Espo/Resources/i18n/en_US/Admin.json#L200-L205), [install/core/i18n/en_US/install.json:44](install/core/i18n/en_US/install.json#L44)

## Summary

Background jobs and webhooks are essential for the asynchronous automation of EspoCRM. The job system relies on a cron-driven scheduler and metadata-defined classes to perform maintenance and business logic. Webhooks extend this automation to external systems by queuing HTTP signals and processing them through a dedicated background task, ensuring reliable data flow and system responsiveness.
