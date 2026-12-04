---
title: "Commissions and Settlements"
wiki_page_id: "page-nuri-commissions"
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

# Commissions and Settlements

NuriVoyage manages sales agent compensation through the Commissions and Settlements system. This module tracks commission numbers, basis amounts, frozen rule snapshots, approval states, and payment timestamps. It ensures that financial personnel can settle obligations while sales agents maintain visibility into their earned incentives.

Sources: [README.md:162-165](README.md#L162-L165), [CHANGELOG.md:46-49](CHANGELOG.md#L46-L49)

## System Architecture and Data Model

The system uses two primary custom entities: `NvAgent` and `NvCommission`. `NvAgent` stores profile-level metadata for individuals entitled to compensation, while `NvCommission` represents specific financial transactions linked to bookings.

### Agent Profile (`NvAgent`)
The `NvAgent` entity acts as a first-class record backed by the `nv_agent` database table. It maintains the link between the CRM user and their commercial terms.

| Field | Type | Description |
| :--- | :--- | :--- |
| `name` | VARCHAR(255) | Name of the agent. |
| `user_id` | VARCHAR(24) | Foreign key to the System User. |
| `commission_type` | VARCHAR(100) | Method of calculation (e.g., "Percent of Sale"). |
| `commission_rate` | DECIMAL(16,8) | The rate applied to the basis. |
| `commission_paid` | DECIMAL(16,8) | Cumulative amount already settled. |
| `commission_owed` | DECIMAL(16,8) | Current outstanding balance. |
| `completed_sales` | INT | Count of finalized transactions. |

Sources: [scripts/nurivoyage/bootstrap.php:57-78](scripts/nurivoyage/bootstrap.php#L57-L78), [scripts/nurivoyage/bootstrap.php:175-180](scripts/nurivoyage/bootstrap.php#L175-L180)

### Commission Transaction (`NvCommission`)
Individual commission records track the lifecycle of a single payment from creation to settlement.

```mermaid
erDiagram
    NvAgent ||--o{ NvCommission : earns
    NvBooking ||--|| NvCommission : triggers
    User ||--o{ NvCommission : assigned_to
    NvCommission {
        string name
        decimal amount
        string amountCurrency
        string method
        string status
        datetime approvedAt
        datetime paidAt
        text ruleSnapshot
    }
```

The diagram shows the relationships between the commission record, the booking it originates from, and the agent who receives it. 
Sources: [scripts/nurivoyage/bootstrap.php:213-215](scripts/nurivoyage/bootstrap.php#L213-L215), [CHANGELOG.md:46-49](CHANGELOG.md#L46-L49)

## Lifecycle and Workflow

Commissions follow a specific progression: creation, rule freezing, approval, and settlement.

1.  **Creation:** A commission is generated and linked to an `NvBooking`.
2.  **Freezing:** The system records a `ruleSnapshot`. This immutable text field captures the calculation logic used at the time of creation to prevent retrospective changes from affecting earned amounts.
3.  **Approval:** Finance or Management roles review the amount.
4.  **Settlement:** Upon payment, `paidAt` and settlement references are updated.

Sources: [README.md:162-165](README.md#L162-L165), [CHANGELOG.md:46-49](CHANGELOG.md#L46-L49), [scripts/nurivoyage/bootstrap.php:213-215](scripts/nurivoyage/bootstrap.php#L213-L215)

## Security and Access Control

Access to commission data is strictly governed by the user's assigned role. The system enforces "own-only" visibility for operational roles while providing broader access to administrative and financial roles.

### Role-Based Access Levels

| Role | Access Level | Description |
| :--- | :--- | :--- |
| **Sales Agent** | Read (Own) | Can only see commissions where they are the `assignedUser`. Creation is denied. |
| **Finance** | Read/Edit (All) | Can view all commissions and update payment/status fields. Cannot change rules/owners. |
| **Management** | Read/Edit (All) | Full administrative access to the module. |
| **Operations** | Denied | No access to the Commission module. |

Sources: [scripts/nurivoyage/bootstrap.php:137-140](scripts/nurivoyage/bootstrap.php#L137-L140), [scripts/nurivoyage/bootstrap.php:154-158](scripts/nurivoyage/bootstrap.php#L154-L158), [tests/nurivoyage/smoke.py:168-175](tests/nurivoyage/smoke.py#L168-L175)

### Security Implementation
The system prevents unauthorized access at the API level. For example, Sales Agents attempting to access a commission assigned to another user receive an `HTTP 403` or `404` error.

```mermaid
sequenceDiagram
    participant Agent as Sales Agent
    participant API as REST API
    participant ACL as ACL Manager
    participant DB as MariaDB
    Agent->>API: GET /api/v1/NvCommission
    API->>ACL: Validate Scope Access
    ACL-->>API: Filter by assignedUserId
    API->>DB: SELECT * FROM nv_commission WHERE assigned_user_id = 'current_user'
    DB-->>API: User's commissions
    API-->>Agent: JSON Response (Filtered)
```

The sequence diagram illustrates how the API filters results based on the user's identity to enforce data boundaries.
Sources: [tests/nurivoyage/smoke.py:168-175](tests/nurivoyage/smoke.py#L168-L175), [scripts/nurivoyage/bootstrap.php:137-140](scripts/nurivoyage/bootstrap.php#L137-L140)

## Performance Reporting

The `NvPerformanceReport` entity summarizes commission-related data for management. These reports include `salesTotal`, `profitTotal`, and `completedSales`, allowing the organization to track agent performance and total liabilities.

Sources: [scripts/nurivoyage/bootstrap.php:181-190](scripts/nurivoyage/bootstrap.php#L181-L190)

## Summary

The Commissions and Settlements system provides a secure, auditable framework for managing agent incentives. By utilizing immutable rule snapshots and strict role-based access controls, NuriVoyage ensures financial integrity while allowing agents to track their own performance and earnings. Management and Finance roles maintain the necessary oversight to approve and settle payments within the travel management lifecycle.
