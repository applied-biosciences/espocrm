---
title: "Finance and Procurement"
wiki_page_id: "nuri-procurement-finance"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [custom/Espo/Custom/Controllers/NvPurchaseOrder.php](custom/Espo/Custom/Controllers/NvPurchaseOrder.php)
- [custom/Espo/Custom/Controllers/NvCustomerInvoice.php](custom/Espo/Custom/Controllers/NvCustomerInvoice.php)
- [custom/Espo/Custom/Controllers/NvCommission.php](custom/Espo/Custom/Controllers/NvCommission.php)
- [custom/Espo/Custom/Controllers/NvFxRate.php](custom/Espo/Custom/Controllers/NvFxRate.php)
- [scripts/nurivoyage/bootstrap.php](scripts/nurivoyage/bootstrap.php)
- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
</details>

# Finance and Procurement

The Finance and Procurement module manages the financial lifecycle of travel bookings, including supplier purchasing, customer invoicing, currency management, and agent commissions. This system provides an auditable trail for transactions, ensuring that internal costs remain separate from customer-facing documents while maintaining accurate balances for both debtors and creditors.

This module integrates with the broader NuriVoyage platform to link financial records directly to bookings, enquiries, and individual travel segments. It handles multi-currency transactions and provides specific authorization boundaries for roles such as Finance, Management, and Sales Agents.

## Financial Entity Model

The system utilizes several custom entities to track different stages of the financial and procurement workflow. These entities are implemented as extensions of the EspoCRM framework.

### Entity Relationships

The following diagram illustrates how financial entities relate to the core booking and party records.

```mermaid
erDiagram
    NvBooking ||--o{ NvCustomerInvoice : "generates"
    NvBooking ||--o{ NvPurchaseOrder : "triggers"
    NvBooking ||--o{ NvCommission : "calculates"
    NvBooking ||--o{ NvBookingItem : "contains"
    NvCustomerInvoice }|--|| Account : "belongs to Customer"
    NvPurchaseOrder }|--|| NvSupplier : "issued to"
    NvCommission }|--|| NvAgent : "allocated to"
    NvCommission }|--|| User : "assigned to"
    NvBookingItem }|--|| NvSupplier : "sources from"
```

