---
title: "Workflows and Reporting"
wiki_page_id: "nuri-workflows-reporting"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [custom/Espo/Custom/Controllers/NvWorkflowTask.php](custom/Espo/Custom/Controllers/NvWorkflowTask.php)
- [custom/Espo/Custom/Controllers/NvPerformanceReport.php](custom/Espo/Custom/Controllers/NvPerformanceReport.php)
- [scripts/nurivoyage/bootstrap.php](scripts/nurivoyage/bootstrap.php)
- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
</details>

# Workflows and Reporting

Workflows and Reporting provides the automation and analytical layer for the NuriVoyage platform. This system manages operational tasks, tracks business performance through role-filtered reports, and enforces governance via auditable workflow controls. It consists of the `NvWorkflowTask` entity for operational task management and the `NvPerformanceReport` entity for financial and operational data aggregation.

The module allows different roles, such as Management and Finance, to oversee profitability, sales, and supplier payables while Sales Agents focus on their individual commissions and follow-ups. Sources: [README.md](README.md), [scripts/nurivoyage/bootstrap.php:127-142](scripts/nurivoyage/bootstrap.php#L127-L142)

## Workflow Task Management

Operational workflows are governed by the `NvWorkflowTask` entity. This component tracks approvals, reminders, and exceptions throughout the travel management lifecycle. Every task includes priority levels and status tracking to ensure operational consistency. Sources: [CHANGELOG.md:144-147](CHANGELOG.md#L144-L147), [scripts/nurivoyage/bootstrap.php:156-159](scripts/nurivoyage/bootstrap.php#L156-L159)

### Workflow Controls and Logic
The system implements several automation classes to manage task priorities and due dates:
*  **Approval**: Used for synthetic quote approvals.
*  **Reminder**: Triggers customer follow-ups.
*  **Document Expiry**: Alerts staff to passport or visa expiration.
*  **Supplier Follow-up**: Tracks supplier confirmations.
*  **Exception**: Manages high-priority unresolved issues.

Sources: [CHANGELOG.md:144-147](CHANGELOG.md#L144-L147), [scripts/nurivoyage/bootstrap.php:157-159](scripts/nurivoyage/bootstrap.php#L157-L159)

The following diagram illustrates the lifecycle of a workflow task:

```mermaid
flowchart TD
    Start[Task Created] --> Open[Status: Open]
    Open --> Action[Perform Last Action]
    Action --> Prio{Check Priority}
    Prio -->|High| Escalation[Escalated State]
    Prio -->|Normal| Processing[Normal Queue]
    Escalation --> Closed[Status: Closed]
    Processing --> Closed
```

Sources: [CHANGELOG.md:144-147](CHANGELOG.md#L144-L147), [scripts/nurivoyage/bootstrap.php:156-159](scripts/nurivoyage/bootstrap.php#L156-L159)

## Performance Reporting

Performance reports aggregate financial data into role-filtered summaries. These reports provide visibility into profitability, debtor/creditor balances, and sales performance. Access to these dashboards is strictly controlled via ACL (Access Control List) settings defined during system bootstrap. Sources: [README.md](README.md), [scripts/nurivoyage/bootstrap.php:150-155](scripts/nurivoyage/bootstrap.php#L150-L155)

### Report Categories
The reporting system categorizes data into specific functional areas:

| Report Type | Description | Key Metrics Tracked |
| :--- | :--- | :--- |
| **Profitability** | Overall business health | Sales Total, Cost Total, Profit Total |
| **Sales Performance** | Agent and volume tracking | Completed Sales, Open Bookings |
| **Operations** | Task and segment efficiency | Open Bookings, Completed Sales |
| **Supplier Payables** | Outstanding vendor liabilities | Supplier Outstanding, Creditor Total |
| **Debtors/Creditors** | Outstanding customer/vendor balances | Debtor Total, Creditor Total |

Sources: [scripts/nurivoyage/bootstrap.php:150-155](scripts/nurivoyage/bootstrap.php#L150-L155), [CHANGELOG.md:131-134](CHANGELOG.md#L131-L134)

### Data Flow for Performance Reporting
The reporting engine processes record data to populate synthetic dashboards for local UAT and production analysis:

```mermaid
sequenceDiagram
    participant User as Management Role
    participant Controller as NvPerformanceReport Controller
    participant DB as Database
    User->>Controller: Request Profitability Report
    Controller->>DB: SELECT SUM(salesTotal), SUM(costTotal)
    DB-->>Controller: Return aggregated results
    Controller->>Controller: Calculate profitTotal
    Controller-->>User: Display Performance Dashboard
```

Sources: [custom/Espo/Custom/Controllers/NvPerformanceReport.php](custom/Espo/Custom/Controllers/NvPerformanceReport.php), [scripts/nurivoyage/bootstrap.php:150-155](scripts/nurivoyage/bootstrap.php#L150-L155)

## Security and Governance Workflows

The platform integrates governance checks and security audits into its workflow architecture. Governance records ensure that infrastructure, monitoring, and secrets remain compliant with system requirements. Sources: [README.md](README.md), [CHANGELOG.md:58-64](CHANGELOG.md#L58-L64)

### Governance Check Types
The system performs regular checks against several critical areas:
1.  **Secrets**: Validates environment-only secret configuration.
2.  **Roles**: Checks ACL and role boundary integrity.
3.  **Field Visibility**: Ensures sensitive fields are hidden from restricted roles.
4.  **Backups**: Verifies SQL and object store backup health.
5.  **Retention**: Tracks traveller document retention compliance.

Sources: [CHANGELOG.md:58-64](CHANGELOG.md#L58-L64), [scripts/nurivoyage/bootstrap.php:171-174](scripts/nurivoyage/bootstrap.php#L171-L174)

```mermaid
erDiagram
    NvSecurityAudit ||--o{ User : "tracks action by"
    NvGovernanceCheck }|--|| User : "remediated by"
    NvAccessReview }|--|| User : "reviewer"
    NvAccessReview }|--|| User : "subject"
    NvRetentionRule }|--|| User : "reviewed by"
```

Citations for diagram entities: [scripts/nurivoyage/bootstrap.php:161-174](scripts/nurivoyage/bootstrap.php#L161-L174)

## Implementation and Access Control

Workflows and reports are implemented as custom entities within the `Espo\Custom\Controllers` namespace. Access is defined by the system bootstrap process which maps roles to specific permissions. Sources: [custom/Espo/Custom/Controllers/NvWorkflowTask.php:26](custom/Espo/Custom/Controllers/NvWorkflowTask.php#L26), [custom/Espo/Custom/Controllers/NvPerformanceReport.php:26](custom/Espo/Custom/Controllers/NvPerformanceReport.php#L26)

### Role-Based Access Table
| Role | Access Level | Entities |
| :--- | :--- | :--- |
| **Management** | Full Access | All Reports and Workflow Tasks |
| **Finance** | Aggregated Access | Profitability, Payables, Debtors |
| **Sales Agent** | Restricted Access | Own Commissions, Assigned Reminders |
| **Operations** | Operational Access | Document Expiry, Supplier Follow-ups |

Sources: [scripts/nurivoyage/bootstrap.php:100-130](scripts/nurivoyage/bootstrap.php#L100-L130), [CHANGELOG.md:61-64](CHANGELOG.md#L61-L64)

## Summary

The Workflows and Reporting system centralizes business intelligence and operational automation. By utilizing the `NvWorkflowTask` for daily task management and `NvPerformanceReport` for long-term financial analysis, the platform provides a unified interface for travel management governance. Role-based security ensures that sensitive financial and operational data is only visible to authorized personnel, supporting both local development and production readiness. Sources: [README.md](README.md), [CHANGELOG.md:144-147](CHANGELOG.md#L144-L147), [scripts/nurivoyage/bootstrap.php:180-184](scripts/nurivoyage/bootstrap.php#L180-L184)
