---
title: "Background Jobs and Daemons"
wiki_page_id: "page-backend-jobs"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Core/Job/JobManager.php](application/Espo/Core/Job/JobManager.php)
- [application/Espo/Core/Job/JobRunner.php](application/Espo/Core/Job/JobRunner.php)
- [application/Espo/Core/Job/Processing/EnqueueDaemon.php](application/Espo/Core/Job/Processing/EnqueueDaemon.php)
- [application/Espo/Entities/Job.php](application/Espo/Entities/Job.php)
- [application/Espo/Core/Job/Job/Status.php](application/Espo/Core/Job/Job/Status.php)
- [application/Espo/Resources/metadata/app/scheduledJobs.json](application/Espo/Resources/metadata/app/scheduledJobs.json)
- [schema/metadata/app/scheduledJobs.json](schema/metadata/app/scheduledJobs.json)
</details>

# Background Jobs and Daemons

Background Jobs and Daemons execute asynchronous tasks within the EspoCRM platform to ensure heavy processing does not block the user interface. The system manages scheduled tasks, such as email synchronization and currency rate updates, alongside queue-based background processing.

The architecture utilizes a dedicated `Job` entity to track task state and a `JobManager` to coordinate execution across different queues and groups. Systems administrators configure these tasks via Scheduled Jobs, which are triggered by a system-level crontab.
Sources: [application/Espo/Core/Job/JobManager.php](application/Espo/Core/Job/JobManager.php), [application/Espo/Entities/Job.php](application/Espo/Entities/Job.php), [application/Espo/Resources/metadata/app/scheduledJobs.json](application/Espo/Resources/metadata/app/scheduledJobs.json)

## Job Architecture and Lifecycle

The background job system centers on the `Job` entity, which stores execution parameters, status, and results. Jobs transition through several states during their lifecycle, managed by the `EnqueueDaemon` and `JobRunner`.

### Job Entity Attributes
The `Job` entity includes metadata required for routing and execution:

| Attribute | Description |
| :--- | :--- |
| `status` | Current execution state (Pending, Ready, Running, Success, Failed). |
| `job` | The name of the job. |
| `className` | The PHP class implementing the job logic. |
| `executeTime` | The scheduled time for the job to run. |
| `attempts` | Number of remaining attempts for the job. |
| `data` | JSON object containing parameters for the job implementation. |
| `queue` | The specific queue assigned to the job. |

