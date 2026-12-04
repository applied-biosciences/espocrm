---
title: "Enquiries and Quotes"
wiki_page_id: "nuri-enquiries-quotes"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](v10.0.11.00/README.md)
- [CHANGELOG.md](v10.0.11.00/CHANGELOG.md)
- [client/custom/branding/pdf/quotation.html](v10.0.11.00/client/custom/branding/pdf/quotation.html)
- [scripts/nurivoyage/branding-email/quotation.html](v10.0.11.00/scripts/nurivoyage/branding-email/quotation.html)
- [tests/nurivoyage/stage3.py](v10.0.11.00/tests/nurivoyage/stage3.py)
- [application/Espo/Resources/i18n/en_US/Admin.json](v10.0.11.00/application/Espo/Resources/i18n/en_US/Admin.json)

</details>

# Enquiries and Quotes

The Enquiries and Quotes system forms the core of the NuriVoyage sales pipeline within the EspoCRM platform. This module manages the initial customer interest phase via the `NvEnquiry` entity and transitions into formal pricing and travel options through the `NvQuote` entity.

This system tracks operational sources, customer requirements, budgets, and follow-up actions while providing branded communication channels for both email and PDF document generation. It serves as the primary interface for Sales Agents to manage the lead-to-sale journey.

Sources: [README.md:104-122](README.md#L104-L122), [CHANGELOG.md:129-140](CHANGELOG.md#L129-L140)

## Enquiry Management

Enquiries are handled by the `NvEnquiry` foundation. This entity captures operational metadata necessary to qualify a potential booking. Key data points include the enquiry source, destination preferences, service types requested, and the customer's budget.

### Enquiry Lifecycle and Fields
The system monitors the enquiry from initial contact through to resolution. If an enquiry does not proceed to a quote, the system records a "lost reason" for analytical purposes.

| Field Category | Key Fields | Description |
| :--- | :--- | :--- |
| **Origin** | `source` | Identifies where the lead originated. |
| **Contact** | `contact` | Links the enquiry to a specific person. |
| **Requirements** | `destination`, `service` | Specifies travel intent and requested services. |
| **Financial** | `budget` | Captures the customer's price range. |
| **Operational** | `followUp`, `lostReason` | Tracks next steps or reasons for abandonment. |

Sources: [README.md:104-107](README.md#L104-L107), [CHANGELOG.md:137-140](CHANGELOG.md#L137-L140)

## Quotation System

The Quotation system (Stage 6) extends the sales pipeline by allowing agents to present formal travel options to customers. Quotes are linked to specific Customers and Bookings, providing a passenger manifest and detailed pricing.

### Quote Attributes
The `NvQuote` entity includes specific markers for the sales process:
*  **Quote Identification**: Unique quote numbers and option names for versioning.
*  **Timeline Tracking**: Timestamps for when a quote was `sentAt` and `acceptedAt`.
*  **Pipeline Status**: Field for `lostReason` if a quote is rejected.

Sources: [README.md:112-114](README.md#L112-L114), [README.md:125-128](README.md#L125-L128), [CHANGELOG.md:129-132](CHANGELOG.md#L129-L132)

### Sales Pipeline Flow
The following diagram illustrates the transition from an initial enquiry to a finalized quote within the NuriVoyage framework.

```mermaid
flowchart TD
    A[New Enquiry] --> B{Qualification}
    B -->|Qualified| C[Create Quote]
    B -->|Unqualified| D[Lost Enquiry]
    C --> E[Send Quote to Customer]
    E --> F{Customer Decision}
    F -->|Accepted| G[Confirm Booking]
    F -->|Rejected| H[Lost Quote]
    D -.-> I[Record Lost Reason]
    H -.-> I
```

The diagram represents the logical flow from `NvEnquiry` to `NvQuote` as defined in the Stage 4 and Stage 6 development cycles.
Sources: [README.md:104-114](README.md#L104-L114), [CHANGELOG.md:129-140](CHANGELOG.md#L129-L140)

## Branded Communications

The system generates branded output for quotes using specific HTML templates for both emails and PDF documents.

### Email Templates
Branded email templates are stored under `Email Templates` and utilize placeholders for dynamic data injection. These templates use the NuriVoyage color palette:
*  **Canvas**: `#C2F9FF` (Cyan)
*  **Headings**: `#123B7A` (Royal Blue)
*  **Accents**: `#C9A227` (Gold)

Sources: [tests/nurivoyage/stage3.py:84-86](tests/nurivoyage/stage3.py#L84-L86), [scripts/nurivoyage/branding-email/quotation.html:4-6](scripts/nurivoyage/branding-email/quotation.html#L4-L6)

### PDF Document Generation
The system utilizes native EspoCRM PDF templates to generate printable quotations. These templates include document numbers, itinerary details, and total amounts.

| Placeholder | Description |
| :--- | :--- |
| `[[DOCUMENT_NUMBER]]` | The unique identifier for the quote. |
| `[[CUSTOMER_NAME]]` | The name of the billing account. |
| `[[CURRENCY]]` | The currency code (e.g., ZAR, USD). |
| `[[TOTAL]]` | The final calculated amount. |

Sources: [client/custom/branding/pdf/quotation.html:12-20](client/custom/branding/pdf/quotation.html#L12-L20), [README.md:149-152](README.md#L149-L152)

## Technical Architecture

The module utilizes custom controllers and metadata definitions within the EspoCRM framework.

### Controller Logic
The backend logic is managed through custom PHP controllers that handle the specific lifecycle of travel enquiries and quotes.
*  `custom/Espo/Custom/Controllers/NvEnquiry.php`
*  `custom/Espo/Custom/Controllers/NvQuote.php`

### Metadata and UI
Entity definitions are stored in JSON format, defining fields and relationships. The UI uses a cyan page canvas (`#C2F9FF`) and royal-blue controls to distinguish the NuriVoyage branding from standard EspoCRM.

```mermaid
classDiagram
    class NvEnquiry {
        +String source
        +String destination
        +Currency budget
        +Date followUp
        +Enum lostReason
    }
    class NvQuote {
        +String quoteNumber
        +String optionName
        +DateTime sentAt
        +DateTime acceptedAt
        +Enum lostReason
    }
    NvEnquiry "1" --> "0..*" NvQuote : generates
    NvQuote "*" --> "1" Account : Customer
```

The class diagram shows the relationship between the enquiry and quote entities and their link to the main Customer account.
Sources: [README.md:104-114](README.md#L104-L114), [AGENTS.md:6-8](AGENTS.md#L6-L8), [CHANGELOG.md:129-140](CHANGELOG.md#L129-L140)

## Summary

The Enquiries and Quotes module provides a structured workflow for capturing travel leads and converting them into professional, branded quotations. By integrating custom fields for travel-specific requirements and leveraging branded PDF/Email templates, the system ensures a consistent sales experience while maintaining a clear audit trail of customer interactions and sales pipeline status.
