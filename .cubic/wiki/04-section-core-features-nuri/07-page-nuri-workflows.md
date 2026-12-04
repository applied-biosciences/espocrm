---
title: "Workflows and Performance Reporting"
wiki_page_id: "page-nuri-workflows"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [custom/Espo/Custom/Controllers/NvWorkflowTask.php](custom/Espo/Custom/Controllers/NvWorkflowTask.php)
- [custom/Espo/Custom/Controllers/NvPerformanceReport.php](custom/Espo/Custom/Controllers/NvPerformanceReport.php)
- [scripts/nurivoyage/bootstrap.php](scripts/nurivoyage/bootstrap.php)
- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
- [tests/nurivoyage/smoke.py](tests/nurivoyage/smoke.py)
</details>

# Workflows and Performance Reporting

The NuriVoyage platform provides automation controls and financial insights through two primary modules: Workflow Controls and Performance Reporting. The Workflow module automates operational tasks such as approvals, reminders, and document expiry alerts. The Performance Reporting module aggregates financial data to provide visibility into profitability, sales, and operational efficiency.

These modules are integrated into the "Management Dashboards & Reporting" and "Purchasing & Finance" navigation groups respectively. Access to these features is strictly governed by role-based access control (RBAC), ensuring that financial summaries and management tasks are visible only to authorized personas such as Finance and Management.

Sources: [README.md:164-168](README.md#L164-L168), [README.md:193-195](README.md#L193-L195), [scripts/nurivoyage/bootstrap.php:124-128](scripts/nurivoyage/bootstrap.php#L124-L128)

## Workflow Controls

Workflow Controls manage the lifecycle of automated tasks within the NuriVoyage system. This module tracks operational requirements, including quote approvals, customer reminders, and supplier follow-ups.

### Workflow Task Types
The system categorizes workflow tasks into specific types to drive automation logic. Each task includes status tracking, priority levels, and escalation metadata.

| Task Type | Description | Default Priority |
| :--- | :--- | :--- |
| Approval | Used for synthetic quote approval processes. | Normal |
| Reminder | Generates synthetic customer reminders. | Normal |
| Document Expiry | Alerts for expiring travel documents (e.g., passports). | Normal |
| Supplier Follow-up | Manages supplier confirmation status tracking. | Normal |
| Exception | Tracks unresolved exceptions and errors. | High |

Sources: [scripts/nurivoyage/bootstrap.php:143-146](scripts/nurivoyage/bootstrap.php#L143-L146), [README.md:193-195](README.md#L193-L195), [CHANGELOG.md:126-128](CHANGELOG.md#L126-L128)

### Workflow Architecture
Workflow tasks are implemented as custom entities within the EspoCRM framework. The controller extends the base template controller to manage standard CRUD operations while supporting custom fields for due dates and escalation status.

```mermaid
flowchart TD
    subgraph Controller_Layer
        C[NvWorkflowTask.php]
    end
    subgraph Core_Templates
        B[Base Controller]
    end
    subgraph Data_Fields
        F1[status]
        F2[priority]
        F3[dueAt]
        F4[reminderAt]
        F5[lastAction]
    end
    C --> B
    C -.-> Data_Fields
```

The diagram shows the inheritance structure where the NvWorkflowTask controller leverages core EspoCRM templates to manage specific workflow data fields.
Sources: [custom/Espo/Custom/Controllers/NvWorkflowTask.php:1-6](custom/Espo/Custom/Controllers/NvWorkflowTask.php#L1-L6), [scripts/nurivoyage/bootstrap.php:143-146](scripts/nurivoyage/bootstrap.php#L143-L146)

## Performance Reporting

Performance Reporting provides high-level financial and operational summaries. The module generates reports that aggregate data from bookings, invoices, and supplier bills to calculate totals for sales, costs, and profitability.

### Report Categories
The system supports six primary report types, each serving a specific management or finance function.

| Report Type | Focus Area | Key Metrics |
| :--- | :--- | :--- |
| Profitability | Overall financial health | salesTotal, costTotal, profitTotal |
| Sales Performance | Agent and volume tracking | completedSales, openBookings |
| Operations Performance | Operational throughput | openBookings, completedSales |
| Supplier Payables | Outstanding liabilities | supplierOutstanding |
| Debtors | Customer accounts receivable | debtorTotal |
| Creditors | Supplier accounts payable | creditorTotal, supplierOutstanding |

Sources: [scripts/nurivoyage/bootstrap.php:134-142](scripts/nurivoyage/bootstrap.php#L134-L142), [README.md:164-168](README.md#L164-L168)

### Data Flow for Performance Reporting
Performance reports process record counts and currency totals across specific date periods.

```mermaid
flowchart TD
    P[Period Start/End] --> R[NvPerformanceReport]
    subgraph Data_Aggregation
        B[Bookings] --> R
        I[Invoices] --> R
        S[Suppliers] --> R
    end
    R --> D[Dashboard Visualization]
```

The diagram illustrates how the NvPerformanceReport entity aggregates data from bookings, invoices, and suppliers within a defined date range to populate dashboard metrics.
Sources: [scripts/nurivoyage/bootstrap.php:134-142](scripts/nurivoyage/bootstrap.php#L134-L142), [CHANGELOG.md:106-108](CHANGELOG.md#L106-L108)

## Security and Permissions

Access to workflows and performance reports is restricted via the Access Control List (ACL). While Management and Finance have full administrative access, operational roles have limited visibility.

*  **Management:** Full access to create, read, edit, and delete all reports and workflow tasks.
*  **Finance:** Read and edit access to performance reports and specific financial workflow approvals.
*  **Sales/Operations:** Restricted access; typically can only see tasks assigned to them and are denied access to sensitive profitability reports.

Sources: [scripts/nurivoyage/bootstrap.php:97-120](scripts/nurivoyage/bootstrap.php#L97-L120), [tests/nurivoyage/smoke.py:126-140](tests/nurivoyage/smoke.py#L126-L140)

### Role-Based Access Table
| Role | Performance Reports | Workflow Tasks |
| :--- | :--- | :--- |
| Management | Create/Read/Edit | Create/Read/Edit |
| Finance | Read/Edit | Read/Edit |
| Sales Agent | Denied (ACL Default) | Read (Own) |
| Operations | Denied (ACL Default) | Read (Own) |

Sources: [scripts/nurivoyage/bootstrap.php:100-115](scripts/nurivoyage/bootstrap.php#L100-L115), [CHANGELOG.md:61-64](CHANGELOG.md#L61-L64)

## Summary

The Workflows and Performance Reporting modules provide the necessary infrastructure for NuriVoyage to automate travel management operations and monitor financial performance. By utilizing custom EspoCRM controllers and entities, the system ensures that complex travel lifecycles—from quote approval to final settlement—are auditable and visible to the appropriate personnel through role-filtered dashboards.

Sources: [README.md:204-206](README.md#L204-L206), [CHANGELOG.md:126-128](CHANGELOG.md#L126-L128)
