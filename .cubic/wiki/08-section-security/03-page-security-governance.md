---
title: "Security Audit and Governance"
wiki_page_id: "page-security-governance"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](v10.0.11.00/README.md)
- [CHANGELOG.md](v10.0.11.00/CHANGELOG.md)
- [scripts/nurivoyage/bootstrap.php](v10.0.11.00/scripts/nurivoyage/bootstrap.php)
- [tests/nurivoyage/stage17.py](v10.0.11.00/tests/nurivoyage/stage17.py)
- [tests/integration/Espo/Stream/AuditTest.php](v10.0.11.00/tests/integration/Espo/Stream/AuditTest.php)
- [application/Espo/Tools/EntityManager/EntityManager.php](v10.0.11.00/application/Espo/Tools/EntityManager/EntityManager.php)
- [AGENTS.md](v10.0.11.00/AGENTS.md)
</details>

# Security Audit and Governance

Security Audit and Governance provides a framework for immutable event logging, data consent management, access reviews, and retention policy enforcement. This system ensures that NuriVoyage maintains high security standards and regulatory compliance by tracking all sensitive actions and governing how data is accessed and stored. Sources: [README.md:210-214](README.md#L210-L214), [CHANGELOG.md:52-57](CHANGELOG.md#L52-L57)

The module introduces five primary entities: `NvSecurityAudit`, `NvConsent`, `NvAccessReview`, `NvRetentionRule`, and `NvGovernanceCheck`. These entities support a "least-privilege" model where audit records are immutable and operational roles have restricted visibility into governance metadata. Sources: [tests/nurivoyage/stage17.py:8](tests/nurivoyage/stage17.py#L8), [CHANGELOG.md:55-57](CHANGELOG.md#L55-L57)

## System Architecture and Entities

The system organizes security data into specialized entities that manage different aspects of the governance lifecycle. Management and Finance roles typically administer these records, while Sales and Operations roles receive restricted, read-only, or "own-only" access. Sources: [scripts/nurivoyage/bootstrap.php:143-155](scripts/nurivoyage/bootstrap.php#L143-L155), [tests/nurivoyage/stage17.py:10-14](tests/nurivoyage/stage17.py#L10-L14)

### Governance Entities

| Entity | Purpose | Key Attributes |
| :--- | :--- | :--- |
| **NvSecurityAudit** | Records immutable security events. | Event Type, Severity, User, IP Address, Occurred At. |
| **NvConsent** | Tracks customer data processing permissions. | Consent Type, Status (Granted/Withdrawn), Expiry. |
| **NvAccessReview** | Documents periodic user permission audits. | Review Type, Reviewer, Status, Findings. |
| **NvRetentionRule** | Defines data lifecycle and archival policies. | Entity Type, Retention Years, Action (Archive/Delete). |
| **NvGovernanceCheck**| Monitors system-wide security posture. | Check Type (Secrets, Roles, Backups), Status, Details. |

Sources: [scripts/nurivoyage/bootstrap.php:178-192](scripts/nurivoyage/bootstrap.php#L178-L192), [tests/nurivoyage/stage17.py:8](tests/nurivoyage/stage17.py#L8)

### Security Logic Flow

The following diagram illustrates how security events and governance checks are processed and restricted based on role-based access control (RBAC).

```mermaid
flowchart TD
    User[User/System Actor] --> Action[Perform Sensitive Action]
    Action --> Audit[Create NvSecurityAudit Record]
    Audit --> Immutable[Set Immutable Flag]
    
    subgraph AccessControl [Access Control Layer]
        Admin[Management/Finance] -->|Full Access| Gov[Governance Entities]
        Sales[Sales/Ops] -->|Restricted| Gov
    end
    
    Gov --> Review[Access Reviews]
    Gov --> Consent[Consent Management]
    Gov --> Retention[Retention Rules]
    
    Immutable -.->|Deny Delete/Edit| Audit
```

The system captures actions as immutable audit logs while permitting Management to perform periodic reviews. Sources: [scripts/nurivoyage/bootstrap.php:143-157](scripts/nurivoyage/bootstrap.php#L143-L157), [tests/nurivoyage/stage17.py:17-19](tests/nurivoyage/stage17.py#L17-L19)

## Access Control and Visibility

Access to Security and Governance data is governed by strict Access Control Lists (ACLs). Audit records are read-only for all users to ensure the integrity of the ledger. Sources: [scripts/nurivoyage/bootstrap.php:154-155](scripts/nurivoyage/bootstrap.php#L154-L155), [tests/nurivoyage/stage17.py:14-16](tests/nurivoyage/stage17.py#L14-L16)

### Role-Based Permissions

*  **Management & Finance:** These roles can create and edit Governance Checks, Access Reviews, and Retention Rules. They have "all" read access to security audits. Sources: [scripts/nurivoyage/bootstrap.php:156-159](scripts/nurivoyage/bootstrap.php#L156-L159), [tests/nurivoyage/stage17.py:10-11](tests/nurivoyage/stage17.py#L10-L11)
*  **Sales & Operations:** These roles are restricted to "own" read access for security audits. They cannot delete or modify consent records once created. Sources: [scripts/nurivoyage/bootstrap.php:154](scripts/nurivoyage/bootstrap.php#L154), [tests/nurivoyage/stage17.py:14-19](tests/nurivoyage/stage17.py#L14-L19)
*  **Audit Immutability:** The system denies delete and update operations on `NvSecurityAudit` and `NvConsent` records for non-administrative roles to prevent tampering. Sources: [tests/nurivoyage/stage17.py:17-19](tests/nurivoyage/stage17.py#L17-L19), [CHANGELOG.md:55](CHANGELOG.md#L55)

### Data Access Sequence

```mermaid
sequenceDiagram
    participant S as Sales Agent
    participant A as API/Controller
    participant D as Database (Audit/Gov)
    participant M as Management
    
    S->>A: GET /NvSecurityAudit
    A->>D: SELECT where assignedUserId = SalesID
    D-->>A: Own audit events
    A-->>S: JSON Response
    
    M->>A: POST /NvAccessReview
    A->>D: INSERT Access Review Record
    D-->>A: Success
    A-->>M: Record Created
    
    S-xA: DELETE /NvConsent/{id}
    Note right of A: Denied (403/404)
```

Sources: [tests/nurivoyage/stage17.py:14-23](tests/nurivoyage/stage17.py#L14-L23), [scripts/nurivoyage/bootstrap.php:154-157](scripts/nurivoyage/bootstrap.php#L154-L157)

## Governance Checks and Compliance

Governance checks are periodic evaluations of system safety. These checks record status and remediation metadata but are strictly prohibited from storing sensitive values such as secrets or passwords directly in the application database. Sources: [README.md:213-214](README.md#L213-L214), [scripts/nurivoyage/bootstrap.php:188-192](scripts/nurivoyage/bootstrap.php#L188-L192)

### Check Types and Scope

The system seeds several standard governance checks during bootstrap:
*  **Secrets:** Validates environment-only secret configuration.
*  **Roles:** Audits Role ACL configurations.
*  **Field Visibility:** Validates sensitive field masking (e.g., `purchaseCost` hidden from Sales).
*  **Backups:** Confirms offline SQL and object backup status.
*  **Retention:** Validates the application of retention policies.

Sources: [scripts/nurivoyage/bootstrap.php:188-192](scripts/nurivoyage/bootstrap.php#L188-L192), [CHANGELOG.md:54](CHANGELOG.md#L54)

## Data Retention and Consent

Retention rules manage the lifecycle of entities like `NvTravelDocument`. These rules specify how many years a record is kept before an "Archive" or "Delete" action is performed. Sources: [scripts/nurivoyage/bootstrap.php:185-187](scripts/nurivoyage/bootstrap.php#L185-L187)

Consent records (`NvConsent`) track the legal basis for customer interaction. Once a status is set to "Withdrawn," the system restricts communication based on the associated `consentType`. Sources: [tests/nurivoyage/stage17.py:17-19](tests/nurivoyage/stage17.py#L17-L19), [scripts/nurivoyage/bootstrap.php:181-183](scripts/nurivoyage/bootstrap.php#L181-L183)

### Integration with File Storage

Private travel documents and passport photos are stored using a MinIO (S3-compatible) storage adapter. Governance rules ensure these files are only accessible to authorized roles (Operations/Management) and are subject to the same retention policies as their parent records. Sources: [AGENTS.md:14](AGENTS.md#L14), [README.md:118-125](README.md#L118-L125)

## Implementation Details

The system uses standard EspoCRM controller patterns but overrides default behavior via metadata and ACL definitions to enforce immutability.

```php
// Example of Governance Check Types seeded during bootstrap
// Sources: [scripts/nurivoyage/bootstrap.php:188-192]
foreach ([
    ['Secrets', 'Synthetic secrets check'],
    ['Roles', 'Synthetic role ACL check'],
    ['Field Visibility', 'Synthetic sensitive field check']
] as [$type, $name]) {
    upsert('NvGovernanceCheck', 'name', $name, [
        'checkType' => $type,
        'status' => 'Pass',
        'checkedAt' => '2026-10-17 09:30:00',
        'remediationOwnerId' => $userIds['manager']
    ]);
}
```

The `NvSecurityAudit` entity is registered with `controllers/record` but its metadata prevents user-initiated edits through the API. Sources: [tests/nurivoyage/stage17.py:9](tests/nurivoyage/stage17.py#L9), [CHANGELOG.md:55](CHANGELOG.md#L55)

## Summary

Security Audit and Governance in NuriVoyage establishes a robust compliance layer. It centralizes audit logs, manages customer consent, and facilitates regular access reviews while strictly enforcing role-based visibility. By maintaining immutable records and ensuring that sensitive governance metadata is separated from actual secrets, the project meets production-readiness requirements for secure travel management. Sources: [CHANGELOG.md:52-57](CHANGELOG.md#L52-L57), [README.md:210-214](README.md#L210-L214)