The diagram shows the central role of `NvBooking` in linking customer revenue (`NvCustomerInvoice`), supplier costs (`NvPurchaseOrder`), and internal liabilities (`NvCommission`).
Sources: [scripts/nurivoyage/bootstrap.php:171-182](scripts/nurivoyage/bootstrap.php#L171-L182), [README.md:162-177](README.md#L162-L177)

### Core Financial Entities

| Entity | Description | Key Fields |
| :--- | :--- | :--- |
| **NvCustomerInvoice** | Records revenue from customers for bookings. | Invoice Number, Status, Amount, Paid Amount, Balance. |
| **NvPurchaseOrder** | Records procurement requests sent to suppliers. | PO Number, Supplier Reference, Request/Confirmation Timestamps, Due Date. |
| **NvCommission** | Tracks agent earnings and settlements. | Commission Number, Basis Amount, Rule Snapshot, Approval/Paid Timestamps. |
| **NvFxRate** | Stores currency exchange rates. | From Currency, To Currency, Rate, Rate Date. |

Sources: [README.md:172-182](README.md#L172-L182), [CHANGELOG.md:46-55](CHANGELOG.md#L46-L55), [scripts/nurivoyage/bootstrap.php:218-228](scripts/nurivoyage/bootstrap.php#L218-L228)

## Procurement Lifecycle

Procurement centers on the `NvPurchaseOrder` entity, which manages the lifecycle of supplier interactions from request to confirmation and payment.

### Purchase Order Workflow

1.  **Creation:** A Purchase Order (PO) is generated and linked to an `NvBooking` and a specific `NvSupplier`.
2.  **Request:** Timestamps track when the request was sent to the supplier.
3.  **Confirmation:** The supplier provides a reference and confirms the booking, which is recorded in the system.
4.  **Due Date:** Financial obligations are tracked against the due date to manage creditor aging.

Sources: [README.md:168-171](README.md#L168-L171), [CHANGELOG.md:46-49](CHANGELOG.md#L46-L49), [scripts/nurivoyage/bootstrap.php:228-229](scripts/nurivoyage/bootstrap.php#L228-L229)

### Supplier Data Management
Suppliers are stored as `NvSupplier` records. Procurement data includes supplier contacts, unique supplier codes, and product-specific supplier rates.
Sources: [CHANGELOG.md:42-45](CHANGELOG.md#L42-L45), [scripts/nurivoyage/bootstrap.php:211-213](scripts/nurivoyage/bootstrap.php#L211-L213)

## Invoicing and Payments

Customer financial interactions are managed through `NvCustomerInvoice` and related payment records. The system tracks the "Paid" vs "Balance" state to provide real-time debtor reporting.

### Billing Data Flow

```mermaid
flowchart TD
    A[Booking Confirmed] --> B[Generate NvCustomerInvoice]
    B --> C{Payment Received?}
    C -- Yes --> D[Create NvCustomerPayment]
    D --> E[Update Invoice Balance]
    E --> F[Update Performance Report]
```

This flow illustrates how payments are allocated to invoices to reduce outstanding balances and update reporting metrics.
Sources: [README.md:172-176](README.md#L172-L176), [CHANGELOG.md:50-53](CHANGELOG.md#L50-L53), [scripts/nurivoyage/bootstrap.php:226-227](scripts/nurivoyage/bootstrap.php#L226-L227)

## Multi-Currency and Exchange Rates

The platform supports a base currency (defaulting to ZAR) and a list of allowed transaction currencies including USD, GBP, EUR, SAR, and AED.

### Exchange Rate Management
*  **Frankfurter Integration:** The system supports the Frankfurter provider for fetching daily reference rates.
*  **Conversion Snapshots:** Auditable snapshots preserve the specific rate, tax rules, and calculation context used for a specific transaction at a point in time.
*  **Currency Converter:** A live converter tool allows Finance users to preview rates without overwriting saved transaction data.

Sources: [README.md:195-202](README.md#L195-L202), [CHANGELOG.md:117-124](CHANGELOG.md#L117-L124), [scripts/nurivoyage/bootstrap.php:48-52](scripts/nurivoyage/bootstrap.php#L48-L52)

## Agent Commissions

Commissions are tracked via the `NvCommission` entity. The system implements strict ACLs where agents can only view their own commissions, while Finance and Management can approve and settle them.

### Commission Calculation and Settlement
*  **Basis Amount:** The calculation is derived from the booking's selling price or profit margin.
*  **Rule Snapshots:** To ensure auditability, the system takes a snapshot of the commission rule at the time of calculation, protecting it from future rule changes.
*  **Settlement:** Timestamps track when commissions are approved and when they are finally paid to the agent.

Sources: [README.md:177-180](README.md#L177-L180), [CHANGELOG.md:37-41](CHANGELOG.md#L37-L41), [scripts/nurivoyage/bootstrap.php:143-155](scripts/nurivoyage/bootstrap.php#L143-L155)

## Role-Based Access Control (ACL)

Financial data is strictly partitioned based on user roles to ensure security and privacy of sensitive cost data.

| Role | Access Level |
| :--- | :--- |
| **Finance** | Full access to invoices, payments, POs, and commissions. Can approve/settle commissions. |
| **Management** | Full visibility across all financial reports and transaction entities. |
| **Sales Agent** | Can view own commissions; cannot view supplier purchase costs (`purchaseCost` fields) or POs. |
| **Operations** | Access to traveller documents and itineraries; restricted from viewing financial purchase costs. |

Sources: [scripts/nurivoyage/bootstrap.php:110-155](scripts/nurivoyage/bootstrap.php#L110-L155), [CHANGELOG.md:80-84](CHANGELOG.md#L80-L84)

## PDF Document Generation

The system uses specific HTML templates for generating financial documents. These templates contain placeholders that are replaced with record data during the PDF generation process.

### Template Components
Each document (Quotation, Invoice, Purchase Order) includes:
*  Document number and date.
*  Party details (Customer or Supplier name).
*  Line items (Description, Quantity, Unit Price, Total).
*  Terms, payment instructions, and company branding.

Sources: [client/custom/branding/pdf/invoice.html](client/custom/branding/pdf/invoice.html), [client/custom/branding/pdf/purchase-order.html](client/custom/branding/pdf/purchase-order.html), [branding/pdf/README.md](branding/pdf/README.md)

## Summary

Finance and Procurement in NuriVoyage provide a robust framework for managing the travel agency's value chain. By linking procurement costs directly to customer invoices and agent commissions within the `NvBooking` context, the system ensures margin visibility while enforcing strict data silos between operational and financial users.
