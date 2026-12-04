---
title: "File Storage and MinIO Integration"
wiki_page_id: "page-data-storage-minio"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [AGENTS.md](AGENTS.md)
- [CHANGELOG.md](CHANGELOG.md)
- [tests/nurivoyage/smoke.py](tests/nurivoyage/smoke.py)
- [composer.json](composer.json)
- [tests/nurivoyage/release_1001.py](tests/nurivoyage/release_1001.py)
</details>

# File Storage and MinIO Integration

NuriVoyage uses a hybrid storage architecture that combines local staging with S3-compatible object storage. The system integrates MinIO for local development to handle private travel documents, such as passport photos and identity records. This integration ensures that record-level permissions apply to all accessed documents.

Sources: [README.md:1-25](README.md#L1-L25), [AGENTS.md:12-15](AGENTS.md#L12-L15), [CHANGELOG.md:88-95](CHANGELOG.md#L88-L95)

## System Architecture

The storage system utilizes the EspoCRM storage interface to manage file lifecycles. In the local development stack, MinIO serves as the primary object store. The backend connects to MinIO using S3-compatible configuration, which allows for a future transition to AWS S3 without changing the application logic.

### Storage Components

The following diagram illustrates the relationship between the CRM application, the database, and the object storage service.

```mermaid
flowchart TD
    subgraph LocalStack [Local Development Stack]
        CRM[CRM Container] -->|Metadata| DB[(MariaDB)]
        CRM -->|Binary Objects| MinIO[MinIO Container]
        Daemon[Daemon Process] -->|Move Staged Files| MinIO
    end
    User[Sales/Ops User] -->|API Request| CRM
```

The CRM handles metadata via MariaDB while offloading binary data to MinIO. A daemon process moves small API uploads from local staging to the permanent object store.
Sources: [README.md:65-72](README.md#L65-L72), [tests/nurivoyage/smoke.py:85-92](tests/nurivoyage/smoke.py#L85-L92), [AGENTS.md:13](AGENTS.md#L13)

### Integration Technical Details
The system requires specific environment variables and dependencies to maintain the S3-compatible link.

| Component | Specification | Description |
|---|---|---|
| **Storage Driver** | league/flysystem-async-aws-s3 | PSR-compliant S3 adapter for PHP |
| **Object Store** | MinIO (Pinned Source) | AGPLv3 compliant local S3 server |
| **Staging Path** | `data/upload` | Temporary local storage for initial API uploads |
| **Ports** | 9000 (API), 9001 (Console) | Communication ports for MinIO services |

Sources: [composer.json:44](composer.json#L44), [README.md:14-22](README.md#L14-L22), [README.md:70-74](README.md#L70-L74)

## Document Lifecycle and Security

Access to files is strictly governed by CRM record permissions. Users cannot read MinIO objects directly without authentication; the CRM acts as a gateway to verify role boundaries.

### File Upload and Persistence Flow

Small API uploads follow a staged progression before reaching permanent storage.

```mermaid
sequenceDiagram
    participant U as User
    participant C as CRM API
    participant L as Local Disk
    participant M as MinIO Store
    participant D as Daemon Job

    U->>C: POST /api/v1/Attachment
    C->>L: Save to data/upload
    C-->>U: Return Attachment ID
    Note over L,M: File is staged
    D->>L: Identify staged files
    D->>M: PUT object to bucket
    M-->>D: Confirm success
    D->>L: Delete staged file
```

The daemon ensures that files are eventually moved from the CRM container's local disk to the persistent MinIO volume.
Sources: [README.md:70-74](README.md#L70-L74), [tests/nurivoyage/smoke.py:85-110](tests/nurivoyage/smoke.py#L85-L110)

### Security Constraints
*  **Role Boundaries**: Files like passport photos (Stage 7) are restricted to specific roles such as Sales and Operations.
*  **Access Verification**: The smoke tests verify that anonymous requests and unauthorized roles receive HTTP 403 or 404 errors when attempting to access attachments.
*  **Data Persistence**: MinIO objects are stored in Docker named volumes to survive container restarts (`scripts/local stop`).

Sources: [tests/nurivoyage/smoke.py:92-105](tests/nurivoyage/smoke.py#L92-L105), [README.md:46-52](README.md#L46-L52), [CHANGELOG.md:118-125](CHANGELOG.md#L118-L125)

## Management and Maintenance

Administrators manage storage through standard CRM entities and CLI tools provided in the NuriVoyage fork.

### Key Operations
1.  **Backup**: `scripts/local backup` captures the SQL database, runtime files, and MinIO objects into a compressed archive with SHA-256 checksums.
2.  **Restore**: `scripts/local restore` replaces local data with a snapshot, recovering both database records and MinIO binary objects.
3.  **Cleanup**: Deleting an `Attachment` record through the CRM API triggers the deletion of the corresponding object in the MinIO bucket.

Sources: [README.md:38-45](README.md#L38-L45), [tests/nurivoyage/smoke.py:126-140](tests/nurivoyage/smoke.py#L126-L140)

### Configuration Parameters
Configuration is handled via the `.env` file generated during the `configure` step.

```text
MINIO_ROOT_USER=CHANGE_ME
MINIO_ROOT_PASSWORD=CHANGE_ME
MINIO_BUCKET=nurivoyage-private
ESPO_STORAGE_TYPE=S3
```

Sources: [README.md:20-22](README.md#L20-L22), [tests/nurivoyage/smoke.py:96](tests/nurivoyage/smoke.py#L96)

## Summary
The File Storage system provides a secure, scalable method for handling sensitive travel documents. By integrating MinIO via an S3-compatible interface, the project maintains high security through CRM-mediated access while ensuring infrastructure readiness for eventual cloud deployment. Management tasks are automated through scripts that synchronize database states with physical object storage.

Sources: [README.md:65-75](README.md#L65-L75), [AGENTS.md:13-15](AGENTS.md#L13-L15)
