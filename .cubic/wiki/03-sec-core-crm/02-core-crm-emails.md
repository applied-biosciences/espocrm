---
title: "Email Integration"
wiki_page_id: "core-crm-emails"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Entities/Email.php](application/Espo/Entities/Email.php)
- [application/Espo/Modules/Crm/Entities/MassEmail.php](application/Espo/Modules/Crm/Entities/MassEmail.php)
- [application/Espo/Entities/EmailAccount.php](application/Espo/Entities/EmailAccount.php)
- [application/Espo/Core/Mail/Importer/DefaultImporter.php](application/Espo/Core/Mail/Importer/DefaultImporter.php)
- [application/Espo/Resources/i18n/en_US/InboundEmail.json](application/Espo/Resources/i18n/en_US/InboundEmail.json)
- [application/Espo/Resources/i18n/en_US/Settings.json](application/Espo/Resources/i18n/en_US/Settings.json)

</details>

# Email Integration

Email Integration manages the synchronization, importation, and distribution of electronic mail within the system. It enables users to link personal or group email accounts via IMAP and SMTP, automates the association of emails with CRM records like Accounts or Leads, and handles mass email campaigns.

The system supports inbound processing through configurable filters, duplicate detection, and parent record discovery. Outbound capabilities include system-wide SMTP settings, shared group accounts, and template-based messaging.

Sources: [application/Espo/Core/Mail/Importer/DefaultImporter.php](application/Espo/Core/Mail/Importer/DefaultImporter.php), [application/Espo/Resources/i18n/en_US/Settings.json](application/Espo/Resources/i18n/en_US/Settings.json)

## Inbound Email Processing

The inbound system fetches messages from external mail servers and converts them into internal `Email` entities. This process involves parsing headers, handling attachments, and applying business logic for record linking.

### Default Importer Logic
The `DefaultImporter` class executes the core workflow for importing a `Message`. It performs the following steps:
1.  **Parsing**: Extracts subject, sender strings, and address lists.
2.  **Filtering**: Matches the email against `EmailFilter` rules to decide if the message should be skipped or moved to specific folders.
3.  **Duplicate Detection**: Searches for existing emails with the same `messageId` to prevent redundant records.
4.  **Parent Discovery**: Identifies related CRM entities (e.g., Opportunities, Cases) based on headers like `In-Reply-To`.
5.  **Persistence**: Saves the `Email` entity and associated `Attachment` records.

Sources: [application/Espo/Core/Mail/Importer/DefaultImporter.php:84-180](application/Espo/Core/Mail/Importer/DefaultImporter.php#L84-L180)

### Email Import Flow
The following diagram illustrates the sequence of actions when an email is received by the system.

```mermaid
flowchart TD
    Start[Receive Message] --> Parse[Parse Headers & Body]
    Parse --> Filter{Match Filters?}
    Filter -- Skip --> End[Discard]
    Filter -- Process --> Duplicate{Duplicate Exists?}
    Duplicate -- Yes --> Update[Update Existing Record]
    Duplicate -- No --> Parent[Find Parent Entity]
    Parent --> Save[Save Email Entity]
    Save --> Attach[Save Attachments]
    Update --> End
    Attach --> End
```

This flowchart describes the logic within the `DefaultImporter` to handle incoming messages.
Sources: [application/Espo/Core/Mail/Importer/DefaultImporter.php:84-180](application/Espo/Core/Mail/Importer/DefaultImporter.php#L84-L180)

## Email Entities and Data Structures

The system uses several specialized entities to manage email data and account configurations.

### Email Entity
The `Email` entity represents an individual message. Key fields include:
- `status`: Indicates if the email is a `Draft`, `Sending`, `Sent`, `Archived`, or `Failed`.
- `parent`: A polymorphic link to records like `Account`, `Lead`, or `Case`.
- `isHtml`: Boolean flag for content formatting.
- `messageId`: The unique identifier from the email header used for threading.

Sources: [application/Espo/Entities/Email.php](application/Espo/Entities/Email.php), [application/Espo/Core/Mail/Importer/DefaultImporter.php:127](application/Espo/Core/Mail/Importer/DefaultImporter.php#L127)

### Email Accounts
The system distinguishes between personal and group accounts.

| Field | Description | Source |
| :--- | :--- | :--- |
| `host` | IMAP/SMTP server address. | [EmailAccount.php](EmailAccount.php) |
| `port` | Connection port (default 143 for IMAP). | [EmailAccount.php](EmailAccount.php) |
| `useSmtp` | Enables outbound capabilities for the account. | [InboundEmail.json](InboundEmail.json) |
| `fetchSince` | Date from which the system starts importing historical emails. | [InboundEmail.json](InboundEmail.json) |
| `smtpIsShared` | Allows other users to send mail using this account's credentials. | [InboundEmail.json](InboundEmail.json) |

Sources: [application/Espo/Entities/EmailAccount.php](application/Espo/Entities/EmailAccount.php), [application/Espo/Resources/i18n/en_US/InboundEmail.json](application/Espo/Resources/i18n/en_US/InboundEmail.json)

## Outbound and Mass Email

Outbound integration supports both individual user correspondence and large-scale marketing campaigns.

### Mass Email Campaigns
The `MassEmail` entity manages bulk transmissions. It tracks the status of a campaign through states such as `Pending`, `In Process`, `Complete`, and `Failed`. It links to `EmailTemplate` for content and `TargetList` for recipient groups.

The system uses an `EmailQueueItem` structure to manage individual delivery attempts, tracking `attemptCount` and `sentAt` timestamps for every recipient in a mass email.

Sources: [application/Espo/Modules/Crm/Entities/MassEmail.php](application/Espo/Modules/Crm/Entities/MassEmail.php), [application/Espo/Resources/i18n/en_US/Settings.json](application/Espo/Resources/i18n/en_US/Settings.json)

### System Configuration
Global outbound settings are defined in the system configuration, including:
- `outboundEmailFromAddress`: The default system address.
- `smtpAuth`: Authentication requirement for the global SMTP server.
- `massEmailMaxPerHourCount`: Rate limiting for bulk mail to prevent server blacklisting.

Sources: [application/Espo/Resources/i18n/en_US/Settings.json](application/Espo/Resources/i18n/en_US/Settings.json)

## Email Account Relationships
The following diagram shows how email accounts relate to other system components.

```mermaid
erDiagram
    USER ||--o{ EMAIL_ACCOUNT : owns
    EMAIL_ACCOUNT ||--o{ EMAIL : imports
    INBOUND_EMAIL ||--o{ EMAIL : imports
    INBOUND_EMAIL ||--o{ EMAIL_FILTER : uses
    EMAIL ||--o{ ATTACHMENT : has
    MASS_EMAIL }|--|| EMAIL_TEMPLATE : uses
    MASS_EMAIL }|--o{ TARGET_LIST : targets
```

This diagram represents the entity relationships defined in the metadata and entity files.
Sources: [application/Espo/Entities/EmailAccount.php](application/Espo/Entities/EmailAccount.php), [application/Espo/Modules/Crm/Entities/MassEmail.php](application/Espo/Modules/Crm/Entities/MassEmail.php), [application/Espo/Core/Mail/Importer/DefaultImporter.php](application/Espo/Core/Mail/Importer/DefaultImporter.php)

## Conclusion
Email Integration provides a robust framework for handling both inbound and outbound communications. By utilizing the `DefaultImporter`, the system ensures that messages are correctly filtered, deduplicated, and linked to relevant CRM records. The support for both personal and shared accounts, combined with mass email capabilities and fine-grained SMTP/IMAP configurations, allows for seamless communication management within the project.
