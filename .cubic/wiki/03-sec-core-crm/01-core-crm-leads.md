---
title: "Accounts, Contacts, and Leads"
wiki_page_id: "core-crm-leads"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
- [tests/unit/testData/Utils/Metadata/objMetadata.php](tests/unit/testData/Utils/Metadata/objMetadata.php)
- [application/Espo/Resources/i18n/en_US/Settings.json](application/Espo/Resources/i18n/en_US/Settings.json)
- [application/Espo/Resources/i18n/en_US/Admin.json](application/Espo/Resources/i18n/en_US/Admin.json)
</details>

# Accounts, Contacts, and Leads

Accounts, Contacts, and Leads constitute the core CRM entities within the NuriVoyage platform. These modules manage the lifecycle of customer data, from initial interest (Leads) to individual identity (Contacts) and billing or corporate entities (Accounts). In the NuriVoyage fork, these entities are specialized to support travel management workflows, including group booking references and traveler manifested data.

Sources: [README.md:126-130](README.md#L126-L130), [CHANGELOG.md:144-150](CHANGELOG.md#L144-L150)

## Entity Overview and Relationships

The system utilizes a relational model where Leads can be converted into Accounts and Contacts. Accounts represent the billing or organizational unit, while Contacts represent the specific individuals associated with those accounts.

### Data Relationship Diagram

The following Entity-Relationship diagram illustrates the primary connections between these core modules and the NuriVoyage booking extensions.

```mermaid
erDiagram
    ACCOUNT ||--o{ CONTACT : "has many"
    LEAD ||--o| ACCOUNT : "converts to"
    LEAD ||--o| CONTACT : "converts to"
    ACCOUNT ||--o{ OPPORTUNITY : "owns"
    CONTACT ||--o{ OPPORTUNITY : "involved in"
    LEAD ||--o{ CAMPAIGN : "sourced from"
```

Sources: [tests/unit/testData/Utils/Metadata/objMetadata.php:1274-1360](tests/unit/testData/Utils/Metadata/objMetadata.php#L1274-L1360), [tests/unit/testData/Utils/Metadata/objMetadata.php:1644-1660](tests/unit/testData/Utils/Metadata/objMetadata.php#L1644-L1660)

## Leads

Leads represent prospective customers. In NuriVoyage, Leads are extended into "Enquiries" to capture travel-specific intent such as destinations and budgets.

### Key Lead Attributes
Leads use several status-based and source-based fields to track prospective client maturity.

| Field | Type | Description |
| :--- | :--- | :--- |
| `status` | Enum | Stages: New, Assigned, In Process, Converted, Recycled, Dead. |
| `source` | Enum | Origins: Call, Email, Web Site, Campaign, Partner, etc. |
| `opportunityAmount` | Currency | Potential value associated with the prospect. |
| `accountName` | Varchar | The name of the organization the lead belongs to. |

Sources: [tests/unit/testData/Utils/Metadata/objMetadata.php:1678-1718](tests/unit/testData/Utils/Metadata/objMetadata.php#L1678-L1718), [CHANGELOG.md:141-143](CHANGELOG.md#L141-L143)

### Lead Conversion Logic
When a Lead reaches a "Converted" status, the system creates associated Account and Contact records. NuriVoyage specifically maps fields during this transition.

*  `Account`: Mapped from `accountName` and address fields.
*  `Contact`: Mapped from Lead person name and personal contact details.
*  `Opportunity`: Mapped from `opportunityAmount` and `source`.

Sources: [tests/unit/testData/Utils/Metadata/objMetadata.php:1807-1823](tests/unit/testData/Utils/Metadata/objMetadata.php#L1807-L1823)

## Accounts

Accounts are the central entities for billing and travel group management. In the NuriVoyage context, the Account functions as the billing account for family or group bookings.

### Attributes and Functionality
Accounts store corporate identity and address data, differentiated between billing and shipping locations.

| Field | Type | Description |
| :--- | :--- | :--- |
| `type` | Enum | Categorizes the account: Customer, Investor, Partner, Reseller. |
| `industry` | Enum | The business sector (e.g., Travel, Hospitality, Finance). |
| `billingAddress` | Address | Street, City, State, Country, and Postal Code for invoicing. |
| `shippingAddress` | Address | Physical delivery location for travel documents or goods. |

Sources: [tests/unit/testData/Utils/Metadata/objMetadata.php:1282-1325](tests/unit/testData/Utils/Metadata/objMetadata.php#L1282-L1325)

### Travel Group Management
NuriVoyage adds a `Group Travellers` relationship to Account records. This allows a single billing account to be linked to multiple travelers via a shared `Group Reference`.

Sources: [CHANGELOG.md:113-120](CHANGELOG.md#L113-L120)

## Contacts

Contacts represent individual people. Within NuriVoyage Stage 5 and 7 development, Contacts are often linked to `Traveller` records that contain passport identity and private photos.

### Contact Structure
Contacts maintain a polymorphic relationship with Accounts through the `accountContact` middle table, which allows defining specific roles for a person within an organization.

```mermaid
flowchart TD
    A[Contact Record] --> B{Account Link}
    B -->|Primary| C[Account ID Field]
    B -->|Secondary| D[Accounts Multiple Link]
    D --> E[Role: Decision Maker]
    D --> F[Role: Evaluator]
    D --> G[Is Inactive Status]
```

Sources: [tests/unit/testData/Utils/Metadata/objMetadata.php:1516-1550](tests/unit/testData/Utils/Metadata/objMetadata.php#L1516-L1550), [tests/unit/testData/Utils/Metadata/objMetadata.php:1640-1650](tests/unit/testData/Utils/Metadata/objMetadata.php#L1640-L1650)

## Configuration and Metadata

The behavior of these entities is governed by system-wide settings and administrative metadata.

### Global Settings
System Administrators configure how these entities appear and behave through the Settings module.

*  **B2C Mode:** Adjusts the CRM to focus on individual consumers rather than business entities.
*  **Address Format:** Configures the display order of street, city, and postal codes (Options 1-4).
*  **Global Search:** Defines which entity types (Lead, Account, Contact) are indexed for the top search bar.

Sources: [application/Espo/Resources/i18n/en_US/Settings.json:52-53](application/Espo/Resources/i18n/en_US/Settings.json#L52-L53), [application/Espo/Resources/i18n/en_US/Settings.json:82-84](application/Espo/Resources/i18n/en_US/Settings.json#L82-L84), [application/Espo/Resources/i18n/en_US/Settings.json:115-117](application/Espo/Resources/i18n/en_US/Settings.json#L115-L117)

### Layout Management
The `Layout Manager` allows administrators to customize how these entities appear in different views.

| Layout Type | Description |
| :--- | :--- |
| `list` | Defines columns in the main entity grid. |
| `detail` | Defines the arrangement of fields when viewing a single record. |
| `massUpdate` | Specifies which fields can be updated for multiple records at once. |
| `relationships` | Configures the sub-panels (e.g., Contacts appearing under an Account). |

Sources: [application/Espo/Resources/i18n/en_US/Admin.json:105-120](application/Espo/Resources/i18n/en_US/Admin.json#L105-L120)

## Summary

Accounts, Contacts, and Leads provide the fundamental framework for managing the customer journey within EspoCRM and NuriVoyage. Leads act as the entry point for travel enquiries, which then convert into formal Accounts (billing units) and Contacts (individual travelers). The NuriVoyage implementation specifically leverages these entities to build complex family and group booking manifests, linking financial responsibility at the Account level to individual identity at the Contact/Traveller level.
