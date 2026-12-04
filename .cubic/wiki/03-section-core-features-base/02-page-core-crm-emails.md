---
title: "Email Integration"
wiki_page_id: "page-core-crm-emails"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Core/Mail/Importer/DefaultImporter.php](application/Espo/Core/Mail/Importer/DefaultImporter.php)
- [application/Espo/Resources/i18n/en_US/InboundEmail.json](application/Espo/Resources/i18n/en_US/InboundEmail.json)
- [application/Espo/Resources/i18n/en_US/Settings.json](application/Espo/Resources/i18n/en_US/Settings.json)
- [scripts/nurivoyage/bootstrap.php](scripts/nurivoyage/bootstrap.php)
- [branding/email/README.md](branding/email/README.md)
- [README.md](README.md)
- [tests/nurivoyage/stage3.py](tests/nurivoyage/stage3.py)
</details>

# Email Integration

Email Integration handles the synchronization, importation, and delivery of electronic mail within the CRM. It connects external mail servers via SMTP and IMAP protocols to automate record creation, facilitate communication history, and manage shared group mailboxes.

The system uses a dedicated importer for processing incoming messages, specialized templates for outbound branding, and a local development capture tool (Mailpit) to ensure safe testing. Administrators configure these integrations through the **Workspace → Email Accounts** and **Workspace → Outbound Email** sections. Sources: [README.md](README.md), [application/Espo/Core/Mail/Importer/DefaultImporter.php](application/Espo/Core/Mail/Importer/DefaultImporter.php), [application/Espo/Resources/i18n/en_US/Settings.json](application/Espo/Resources/i18n/en_US/Settings.json)

## Inbound Email Architecture

The inbound system fetches messages from external IMAP servers and converts them into internal `Email` entities. This process involves parsing headers, managing attachments, and applying filters to determine target folders or automated actions like Case creation.

### Default Importer Logic
The `DefaultImporter` class executes the primary logic for transforming a `Message` object into a stored CRM record. It performs several critical checks:
*  **Duplicate Detection**: Searches for existing records by `Message-ID` to prevent redundant imports.
*  **Filtering**: Matches messages against defined `EmailFilter` rules to skip specific items or move them to designated group folders.
*  **Parent Resolution**: Attempts to link the email to a parent record (e.g., Lead, Contact) based on reply-to headers or subject lines.
*  **Attachment Handling**: Parses inline and standard attachments, storing them via the system's file storage interface (e.g., MinIO or AWS S3).

