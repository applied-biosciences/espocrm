---
title: "Security Audit and Governance"
wiki_page_id: "security-governance"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](CHANGELOG.md)
- [README.md](README.md)
- [scripts/nurivoyage/bootstrap.php](scripts/nurivoyage/bootstrap.php)
- [tests/nurivoyage/smoke.py](tests/nurivoyage/smoke.py)
- [tests/nurivoyage/stage17.py](tests/nurivoyage/stage17.py)
</details>

# Security Audit and Governance

The Security Audit and Governance module provides a framework for tracking security events, managing user consent, performing access reviews, and ensuring regulatory compliance through retention rules and governance checks. This module introduces immutable audit logs and specialized entities to monitor system integrity and data privacy.

The system enforces strict Access Control Lists (ACLs) where audit records remain read-only for all users, while Management and Finance roles oversee governance administration. Operational roles receive restricted visibility to ensure the principle of least privilege.

Sources: [README.md:129-132](README.md#L129-L132), [CHANGELOG.md:46-51](CHANGELOG.md#L46-L51), [scripts/nurivoyage/bootstrap.php:123-145](scripts/nurivoyage/bootstrap.php#L123-L145)

## Core Entities and Architecture

The governance framework consists of five primary entities registered within the NuriVoyage metadata. Each entity manages a specific aspect of security or compliance.

| Entity | Purpose |
| :--- | :--- |
| `NvSecurityAudit` | Records immutable security events such as logins and access denials. |
| `NvConsent` | Tracks user permissions for data processing and communication. |
| `NvAccessReview` | Manages periodic audits of user permissions and role assignments. |
| `NvRetentionRule` | Defines data lifecycle policies, including archival and deletion schedules. |
| `NvGovernanceCheck` | Records metadata regarding system security status and remediation. |

Sources: [tests/nurivoyage/stage17.py:8-10](tests/nurivoyage/stage17.py#L8-L10), [scripts/nurivoyage/bootstrap.php:147-158](scripts/nurivoyage/bootstrap.php#L147-L158)

### Governance Data Relationships
The following diagram illustrates how governance entities relate to core system components like Users and Customers.

```mermaid
erDiagram
    USER ||--o{ NV_SECURITY_AUDIT : "triggers"
    USER ||--o{ NV_ACCESS_REVIEW : "is reviewed by"
    USER ||--o{ NV_GOVERNANCE_CHECK : "owns remediation"
    CUSTOMER ||--o{ NV_CONSENT : "provides"
    NV_RETENTION_RULE }|--|| ENTITY_TYPE : "governs"
```

The diagram shows that security audits and access reviews center on the User, while consent is linked to Customer records. Retention rules apply globally to specific entity types.
Sources: [scripts/nurivoyage/bootstrap.php:147-158](scripts/nurivoyage/bootstrap.php#L147-L158)

## Security Auditing

The `NvSecurityAudit` entity captures system-level events to maintain an auditable trail of activity. Events include logins, logouts, and access denials.

### Event Characteristics
*  **Immutability**: Audit records are flagged as immutable, preventing any modification after creation.
*  **Severity Levels**: Events are categorized by severity, such as `Info` or `Warning`.
*  **Contextual Metadata**: Every event captures the IP address, occurred timestamp, target entity, and specific event details.

Sources: [scripts/nurivoyage/bootstrap.php:147-150](scripts/nurivoyage/bootstrap.php#L147-L150), [CHANGELOG.md:49](CHANGELOG.md#L49)

### Audit Visibility Logic
The system restricts visibility based on the user's role. While Management and Finance see all events, standard users like Sales Agents can only view their own generated events.

```mermaid
flowchart TD
    Request[Access Audit Record] --> IsAdmin{Manager or Finance?}
    IsAdmin -- Yes --> ShowAll[View All Audit Records]
    IsAdmin -- No --> OwnOnly{Own Event?}
    OwnOnly -- Yes --> ShowOwn[View Record]
    OwnOnly -- No --> Deny[Access Denied 403/404]
```

The flowchart demonstrates the ACL logic applied to security audit logs to prevent unauthorized lateral visibility.
Sources: [tests/nurivoyage/stage17.py:15-16](tests/nurivoyage/stage17.py#L15-L16), [scripts/nurivoyage/bootstrap.php:123-145](scripts/nurivoyage/bootstrap.php#L123-L145)

## Governance and Compliance

Governance entities manage the lifecycle of security policies and user permissions.

### Consent Management
The `NvConsent` entity tracks the status of customer permissions. It supports a lifecycle including `Granted` and `Withdrawn` states. Finance roles can record and update these statuses, but the system denies deletion of consent records to preserve audit history.
Sources: [tests/nurivoyage/stage17.py:17-19](tests/nurivoyage/stage17.py#L17-L19), [scripts/nurivoyage/bootstrap.php:151-152](scripts/nurivoyage/bootstrap.php#L151-L152)

### Access Reviews and Retention
*  **Access Reviews**: Managers conduct periodic or ad-hoc reviews of user access. These reviews track the subject user, the reviewer, findings, and evidence references.
*  **Retention Rules**: These rules define how long specific data, such as `NvTravelDocument`, should be kept before an `Archive` or `Delete` action occurs. They include legal basis documentation and review schedules.

Sources: [tests/nurivoyage/stage17.py:21-23](tests/nurivoyage/stage17.py#L21-L23), [scripts/nurivoyage/bootstrap.php:153-155](scripts/nurivoyage/bootstrap.php#L153-L155)

### Governance Checks
`NvGovernanceCheck` captures the results of automated or manual security validations. It tracks checks for secrets, roles, field visibility, and backups. It does not store actual secrets; it only records the `Pass`/`Fail` status and remediation metadata.
Sources: [scripts/nurivoyage/bootstrap.php:156-158](scripts/nurivoyage/bootstrap.php#L156-L158), [README.md:131-132](README.md#L131-L132)

## Access Control Implementation

The bootstrap process explicitly defines permissions for governance entities across different system roles.

| Role | `NvSecurityAudit` | `NvGovernanceCheck` | `NvConsent` |
| :--- | :--- | :--- | :--- |
| **Management** | Read: All | Create: Yes, Edit: All | Create: Yes, Edit: All |
| **Finance** | Read: All | Create: Yes, Edit: All | Create: Yes, Edit: All |
| **Sales Agent** | Read: Own | Read: All, Edit: No | Read: All, Edit: No |
| **Operations** | Read: Own | Read: All, Edit: No | Read: All, Edit: No |

Sources: [scripts/nurivoyage/bootstrap.php:123-145](scripts/nurivoyage/bootstrap.php#L123-L145)

### Permission Enforcement Flow

```mermaid
sequenceDiagram
    participant User as Sales Agent
    participant API as Espo API
    participant DB as Database
    User->>API: DELETE /api/v1/NvConsent/{id}
    API->>DB: Check ACL Permissions
    DB-->>API: Deletion Denied (no delete)
    API--xUser: HTTP 403 Forbidden
```

The sequence diagram illustrates an attempted unauthorized deletion of a governance record being blocked by the system's ACL layer.
Sources: [tests/nurivoyage/stage17.py:19](tests/nurivoyage/stage17.py#L19), [scripts/nurivoyage/bootstrap.php:143](scripts/nurivoyage/bootstrap.php#L143)

## Summary

Security Audit and Governance in NuriVoyage ensures system accountability through immutable logging and structured compliance entities. By separating operational duties from governance administration via strict ACLs, the platform maintains a high security posture while tracking the necessary data for consent and retention mandates. All governance activities are recorded without exposing underlying sensitive credentials or secrets within the database.

Sources: [README.md:130-132](README.md#L130-L132), [CHANGELOG.md:46-51](CHANGELOG.md#L46-L51)
