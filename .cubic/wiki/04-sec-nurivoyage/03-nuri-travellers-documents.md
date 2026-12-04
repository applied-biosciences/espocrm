---
title: "Travellers and Travel Documents"
wiki_page_id: "nuri-travellers-documents"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](v10.0.11.00/README.md)
- [CHANGELOG.md](v10.0.11.00/CHANGELOG.md)
- [scripts/nurivoyage/bootstrap.php](v10.0.11.00/scripts/nurivoyage/bootstrap.php)
- [tests/nurivoyage/smoke.py](v10.0.11.00/tests/nurivoyage/smoke.py)
- [tests/nurivoyage/release_1001.py](v10.0.11.00/tests/nurivoyage/release_1001.py)
- [AGENTS.md](v10.0.11.00/AGENTS.md)
</details>

# Travellers and Travel Documents

Travellers and Travel Documents represent the identity and verification core of the NuriVoyage platform. The system manages personal identity records for passengers and links them to specific travel authorizations and itineraries. It maintains strict data boundaries, ensuring that sensitive identity information such as passport photos and document metadata are stored securely using the platform's storage interface.

The module supports a group booking model where a single billing customer links to a lead traveller and multiple group members. Each member is represented by a `NvTraveller` record, which serves as a passenger manifest entry. These records associate with `NvTravelDocument` entities for managing passports, visas, and other identity verifications.

Sources: [README.md:108-112](README.md#L108-L112), [CHANGELOG.md:83-93](CHANGELOG.md#L83-L93), [CHANGELOG.md:120-123](CHANGELOG.md#L120-L123)

## Architecture and Data Relationships

The NuriVoyage architecture uses a relational model to link billing accounts (Customers) to individual passengers (Travellers). A `NvBooking` record acts as the central hub, connecting a Customer to a manifest of one or more Travellers. Each `NvTraveller` can have multiple associated `NvTravelDocument` records.

### Entity Relationship Model

The following diagram illustrates the relationships between customers, bookings, travellers, and their documents.

```mermaid
erDiagram
    ACCOUNT ||--o{ NV_BOOKING : "billing for"
    ACCOUNT ||--o{ NV_TRAVELLER : "has members"
    NV_BOOKING ||--o{ NV_TRAVELLER : "manifest contains"
    NV_TRAVELLER ||--o{ NV_TRAVEL_DOCUMENT : "owns"
    NV_TRAVELLER ||--|| ATTACHMENT : "has passport photo"
    NV_TRAVEL_DOCUMENT ||--|| ATTACHMENT : "stores file"
```

The diagram shows that while an Account represents the billing entity, the `NvTraveller` represents the physical person traveling, allowing for complex group structures where one account pays for many individuals.
Sources: [README.md:108-116](README.md#L108-L116), [CHANGELOG.md:95-103](CHANGELOG.md#L95-L103)

## Traveller Management (`NvTraveller`)

The `NvTraveller` entity stores identity and booking association data. Each record can be linked to a Customer by a Customer Number or to a Booking by a Traveller Number.

*  **Group Links:** Travellers are managed via the "Group Travellers" panel on Customer records or the "Travellers" panel on Booking records.
*  **Identity Photos:** Each traveller record supports a private passport photo attachment.
*  **Permissions:** Traveller records and their passport photos are readable by all defined application roles, including Sales Agents and Operations.

Sources: [README.md:108-116](README.md#L108-L116), [CHANGELOG.md:88-93](CHANGELOG.md#L88-L93)

### Traveller Data Model
| Field | Type | Description |
| :--- | :--- | :--- |
| `name` | Person Name | Full name of the traveller |
| `customerId` | Link | Foreign key to the parent Customer (Account) |
| `bookingId` | Link | Foreign key to the specific Itinerary/Booking |
| `passportPhoto` | Attachment | Private image file of the traveller |

Sources: [scripts/nurivoyage/bootstrap.php:200-205](scripts/nurivoyage/bootstrap.php#L200-L205), [CHANGELOG.md:88-93](CHANGELOG.md#L88-L93)

## Travel Documents (`NvTravelDocument`)

`NvTravelDocument` manages the metadata and digital copies of travel authorizations. This entity supports the verification lifecycle for passports and visas.

*  **Storage:** Documents are stored using EspoCRM's storage interface. In local development, this defaults to a private MinIO bucket; in production, it uses S3-compatible storage.
*  **Verification:** The system tracks document issuing metadata and verification status.
*  **Lifecycle:** Stage 12 added controls for document expiry alerts, verification history, and retention rules.

Sources: [AGENTS.md:13-13](AGENTS.md#L13), [CHANGELOG.md:120-123](CHANGELOG.md#L120-L123), [CHANGELOG.md:131-133](CHANGELOG.md#L131-L133)

### Document Verification Workflow

```mermaid
flowchart TD
    A[Upload Document] --> B[Store in MinIO/S3]
    B --> C{Verification}
    C -->|Pending| D[Alert Agent]
    C -->|Verified| E[Mark Verified]
    E --> F[Retention Period]
    F -->|Expires| G[Archive/Delete]
```

The workflow ensures documents are stored privately and move through a manual or automated verification process before reaching a retention-governed end-state.
Sources: [tests/nurivoyage/smoke.py:100-110](tests/nurivoyage/smoke.py#L100-L110), [CHANGELOG.md:131-133](CHANGELOG.md#L131-L133), [CHANGELOG.md:154-159](CHANGELOG.md#L154-L159)

## Security and Storage

Identity data is protected by strict Access Control Lists (ACLs) and physical storage isolation.

1.  **Storage Isolation:** Files are moved by a daemon job from local staging to a private object store. Direct public access to these objects is denied (returning HTTP 403).
2.  **Role Access:** While Managers and Finance roles have broad access, Sales Agents are restricted to viewing documents relevant to their own bookings.
3.  **Auditability:** Every access to identity documents is recorded in the `NvSecurityAudit` logs, including the user, IP address, and timestamp.

Sources: [README.md:91-95](README.md#L91-L95), [tests/nurivoyage/smoke.py:102-110](tests/nurivoyage/smoke.py#L102-L110), [scripts/nurivoyage/bootstrap.php:115-120](scripts/nurivoyage/bootstrap.php#L115-L120)

### Document Retrieval Sequence

```mermaid
sequenceDiagram
    participant User
    participant API as Espo REST API
    participant Storage as MinIO/S3
    User->>API: GET /Attachment/file/{id}
    API->>API: Validate Session & ACL
    alt Authorized
        API->>Storage: Fetch Object
        Storage-->>API: Binary Data
        API-->>User: HTTP 200 (File Stream)
    else Unauthorized
        API-->>User: HTTP 403 (Forbidden)
    end
```

Authorized roles can retrieve documents through the API, but the underlying storage remains inaccessible to unauthorized or anonymous requests.
Sources: [tests/nurivoyage/smoke.py:100-112](tests/nurivoyage/smoke.py#L100-L112)

## Summary

The Travellers and Travel Documents system provides a robust framework for managing group passenger manifests and their sensitive identity credentials. By separating billing accounts from physical travellers and implementing tiered role-based access to private object storage, the platform ensures operational efficiency without compromising passenger privacy or data governance standards.