Sources: [application/Espo/Core/Mail/Importer/DefaultImporter.php:73-207](application/Espo/Core/Mail/Importer/DefaultImporter.php#L73-L207), [README.md](README.md)

```mermaid
flowchart TD
    A[Remote IMAP Server] --> B[Message Fetcher]
    B --> C{DefaultImporter}
    C --> D{Duplicate Check}
    D -- Yes --> E[Update Existing Email]
    D -- No --> F[Process Filters]
    F -- Match Skip --> G[Discard]
    F -- No Match --> H[Parse Body/Attachments]
    H --> I[Find Parent Record]
    I --> J[Save Email Entity]
    J --> K[Schedule ACL Update Job]
```

The diagram shows the sequence from fetching a remote message to final storage and access control scheduling. Sources: [application/Espo/Core/Mail/Importer/DefaultImporter.php:87-175](application/Espo/Core/Mail/Importer/DefaultImporter.php#L87-L175), [application/Espo/Core/Mail/Importer/DefaultImporter.php:477-497](application/Espo/Core/Mail/Importer/DefaultImporter.php#L477-L497)

## Outbound Email and Templates

The system delivers outbound mail through an SMTP transport. For NuriVoyage, specific templates for Quotations, Invoices, and Purchase Orders provide branded HTML foundations with plain-text alternatives.

### Configuration Parameters
The outbound transport is defined in the system settings and can be overridden by specific group or personal accounts.

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `smtpServer` | String | The hostname of the SMTP provider (e.g., `mailpit` in local dev). |
| `smtpPort` | Integer | The port for SMTP communication (e.g., `1025`). |
| `smtpAuth` | Boolean | Whether the server requires authentication. |
| `outboundEmailIsShared` | Boolean | Allows multiple users to send mail using the system account. |
| `outboundEmailFromAddress` | Email | The default sender address for system notifications. |

Sources: [scripts/nurivoyage/bootstrap.php:36-40](scripts/nurivoyage/bootstrap.php#L36-L40), [application/Espo/Resources/i18n/en_US/Settings.json](application/Espo/Resources/i18n/en_US/Settings.json)

### Branded Templates
NuriVoyage uses three active `EmailTemplate` records created during bootstrap:
1.  **NuriVoyage — Quotation**
2.  **NuriVoyage — Invoice**
3.  **NuriVoyage — Purchase Order**

These templates use a 600px max-width HTML table structure and include royal-blue headers and gold accents. They support placeholders like `[[CUSTOMER_NAME]]` and `[[TOTAL]]` for manual or future automated population. Sources: [branding/email/README.md](branding/email/README.md), [scripts/nurivoyage/bootstrap.php:218-228](scripts/nurivoyage/bootstrap.php#L218-L228)

## Data Model and Security

The `InboundEmail` and `Email` entities define how mail data is represented in the database.

### Inbound Email Fields (Account Settings)
These fields define the connection and behavior for a specific mail account.
*  **host**: Remote server address.
*  **monitoredFolders**: Comma-separated list of IMAP folders to fetch.
*  **fetchSince**: Date limit for the initial synchronization.
*  **createCase**: Boolean to enable automatic Support Case generation.
*  **team**: Target team for assigned imported emails.

Sources: [application/Espo/Resources/i18n/en_US/InboundEmail.json](application/Espo/Resources/i18n/en_US/InboundEmail.json)

### Security and Access Control
Access to emails is governed by the user's role and the teams assigned to the email record. When a duplicate email is imported for a different user, the system runs a `ProcessNoteAcl` job to update permissions, ensuring the new recipient can view the conversation history associated with shared parent records. Sources: [application/Espo/Core/Mail/Importer/DefaultImporter.php:229-317](application/Espo/Core/Mail/Importer/DefaultImporter.php#L229-L317), [scripts/nurivoyage/bootstrap.php:100-140](scripts/nurivoyage/bootstrap.php#L100-L140)

```mermaid
sequenceDiagram
    participant Sys as System Scheduler
    participant Imp as DefaultImporter
    participant ACL as ProcessNoteAcl Job
    participant DB as Database

    Imp->>DB: Save Email Entity
    Imp->>Sys: Schedule ACL Job (5s delay)
    Note over ACL: Job Executes
    ACL->>DB: Fetch related Notes
    ACL->>DB: Update Note Users/Teams
    Note right of ACL: Grant access to new recipient
```

This diagram illustrates the asynchronous access control update performed after an email import. Sources: [application/Espo/Core/Mail/Importer/DefaultImporter.php:477-497](application/Espo/Core/Mail/Importer/DefaultImporter.php#L477-L497)

## Local Development and Testing

In the NuriVoyage development environment, email delivery is restricted to a local capture tool called Mailpit to prevent accidental external transmission.

*  **SMTP Guard**: The system validates that `SMTP_HOST` is set to `mailpit` and `SMTP_PORT` is `1025` during bootstrap.
*  **Mailpit UI**: Captured emails are viewable at `http://localhost:8025`.
*  **Integration Tests**: The `stage3.py` smoke test verifies that branded templates are correctly rendered and delivered to Mailpit with both HTML and plain-text MIME parts.

Sources: [README.md](README.md), [scripts/nurivoyage/bootstrap.php:17-19](scripts/nurivoyage/bootstrap.php#L17-L19), [tests/nurivoyage/stage3.py:84-111](tests/nurivoyage/stage3.py#L84-L111)

## Conclusion

Email Integration facilitates critical business workflows by bridging the CRM with external mail providers. Through a robust import logic that handles filtering and duplicate detection, and a template system that ensures consistent branding, the module provides a comprehensive communication foundation. The use of Mailpit in the local stack provides a safe environment for verifying these complex interactions before production deployment.
