---
title: "Accounts, Contacts, and Leads"
wiki_page_id: "page-core-crm-leads"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Modules/Crm/Entities/Account.php](application/Espo/Modules/Crm/Entities/Account.php)
- [application/Espo/Modules/Crm/Entities/Contact.php](application/Espo/Modules/Crm/Entities/Contact.php)
- [application/Espo/Modules/Crm/Entities/Lead.php](application/Espo/Modules/Crm/Entities/Lead.php)
- [tests/unit/testData/Utils/Metadata/objMetadata.php](tests/unit/testData/Utils/Metadata/objMetadata.php)
- [CHANGELOG.md](CHANGELOG.md)
- [README.md](README.md)
</details>

# Accounts, Contacts, and Leads

Accounts, Contacts, and Leads represent the core CRM entities within the NuriVoyage platform. These modules manage organizational data, individual person records, and potential business opportunities through a structured lifecycle that facilitates the conversion of prospective interests into long-term customer relationships.

Sources: [README.md:144-147](README.md#L144-L147), [CHANGELOG.md:87-90](CHANGELOG.md#L87-L90)

## Entity Relationships and Data Flow

The CRM system utilizes a conversion workflow where a **Lead** serves as the initial entry point. Upon successful qualification, a Lead converts into an **Account** (the organizational or billing entity) and a **Contact** (the specific individual). In the NuriVoyage implementation, the Account specifically acts as the billing account for family or group bookings.

Sources: [CHANGELOG.md:107-112](CHANGELOG.md#L107-L112), [tests/unit/testData/Utils/Metadata/objMetadata.php:2184-2188](tests/unit/testData/Utils/Metadata/objMetadata.php#L2184-L2188)

### Conversion Architecture
The system defines explicit field mapping for the conversion process. When you convert a Lead, data migrates to the new entities according to a predefined `convertFields` map.

```mermaid
erDiagram
    Lead ||--o| Account : "converts to"
    Lead ||--o| Contact : "converts to"
    Account ||--o{ Contact : "has many"
    Account ||--o{ Opportunity : "has many"
    Contact ||--o{ Opportunity : "has many"
    Account ||--o{ Case : "has many"
```

*The diagram shows the lifecycle transition from a Lead to established Account/Contact relationships.*

Sources: [tests/unit/testData/Utils/Metadata/objMetadata.php:2202-2213](tests/unit/testData/Utils/Metadata/objMetadata.php#L2202-L2213), [application/Espo/Modules/Crm/Entities/Account.php](application/Espo/Modules/Crm/Entities/Account.php)

## Lead Management

A Lead represents a prospect or an enquiry. It tracks the source of the interest, current status, and potential opportunity value.

### Key Fields and Attributes
| Field | Type | Description |
| :--- | :--- | :--- |
| `status` | Enum | Tracks progress (New, Assigned, In Process, Converted, Recycled, Dead). |
| `source` | Enum | Origin of the lead (Call, Email, Web Site, Campaign, etc.). |
| `opportunityAmount` | Currency | Potential value associated with the prospect. |
| `accountName` | Varchar | Name of the organization the lead belongs to before conversion. |

Sources: [tests/unit/testData/Utils/Metadata/objMetadata.php:2088-2139](tests/unit/testData/Utils/Metadata/objMetadata.php#L2088-L2139)

### Status Lifecycle
The `status` field is audited to maintain a history of the Lead's progress. Certain statuses like "Converted" indicate successful completion, while "Dead" or "Recycled" indicate lost opportunities.

Sources: [tests/unit/testData/Utils/Metadata/objMetadata.php:2098-2114](tests/unit/testData/Utils/Metadata/objMetadata.php#L2098-L2114)

## Account Management

Accounts are organizational entities that serve as the primary billing accounts for bookings. They maintain links to contacts, documents, and financial records.

### Organizational Data
Accounts store industry classification, website details, and SIC codes. They maintain separate address structures for billing and shipping.

Sources: [application/Espo/Modules/Crm/Entities/Account.php](application/Espo/Modules/Crm/Entities/Account.php), [tests/unit/testData/Utils/Metadata/objMetadata.php:1438-1490](tests/unit/testData/Utils/Metadata/objMetadata.php#L1438-L1490)

### Relationship Management
Accounts act as a hub for multiple related entities:
- **Contacts**: Linked via a many-to-many relationship with role-specific metadata (e.g., "Decision Maker").
- **Cases**: Support tickets or issues linked to the organization.
- **Documents**: Audited links to contracts and NDAs.

Sources: [tests/unit/testData/Utils/Metadata/objMetadata.php:1546-1570](tests/unit/testData/Utils/Metadata/objMetadata.php#L1546-L1570), [application/Espo/Modules/Crm/Entities/Account.php](application/Espo/Modules/Crm/Entities/Account.php)

## Contact Management

Contacts represent individuals. They can be linked to multiple Accounts, allowing for complex organizational structures where one person plays different roles across different companies.

### Personal Identity Fields
Contacts utilize the `personName` type, which combines salutation, first name, and last name into a unified interface.

Sources: [application/Espo/Modules/Crm/Entities/Contact.php](application/Espo/Modules/Crm/Entities/Contact.php), [tests/unit/testData/Utils/Metadata/objMetadata.php:1757-1785](tests/unit/testData/Utils/Metadata/objMetadata.php#L1757-L1785)

### Account-Contact Link Metadata
The link between a Contact and an Account contains additional columns to define the relationship context:
- `role`: The specific title or function of the contact within that account.
- `isInactive`: A boolean flag to indicate if the contact no longer represents that specific account.

Sources: [tests/unit/testData/Utils/Metadata/objMetadata.php:1817-1830](tests/unit/testData/Utils/Metadata/objMetadata.php#L1817-L1830), [application/Espo/Modules/Crm/Entities/Contact.php](application/Espo/Modules/Crm/Entities/Contact.php)

## NuriVoyage Customizations (Stage 4 & 7)

In the NuriVoyage fork, these entities are extended to support travel management.
- **Enquiries**: Stage 4 extended the Lead foundation (`NvEnquiry`) with budget, destination, and service fields.
- **Travellers**: Stage 7 linked travellers to Customers (Accounts). A traveller can be linked from a Customer's "Group Travellers" panel.
- **Billing**: The Account record functions as the central billing entity for family or group bookings.

Sources: [CHANGELOG.md:73-86](CHANGELOG.md#L73-L86), [CHANGELOG.md:129-132](CHANGELOG.md#L129-L132), [README.md:87-95](README.md#L87-L95)

### Traveller and Customer Integration

```mermaid
flowchart TD
    A[Customer / Account] -->|Group Travellers| B[Traveller Record]
    B -->|Prefills| C[Booking]
    C -->|References| A
    B -.->|Passport Photo| D[Private Attachment]
```

*The diagram represents the relationship between billing Accounts and individual Travellers in the NuriVoyage travel model.*

Sources: [CHANGELOG.md:91-100](CHANGELOG.md#L91-L100), [README.md:92-95](README.md#L92-L95)

## Technical Implementation Details

### Entity Definitions
Entities are defined in PHP classes extending `Espo\Core\ORM\Entity`. They utilize metadata objects to define field types and relationship logic.

```php
// Example structure from Lead.php
namespace Espo\Modules\Crm\Entities;
use Espo\Core\ORM\Entity;

class Lead extends Entity
{
    public const ENTITY_TYPE = 'Lead';
}
```

Sources: [application/Espo/Modules/Crm/Entities/Lead.php:32-37](application/Espo/Modules/Crm/Entities/Lead.php#L32-L37)

### Metadata Configuration
The system behavior is controlled by JSON-based metadata which specifies `textFilterFields`, `sortBy` preferences, and `indexes` for database optimization.

Sources: [tests/unit/testData/Utils/Metadata/objMetadata.php:2189-2228](tests/unit/testData/Utils/Metadata/objMetadata.php#L2189-L2228)
