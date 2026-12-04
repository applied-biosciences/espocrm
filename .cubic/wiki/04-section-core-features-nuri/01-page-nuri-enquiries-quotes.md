---
title: "Enquiries and Quotes"
wiki_page_id: "page-nuri-enquiries-quotes"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
- [scripts/nurivoyage/bootstrap.php](scripts/nurivoyage/bootstrap.php)
- [branding/pdf/quotation.html](branding/pdf/quotation.html)
- [scripts/nurivoyage/branding-email/quotation.html](scripts/nurivoyage/branding-email/quotation.html)
- [tests/nurivoyage/stage3.py](tests/nurivoyage/stage3.py)
</details>

# Enquiries and Quotes

Enquiries and Quotes represent the initial stages of the sales pipeline in the NuriVoyage platform. The system manages the lifecycle of a travel request from the initial customer interest (Enquiry) through to a formal pricing offer (Quote). These modules link to Customers, Bookings, and Packages to maintain data integrity across the travel management workflow.

Sources: [README.md:143-154](README.md#L143-L154), [CHANGELOG.md:126-133](CHANGELOG.md#L126-L133), [scripts/nurivoyage/bootstrap.php:178-185](scripts/nurivoyage/bootstrap.php#L178-L185)

## System Architecture

The Enquiry and Quote modules are custom entities within the EspoCRM framework, categorized under the Sales navigation group. They utilize the standard EspoCRM REST API backend and a single-page application (SPA) frontend.

### Entity Relationships

Enquiries act as the entry point for customer requests. Once qualified, an Enquiry leads to the creation of a Booking and a corresponding Quote. The Quote contains specific financial options and terms sent to the customer for acceptance.

```mermaid
erDiagram
    ACCOUNT ||--o{ NV_ENQUIRY : "makes"
    NV_ENQUIRY ||--o| NV_BOOKING : "converts to"
    NV_ENQUIRY ||--o{ NV_QUOTE : "references"
    NV_BOOKING ||--o{ NV_QUOTE : "has"
    NV_BOOKING ||--o{ NV_TRAVELLER : "includes"
    PACKAGE ||--o{ NV_BOOKING : "defines"
```

The diagram shows the relationship between core sales entities. A Customer (Account) initiates an Enquiry, which then associates with Bookings and Quotes during the sales process.
Sources: [README.md:162-171](README.md#L162-L171), [scripts/nurivoyage/bootstrap.php:178-190](scripts/nurivoyage/bootstrap.php#L178-L190)

## Enquiry Management (Stage 4)

Enquiries capture operational details required to qualify a lead. This includes the source of the lead, preferred destinations, services required, and budget constraints.

### Key Data Fields

| Field | Description |
| :--- | :--- |
| Source | The origin of the lead (e.g., referral, website). |
| Destination | The intended travel location. |
| Service | The type of travel service requested (e.g., Umrah, Holiday). |
| Budget | The customer's financial constraint. |
| Follow-up | Date for the next scheduled agent action. |
| Lost Reason | The reason an enquiry failed to convert. |

Sources: [README.md:143-147](README.md#L143-L147), [CHANGELOG.md:143-146](CHANGELOG.md#L143-L146)

## Quote Management (Stage 6)

Quotes provide formal pricing and options to the customer. The system tracks the lifecycle of a quote from creation to either acceptance or loss.

### Lifecycle and Tracking

The Quote entity includes specific timestamps to track the sales pipeline efficiency. The system records when a quote is sent to the customer and when it is accepted. If a quote is rejected, a "Lost Reason" is required for reporting.

```mermaid
flowchart TD
    New[New Quote] --> Sent[Sent to Customer]
    Sent --> Accepted[Accepted]
    Sent --> Lost[Lost]
    Accepted --> Booking[Booking Confirmed]
```

This flow represents the Quote lifecycle. A quote transitions from a new state to "Sent," where it can be finalized as "Accepted" or marked as "Lost."
Sources: [README.md:152-154](README.md#L152-L154), [CHANGELOG.md:126-131](CHANGELOG.md#L126-L131)

## Branding and Output

The platform provides branded templates for communicating quotes to customers via email and PDF.

### Email Templates
Branded email templates for quotes include placeholders for dynamic data such as customer name, document number, currency, and total amount. These templates utilize the NuriVoyage color palette:
*  **Canvas:** #C2F9FF (Cyan)
*  **Headers:** #123B7A (Royal Blue)
*  **Accents:** #C9A227 (Gold)

Sources: [scripts/nurivoyage/branding-email/quotation.html:4-6](scripts/nurivoyage/branding-email/quotation.html#L4-L6), [tests/nurivoyage/stage3.py:84-90](tests/nurivoyage/stage3.py#L84-L90)

### PDF Generation
PDF templates for quotes are used for formal printing and downloads. These templates are configured with the following structure:
1.  **Header:** Displays the NuriVoyage logo and "Quotation" title.
2.  **Metadata:** Quote number, date, and current status.
3.  **Parties:** Customer name and consultant contact details.
4.  **Financials:** Item descriptions, quantities, unit prices, and totals.

Sources: [branding/pdf/quotation.html:14-25](branding/pdf/quotation.html#L14-L25), [scripts/nurivoyage/bootstrap.php:218-223](scripts/nurivoyage/bootstrap.php#L218-L223)

## Integration and Automation

The system uses a bootstrap process to seed synthetic data for testing the Enquiry and Quote lifecycle. This ensures that roles like "Sales Agent" have the necessary permissions to create and manage these records.

```mermaid
sequenceDiagram
    participant Agent as Sales Agent
    participant System as NuriVoyage System
    participant Mail as Mailpit (Local Email)
    
    Agent->>System: Create NvEnquiry
    System-->>Agent: Enquiry Saved
    Agent->>System: Qualify Enquiry & Create NvQuote
    System->>System: Link Quote to Customer & Booking
    Agent->>System: Trigger "Print PDF" or Email
    System->>Mail: Send Branded Quotation Email
```

The sequence shows the interaction between a Sales Agent and the system during the enquiry-to-quote conversion and the resulting automated output.
Sources: [scripts/nurivoyage/bootstrap.php:143-155](scripts/nurivoyage/bootstrap.php#L143-L155), [tests/nurivoyage/stage3.py:90-105](tests/nurivoyage/stage3.py#L90-L105)

## Conclusion

The Enquiries and Quotes modules facilitate a structured sales process within NuriVoyage. By integrating detailed lead capture in Enquiries with formal tracking and branded output in Quotes, the platform enables sales agents to manage the customer journey from initial contact to confirmed booking effectively.

Sources: [README.md:152-154](README.md#L152-L154), [CHANGELOG.md:126-133](CHANGELOG.md#L126-L133)