Sources: [application/Espo/Entities/Job.php:38-125](application/Espo/Entities/Job.php#L38-L125), [application/Espo/Core/Job/Job/Status.php:28-32](application/Espo/Core/Job/Job/Status.php#L28-L32)

### Execution Flow
The `EnqueueDaemon` picks pending jobs from the database and publishes them for processing. Once a job is ready, the `JobRunner` executes the PHP class defined in the job's `className` attribute.

```mermaid
flowchart TD
    A[Job Created: Pending] --> B{EnqueueDaemon}
    B -->|Pick Job| C[Set Status: Ready]
    C --> D[JobRunner Executes]
    D --> E[Set Status: Running]
    E --> F{Execution Success?}
    F -->|Yes| G[Status: Success]
    F -->|No| H[Status: Failed]
    H --> I{Attempts Left?}
    I -->|Yes| A
```

The diagram above shows the state transitions a job undergoes from creation to final resolution.
Sources: [application/Espo/Core/Job/Processing/EnqueueDaemon.php:97-142](application/Espo/Core/Job/Processing/EnqueueDaemon.php#L97-L142), [application/Espo/Core/Job/JobRunner.php](application/Espo/Core/Job/JobRunner.php), [application/Espo/Core/Job/Job/Status.php](application/Espo/Core/Job/Job/Status.php)

## Scheduled Jobs

Scheduled Jobs are persistent definitions used to generate job records at specific intervals using crontab notation. These are defined in metadata and managed through the "Scheduled Jobs" administrative interface.

### System Scheduled Jobs
EspoCRM includes several default system jobs for maintenance and integration:

*  **Cleanup**: Removes temporary files and logs (`1 1 * * 0`).
*  **CheckEmailAccounts**: Fetches new emails from configured IMAP accounts (`*/1 * * * *`).
*  **SyncCurrencyRates**: Updates exchange rates daily (`2 0 * * *`).
*  **ProcessWebhookQueue**: Dispatches pending webhooks (`*/2 * * * *`).

Sources: [application/Espo/Resources/metadata/app/scheduledJobs.json](application/Espo/Resources/metadata/app/scheduledJobs.json), [schema/metadata/app/scheduledJobs.json](schema/metadata/app/scheduledJobs.json)

### Job Implementation Interfaces
A scheduled job must point to a `jobClassName` that implements one of two interfaces:
1.  `Espo\Core\Job\Job`: Requires a preparator class to create job records.
2.  `Espo\Core\Job\JobDataLess`: A simple job that runs without specific input data.

Sources: [schema/metadata/app/scheduledJobs.json:19-26](schema/metadata/app/scheduledJobs.json#L19-L26), [application/Espo/Modules/Crm/Jobs/ControlKnowledgeBaseArticleStatus.php:30](application/Espo/Modules/Crm/Jobs/ControlKnowledgeBaseArticleStatus.php#L30)

## Job Processing and Queues

The `JobManager` organizes task execution into queues and groups. This prevents concurrent execution of related tasks that might conflict if run simultaneously.

### Sequential Processing
Jobs assigned to a specific `group` or `queue` are processed one by one. The `JobManager` provides methods to handle these:
*  `processQueue(string $queue, int $limit)`: Processes a specific named queue.
*  `processGroup(string $group, int $limit)`: Processes jobs belonging to a specific target group.
*  `processMainQueue()`: Handles the primary application job queue with weighted sub-queues.

Sources: [application/Espo/Core/Job/JobManager.php:45-77](application/Espo/Core/Job/JobManager.php#L45-L77)

### Weighted Queue Logic
The `processMainQueue` method distributes processing power between the standard queue and the `M0` queue by assigning each a weight (typically 0.5).
Sources: [application/Espo/Core/Job/JobManager.php:73-76](application/Espo/Core/Job/JobManager.php#L73-L76), [application/Espo/Core/Job/Processing/EnqueueDaemon.php:89-94](application/Espo/Core/Job/Processing/EnqueueDaemon.php#L89-L94)

## The Enqueue Daemon

The `EnqueueDaemon` (introduced in v10.1.0) is a background process that continuously monitors the database for `Pending` jobs. It runs in an infinite loop, picking jobs based on configured limits and intervals.

```mermaid
sequenceDiagram
    participant D as EnqueueDaemon
    participant P as Picker
    participant EM as EntityManager
    participant PUB as Publisher

    loop Every Interval
        D->>P: pick(params)
        P-->>D: List<Job>
        loop For Each Job
            D->>EM: fetchLocked(job)
            EM-->>D: Job Entity
            D->>EM: saveEntity(Status: Ready)
            D->>PUB: publish(job)
        end
    end
```

The sequence shows the daemon picking pending jobs, locking them for update, and publishing them to the runner.
Sources: [application/Espo/Core/Job/Processing/EnqueueDaemon.php:57-95](application/Espo/Core/Job/Processing/EnqueueDaemon.php#L57-L95)

### Daemon Parameters
The daemon behavior is controlled by the following parameters:
*  **Interval**: The time to wait between picking cycles (default is 1.0 second).
*  **Portion**: The maximum number of jobs to pick in one cycle (uses `maxPortion` from configuration).
*  **Limit**: A hard limit on the total number of jobs to process before the daemon exits.

Sources: [application/Espo/Core/Job/Processing/EnqueueDaemon.php:49-85](application/Espo/Core/Job/Processing/EnqueueDaemon.php#L49-L85)

## Summary

Background Jobs and Daemons provide a robust framework for asynchronous task execution in EspoCRM. By utilizing metadata-driven Scheduled Jobs and a database-backed Queue system, the platform ensures that system maintenance and integrations occur reliably without impacting user performance. The `EnqueueDaemon` acts as the primary engine for transitioning jobs into an executable state, while the `JobManager` ensures that tasks are routed through the correct sequential or parallel queues.
