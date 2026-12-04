---
title: "File Storage and MinIO"
wiki_page_id: "data-storage-minio"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [AGENTS.md](AGENTS.md)
- [tests/nurivoyage/smoke.py](tests/nurivoyage/smoke.py)
- [application/Espo/Tools/ExportCustom/ExportCustom.php](application/Espo/Tools/ExportCustom/ExportCustom.php)
- [CHANGELOG.md](CHANGELOG.md)
</details>

# File Storage and MinIO

NuriVoyage manages private documents and file attachments using an abstraction layer that supports both local and cloud-based object storage. In the local development environment, the system uses MinIO, an Open Source object store, to provide an S3-compatible interface for file persistence. This architecture ensures that sensitive documents, such as traveller passport photos and travel documents, are stored securely and accessed only through authenticated CRM record permissions.

The file storage system integrates with the EspoCRM `Attachment` entity. Small API uploads are sent directly to the object store, while other documents may stage in `data/upload` before being moved by a background daemon job to permanent storage.

Sources: [README.md:44-46](README.md#L44-L46), [README.md:105-108](README.md#L105-L108), [CHANGELOG.md:118-120](CHANGELOG.md#L118-L120)

## Local Storage Architecture

The local development stack utilizes a Docker-managed MinIO instance to simulate cloud storage. MinIO is built from a pinned upstream source and serves as the primary object store for the NuriVoyage platform during the development and testing phases.

### Infrastructure Components

*  **MinIO Service**: A containerized object storage server running on port 9000 (API) and 9001 (Console).
*  **Persistent Volumes**: Docker-named volumes persist MinIO objects across container restarts.
*  **Storage Adapter**: The application uses an S3-compatible adapter to communicate with MinIO, facilitating a future transition to AWS S3 without code changes.

Sources: [README.md:21-25](README.md#L21-L25), [README.md:68-71](README.md#L68-L71), [AGENTS.md:13-14](AGENTS.md#L13-L14)

### Data Flow for File Operations

When a user uploads a file, the system creates an `Attachment` record in MariaDB and stores the binary data in MinIO. Access is restricted; files must be accessed through the CRM so that record-level permissions apply.

```mermaid
flowchart TD
    User[User Interface] -->|Upload File| API[REST API]
    API -->|Create Record| DB[(MariaDB: Attachment)]
    API -->|Store Object| MinIO[MinIO Object Store]
    
    User -->|Request File| API
    API -->|Check Permissions| DB
    DB -->|Authorized| MinIO
    MinIO -->|File Stream| User
```

The diagram shows the interaction between the User Interface, the REST API, the metadata database, and the MinIO object store during file transactions.
Sources: [README.md:44-46](README.md#L44-L46), [tests/nurivoyage/smoke.py:84-98](tests/nurivoyage/smoke.py#L84-L98)

## Implementation Details

### Attachment Management
The `Attachment` entity acts as the metadata layer for all files. It stores the file name, MIME type, size, and its relationship to other entities (e.g., `NvTravelDocument`).

| Field | Purpose |
| :--- | :--- |
| `id` | Unique identifier used as the object key in MinIO. |
| `name` | Original filename of the upload. |
| `type` | MIME type (e.g., `image/png`, `application/pdf`). |
| `role` | Functional role of the file (e.g., `Attachment`, `ExportFile`). |
| `size` | File size in bytes. |

Sources: [tests/nurivoyage/smoke.py:86-88](tests/nurivoyage/smoke.py#L86-L88), [application/Espo/Tools/ExportCustom/ExportCustom.php:193-199](application/Espo/Tools/ExportCustom/ExportCustom.php#L193-L199)

### File Storage Manager
The `FileStorageManager` is the core PHP component responsible for streaming data to and from the configured storage engine. It abstracts the underlying storage logic from the tools that generate or process files, such as the `ExportCustom` tool.

```php
// Example of storing a generated ZIP file
$attachment = $this->entityManager->getRDBRepositoryByClass(Attachment::class)->getNew();
$attachment->setName($data->folder . '.zip')
           ->setRole(Attachment::ROLE_EXPORT_FILE)
           ->setType('application/zip');
$this->entityManager->saveEntity($attachment);

$resource = fopen($zipFile, 'r');
$this->fileStorageManager->putStream($attachment, Utils::streamFor($resource));
```

Sources: [application/Espo/Tools/ExportCustom/ExportCustom.php:191-209](application/Espo/Tools/ExportCustom/ExportCustom.php#L191-L209)

## Security and Validation

### Access Control
NuriVoyage enforces strict role boundaries for file access. For example, private passport photos attached to `Traveller` records are protected by CRM-level ACLs. Automated smoke tests verify that anonymous users and unauthorized roles (like Sales agents accessing certain Operations documents) receive `403 Forbidden` or `404 Not Found` responses when attempting direct downloads.

Sources: [tests/nurivoyage/smoke.py:90-98](tests/nurivoyage/smoke.py#L90-L98), [CHANGELOG.md:121-122](CHANGELOG.md#L121-L122)

### Automated Testing
The `scripts/local smoke` command validates the integrity of the storage system through several checks:
1.  **Upload/Download**: Confirms a synthetic PNG can be uploaded and retrieved with byte-for-byte accuracy.
2.  **Persistence**: Ensures objects survive a `docker compose restart minio` event.
3.  **Deletion**: Verifies that removing an `Attachment` record through the CRM triggers the deletion of the corresponding object in MinIO.
4.  **Public Access Block**: Confirms that MinIO objects are not publicly readable via direct URL without CRM authorization.

Sources: [README.md:60-63](README.md#L60-L63), [tests/nurivoyage/smoke.py:84-110](tests/nurivoyage/smoke.py#L84-L110)

## Backup and Recovery
File storage is included in the project's local backup utility. The `scripts/local backup` command creates a snapshot that includes:
*  The MariaDB SQL export.
*  A compressed archive of MinIO objects.
*  A `manifest.json` with SHA-256 checksums to ensure data integrity.

Sources: [README.md:48-52](README.md#L48-L52), [tests/nurivoyage/smoke.py:144-152](tests/nurivoyage/smoke.py#L144-L152)

## Summary
The File Storage and MinIO module provides a robust, S3-compatible foundation for managing the travel platform's sensitive documents. By utilizing MinIO locally, the system maintains high fidelity with future AWS S3 production environments while ensuring all file interactions remain governed by the CRM's security and auditing frameworks.
