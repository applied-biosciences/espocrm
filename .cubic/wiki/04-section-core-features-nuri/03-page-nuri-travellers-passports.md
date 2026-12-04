---
title: "Travellers and Passports"
wiki_page_id: "page-nuri-travellers-passports"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](v10.0.11.00/README.md)
- [CHANGELOG.md](v10.0.11.00/CHANGELOG.md)
- [scripts/nurivoyage/bootstrap.php](v10.0.11.00/scripts/nurivoyage/bootstrap.php)
- [tests/nurivoyage/stage7.py](v10.0.11.00/tests/nurivoyage/stage7.py)
- [tests/nurivoyage/smoke.py](v10.0.11.00/tests/nurivoyage/smoke.py)
- [tests/nurivoyage/stage3.py](v10.0.11.00/tests/nurivoyage/stage3.py)
</details>

# Travellers and Passports

The Travellers and Passports system manages individual passenger identities, their associated travel documentation, and private verification metadata within the NuriVoyage platform. It provides a structured way to link people to billing Customers and specific Bookings while maintaining strict privacy for sensitive identity documents like passport photos.

This module ensures that each person in a group booking is recorded as a unique `NvTraveller` entity. These entities store identity fields and link to `NvTravelDocument` records, which utilize private storage to protect sensitive information.

Sources: [README.md:120-128](README.md#L120-L128), [CHANGELOG.md:100-110](CHANGELOG.md#L100-L110)

## Entity Architecture and Relationships

The system centers on the `NvTraveller` entity, which serves as the passenger manifest for a `NvBooking`. Each traveller is linked to a billing `Account` (Customer) and can be designated as a "Lead Traveller" for a specific booking.

### Data Relationships
- **Customer to Traveller:** A Customer (Account) can have multiple linked travellers in a "Group Travellers" relationship.
- **Booking to Traveller:** A Booking contains a passenger manifest of one or more travellers.
- **Traveller to Documents:** A traveller record links to multiple travel documents (e.g., Visas, Passports).

```mermaid
erDiagram
    ACCOUNT ||--o{ NV_TRAVELLER : "Group Travellers"
    NV_BOOKING ||--|{ NV_TRAVELLER : "Passenger Manifest"
    NV_TRAVELLER ||--o{ NV_TRAVEL_DOCUMENT : "Identity Documents"
    NV_TRAVELLER ||--o| ATTACHMENT : "Passport Photo"
    NV_BOOKING }|--|| ACCOUNT : "Billing"
```

Sources: [README.md:118-128](README.md#L118-L128), [CHANGELOG.md:120-125](CHANGELOG.md#L120-L125), [tests/nurivoyage/stage7.py:64-75](tests/nurivoyage/stage7.py#L64-L75)

## Traveller Management

Travellers are created either independently or directly from a Customer or Booking record. The system assigns a unique `travellerNumber` to each record via an autoincrement field to facilitate searching and linking.

### Key Fields for NvTraveller
| Field | Type | Description |
| :--- | :--- | :--- |
| `name` | Person Name | The full name of the traveller. |
| `travellerNumber` | Autoincrement | Unique ID used for searching and linking. |
| `isLeadTraveller` | Boolean | Designates the primary contact for a booking. |
| `passportPhoto` | Image/Attachment | Private attachment for identity verification. |
| `customerId` | Link | Reference to the billing Customer (Account). |
| `bookingId` | Link | Reference to the associated itinerary/booking. |

Sources: [tests/nurivoyage/stage7.py:8-10](tests/nurivoyage/stage7.py#L8-L10), [CHANGELOG.md:114-118](CHANGELOG.md#L114-L118), [scripts/nurivoyage/bootstrap.php:190-195](scripts/nurivoyage/bootstrap.php#L190-L195)

## Travel Documents and Passport Photos

The system handles sensitive identity files using the `NvTravelDocument` entity and the `passportPhoto` field on the traveller record. These files are stored in a private MinIO bucket (S3-compatible) to prevent unauthorized access.

### Document Verification Workflow
Documents undergo a verification process where metadata tracks the issuer, expiry date, and verification status.

```mermaid
flowchart TD
    A[Upload Document/Photo] --> B[Private MinIO Storage]
    B --> C{Role Check}
    C -->|Operations/Admin| D[Full Access & Verification]
    C -->|Sales| E[Read-only Access]
    C -->|Anonymous| F[Access Denied]
    D --> G[Set Verification Status]
    G --> H[Monitor Expiry]
```

### Storage and Access Control
- **Private Storage:** Files are stored in MinIO. Public access is strictly denied (HTTP 403).
- **Role Boundaries:** Operations and Admin roles can upload and verify documents. Sales agents have read access to view passport photos and documents linked to their customers, but cannot edit sensitive fields.
- **Cleanup:** When a traveller or document record is deleted, the system removes the corresponding object from the MinIO storage.

Sources: [tests/nurivoyage/smoke.py:86-105](tests/nurivoyage/smoke.py#L86-L105), [CHANGELOG.md:144-150](CHANGELOG.md#L144-L150), [scripts/nurivoyage/bootstrap.php:120-135](scripts/nurivoyage/bootstrap.php#L120-L135)

## Procedures for Linking Travellers

You can manage group members and their documentation through several entry points in the UI:

1. **From a Customer record:**
  - Open a Customer (Account).
  - Use the **Group Travellers** panel to create a new traveller (Customer Number is prefilled).
  - Alternatively, use **Select** to search for an existing traveller by Traveller Number.

2. **From a Booking record:**
  - Use the **Travellers** panel to create a member for the manifest.
  - Designate one member as the **Lead Traveller**.

3. **Managing Documents:**
  - Open a Traveller record.
  - Upload a head-and-shoulders image to the **Passport Photo** field.
  - Add entries to the **Travel Documents** relationship panel for visas or passports.

Sources: [README.md:118-128](README.md#L118-L128), [CHANGELOG.md:130-136](CHANGELOG.md#L130-L136)

## Technical Implementation Details

The system uses `autoincrement` types for identification and `image` types for photos. The bootstrap process configures these entities and sets up default ACLs for the seven primary roles.

```php
// Example of traveller-related ACL configuration in bootstrap.php
$data['NvTraveller'] = ['create' => 'yes', 'read' => 'all', 'edit' => 'all', 'delete' => 'no', 'stream' => 'no'];
$data['NvTravelDocument'] = ['create' => 'yes', 'read' => 'all', 'edit' => 'all', 'delete' => 'no', 'stream' => 'no'];
```

Sources: [scripts/nurivoyage/bootstrap.php:97-105](scripts/nurivoyage/bootstrap.php#L97-L105), [tests/nurivoyage/stage7.py:8-12](tests/nurivoyage/stage7.py#L8-L12)

The Travellers and Passports module provides a secure foundation for identity management in NuriVoyage. By separating billing (Customers) from identity (Travellers) and securing files in private storage, the system facilitates complex group itineraries while maintaining data governance.
