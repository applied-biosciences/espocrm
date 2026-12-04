---
title: "Procurement, Invoices, and Payments"
wiki_page_id: "page-nuri-procurement-finance"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
- [scripts/nurivoyage/bootstrap.php](scripts/nurivoyage/bootstrap.php)
- [branding/pdf/purchase-order.html](branding/pdf/purchase-order.html)
- [branding/pdf/invoice.html](branding/pdf/invoice.html)
- [branding/pdf/README.md](branding/pdf/README.md)
- [tests/nurivoyage/smoke.py](tests/nurivoyage/smoke.py)
</details>

# Procurement, Invoices, and Payments

The Procurement, Invoices, and Payments system provides the financial and operational foundation for managing travel-related transactions in NuriVoyage. It handles the lifecycle of supplier purchase orders, customer billing through invoices, and the recording of payments, deposits, and refunds.

This module integrates with the broader sales pipeline to convert accepted quotes into active bookings, facilitating supplier confirmation and financial settlement. It ensures role-based access control where Finance and Management roles oversee global financial health, while Sales roles manage specific customer-facing transactions.
Sources: [README.md:121-127](README.md#L121-L127), [CHANGELOG.md:46-56](CHANGELOG.md#L46-L56)

## Procurement and Purchase Orders

The procurement system manages the outbound financial relationship with travel suppliers. The system utilizes Purchase Orders (POs) to track supplier references, request and confirmation timestamps, and amounts due to external vendors.

### Purchase Order Lifecycle
Purchase Orders track the supplier confirmation lifecycle. A PO transitions from a request phase to a confirmation state upon supplier approval of travel details and costs.
Sources: [README.md:121-123](README.md#L121-L123), [CHANGELOG.md:46-49](CHANGELOG.md#L46-L49)

### Purchase Order Data Model
The system defines specific fields for `NvPurchaseOrder` entities to maintain financial accuracy.

| Field Name | Type | Description |
| :--- | :--- | :--- |
| Purchase Order Number | String (Auto) | Unique identifier for the PO. |
| Supplier Reference | String | Reference code provided by the supplier. |
| Request Timestamp | Datetime | When the PO was sent to the supplier. |
| Confirmation Timestamp| Datetime | When the supplier confirmed the booking. |
| Due Date | Date | The deadline for payment to the supplier. |
| Amount | Currency | Total cost owed to the supplier. |
| Status | Enum | Lifecycle state (e.g., Requested, Confirmed). |
Sources: [README.md:121-123](README.md#L121-L123), [scripts/nurivoyage/bootstrap.php:204-206](scripts/nurivoyage/bootstrap.php#L204-L206)

The following flowchart represents the procurement flow from booking to supplier confirmation:

```mermaid
flowchart TD
    A[Booking Confirmed] --> B[Generate Purchase Order]
    B --> C[Send Request to Supplier]
    C --> D{Supplier Action}
    D -->|Confirmed| E[Update Confirmation Timestamp]
    D -->|Rejected| F[Mark PO as Cancelled/Exception]
    E --> G[Awaiting Payment/Settlement]
```

The diagram shows the transition of a Purchase Order from initial generation to supplier confirmation.
Sources: [README.md:121-123](README.md#L121-L123), [CHANGELOG.md:46-49](CHANGELOG.md#L46-L49)

## Customer Invoices and Payments

The invoicing system manages the inbound financial relationship with customers. It tracks billing for bookings, manages deposits, and records various payment types.

### Invoicing Logic
Invoices (`NvCustomerInvoice`) are generated based on accepted quotes and bookings. They track the total amount, amount already paid, and the remaining balance.
Sources: [README.md:124-126](README.md#L124-L126), [CHANGELOG.md:51-54](CHANGELOG.md#L51-L54)

### Payment Records
Payments (`NvCustomerPayment`) are allocated to specific invoices. The system supports multiple payment types:
*  Customer Deposits
*  Standard Payments
*  Refunds
Sources: [README.md:124-126](README.md#L124-L126), [CHANGELOG.md:51-54](CHANGELOG.md#L51-L54)

### Financial Summary Model
The relationship between invoices and payments is captured in the following ER diagram:

```mermaid
erDiagram
    NvBooking ||--o{ NvCustomerInvoice : "billed by"
    NvCustomerInvoice ||--o{ NvCustomerPayment : "paid via"
    NvCustomerInvoice {
        string invoiceNumber
        currency amount
        currency paidAmount
        currency balanceAmount
        date dueDate
    }
    NvCustomerPayment {
        string paymentNumber
        enum type
        currency amount
        string allocationReference
    }
```

The diagram illustrates the link between bookings, invoices, and the payments allocated to them.
Sources: [scripts/nurivoyage/bootstrap.php:198-202](scripts/nurivoyage/bootstrap.php#L198-L202), [CHANGELOG.md:51-54](CHANGELOG.md#L51-L54)

## Document Generation and Branding

The system provides PDF and Email templates for financial documents to ensure professional communication with customers and suppliers.

### PDF Templates
Static HTML templates define the layout for A4 paper. These templates include NuriVoyage branding, such as the UTNT logo, royal-blue headings, and gold accents.
Sources: [branding/pdf/README.md:1-12](branding/pdf/README.md#L1-L12), [branding/pdf/purchase-order.html:1-18](branding/pdf/purchase-order.html#L1-L18)

| Document Type | Source File | Purpose |
| :--- | :--- | :--- |
| Purchase Order | `purchase-order.html` | Supplier booking request and confirmation. |
| Customer Invoice | `invoice.html` | Billing for travel services. |
| Quotation | `quotation.html` | Initial offer to customer. |
Sources: [branding/pdf/README.md:4-7](branding/pdf/README.md#L4-L7)

### Email Integration
Branded email templates are used to deliver these documents. The system uses Mailpit for local development to capture outbound emails without external delivery.
Sources: [README.md:144-149](README.md#L144-L149), [tests/nurivoyage/smoke.py:101-105](tests/nurivoyage/smoke.py#L101-L105)

## Security and Role Access

Financial records are subject to strict Access Control Lists (ACL) to prevent unauthorized access to sensitive cost and margin data.

*  **Finance Role:** Has full visibility into invoices, payments, purchase orders, and supplier bills. They can approve and settle commissions.
*  **Sales Role:** Can view and create invoices and payments for their own customers but cannot see internal purchase costs or supplier-facing purchase orders.
*  **Management Role:** Has global visibility across all financial and procurement records.
Sources: [scripts/nurivoyage/bootstrap.php:108-142](scripts/nurivoyage/bootstrap.php#L108-L142), [tests/nurivoyage/smoke.py:144-165](tests/nurivoyage/smoke.py#L144-L165)

```mermaid
sequenceDiagram
    participant Sales as "Sales Agent"
    participant Finance as "Finance Role"
    participant DB as "Database"
    
    Sales->>DB: GET /NvCustomerInvoice (Own)
    DB-->>Sales: Return Invoice Data
    Sales-xDB: GET /NvPurchaseOrder
    Note over Sales,DB: Access Denied (403)
    
    Finance->>DB: GET /NvPurchaseOrder
    DB-->>Finance: Return All PO Data
```

The sequence diagram demonstrates role-based restrictions on procurement and invoice visibility.
Sources: [tests/nurivoyage/smoke.py:144-165](tests/nurivoyage/smoke.py#L144-L165), [scripts/nurivoyage/bootstrap.php:110-125](scripts/nurivoyage/bootstrap.php#L110-L125)

## Multi-Currency Handling

The system supports multiple currencies including ZAR (base), USD, GBP, EUR, SAR, and AED. Financial records like Invoices and Purchase Orders store amounts in their transaction currency while supporting conversion snapshots for auditable reporting.
Sources: [README.md:154-159](README.md#L154-L159), [scripts/nurivoyage/bootstrap.php:32-35](scripts/nurivoyage/bootstrap.php#L32-L35)

### Currency Conversion
The system integrates with the Frankfurter provider to fetch exchange rates. These rates are used to calculate converted values, but snapshots are preserved to maintain an audit trail for specific transactions.
Sources: [README.md:154-161](README.md#L154-L161), [CHANGELOG.md:146-148](CHANGELOG.md#L146-L148)

## Summary

The Procurement, Invoices, and Payments module enables NuriVoyage to manage the end-to-end financial lifecycle of travel bookings. By separating customer-facing invoices from supplier-facing purchase orders and enforcing role-based security, the system maintains financial integrity while providing operational transparency to agents, finance teams, and management.
Sources: [README.md:121-127](README.md#L121-L127), [CHANGELOG.md:46-56](CHANGELOG.md#L46-L56)
