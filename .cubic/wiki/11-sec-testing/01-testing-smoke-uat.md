---
title: "Quality Assurance and Testing"
wiki_page_id: "testing-smoke-uat"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [tests/nurivoyage/smoke.py](tests/nurivoyage/smoke.py)
- [tests/nurivoyage/stage-3-browser.md](tests/nurivoyage/stage-3-browser.md)
- [tests/nurivoyage/stage3.py](tests/nurivoyage/stage3.py)
- [tests/nurivoyage/release_1001.py](tests/nurivoyage/release_1001.py)
- [tests/integration/Core/BaseTestCase.php](tests/integration/Core/BaseTestCase.php)
- [frontend/test/spec/test.utils.js](frontend/test/spec/test.utils.js)
</details>

# Quality Assurance and Testing

Quality Assurance (QA) and Testing in the NuriVoyage project ensure the stability, security, and visual integrity of the local travel management platform. The system employs a multi-layered approach involving automated integration "smoke" tests, browser-based UI validation, and backend integration testing. This framework validates critical paths such as container health, API security boundaries, document storage persistence, and role-based access control (RBAC).

Automated tests run against a local development stack to verify that updates to the EspoCRM fork do not regress core travel-management features. These tests generate evidence reports in Markdown format, which serve as a prerequisite for manual Human User Acceptance Testing (UAT).
Sources: [README.md:124-131](README.md#L124-L131), [tests/nurivoyage/smoke.py:1-10](tests/nurivoyage/smoke.py#L1-L10)

## Automated Integration Testing (Smoke Tests)

The primary automated validation mechanism is the "smoke" test suite. These scripts execute a series of end-to-end checks against the local Docker environment to ensure that all services (MariaDB, MinIO, Mailpit, WebSocket) interact correctly.

### Smoke Test Architecture
The smoke test framework follows a sequential execution flow that includes environment setup, service health checks, and data persistence validation.

```mermaid
flowchart TD
    Start[scripts/local smoke] --> Up[Docker Compose Up]
    Up --> Health[Health Check: 300s Deadline]
    Health --> API_Auth[Admin/Role API Login]
    API_Auth --> CRUD[Create Customer/Contact]
    CRUD --> Storage[MinIO Upload/Download]
    Storage --> Email[Espo to Mailpit Check]
    Email --> Backup[scripts/local backup]
    Backup --> Destructive[Delete/Change Records]
    Destructive --> Restore[scripts/local restore]
    Restore --> Verification[Verify Data Integrity]
    Verification --> Report[Generate smoke-test.md]
```

The flow ensures that data survives restarts and that the backup/restore mechanism works as expected.
Sources: [tests/nurivoyage/smoke.py:18-144](tests/nurivoyage/smoke.py#L18-L144), [README.md:124-129](README.md#L124-L129)

### Key Validation Modules
The smoke test suite is categorized into specific stages that target different functional areas of the NuriVoyage platform.

| Test Command | Scope of Validation |
| :--- | :--- |
| `scripts/local smoke` | Base system health, API auth, MariaDB, MinIO, Mailpit, and Backup/Restore. |
| `scripts/local smoke-stage3` | Brand identity, CSS/JS assets, navigation labels, and email templates. |
| `scripts/local smoke-stage4` | Enquiry lifecycle fields (source, budget, lost reason). |
| `scripts/local smoke-stage5` | Traveller passport fields and travel document verification metadata. |
| `scripts/local smoke-stage6` | Quote lifecycle (Draft -> Sent -> Accepted) and version markers. |
| `scripts/local smoke-release` | Administrator user creation, PDF generation, and SMTP/IMAP links. |

Sources: [README.md:54-61](README.md#L54-L61), [tests/nurivoyage/stage3.py:48-120](tests/nurivoyage/stage3.py#L48-L120), [tests/nurivoyage/release_1001.py:65-95](tests/nurivoyage/release_1001.py#L65-L95)

## Role and Security Boundary Testing

The system enforces strict API boundaries across seven distinct roles. Automated tests verify that users cannot access or modify data outside their permitted scope, particularly concerning financial data like purchase costs and commissions.

```mermaid
sequenceDiagram
    participant S as Sales Agent
    participant O as Operations
    participant A as API Server
    participant DB as MariaDB

    S->>A: POST /api/v1/NvCommission (Self)
    A->>DB: Save Record
    A-->>S: 201 Created

    S->>A: GET /api/v1/NvCommission (Other Agent)
    A-->>S: 403 Forbidden / 404 Not Found

    O->>A: PUT /api/v1/Account/123 (Change Name)
    A-->>O: 403 Forbidden
```

Operations roles have read-only access to Customers/Contacts, while Sales agents are restricted to viewing only their own commissions.
Sources: [tests/nurivoyage/smoke.py:146-175](tests/nurivoyage/smoke.py#L146-L175), [scripts/nurivoyage/bootstrap.php:115-135](scripts/nurivoyage/bootstrap.php#L115-L135)

## Browser and UI Validation

Browser-based testing focuses on the responsive design and visual identity requirements of Stage 3 branding. These tests are separate from API checks and verify the DOM state across multiple viewports.

### Viewport and Branding Requirements
The platform must adhere to specific color palettes and layout behaviors:
*  **Canvas Color**: #C2F9FF (Cyan)
*  **Browser Theme**: #C9A227 (Gold)
*  **Responsive Breakpoints**: 1440×900, 1280×800, 768×1024, and 390×844.
*  **Accessibility**: Login buttons must be at least 44px high and have descriptive labels.

### Browser Testing Procedure
1.  Set the browser viewport to a target resolution.
2.  Assert the `body` background color and the presence of the company logo.
3.  Log in as various roles to verify that navigation links (Sales vs. Finance) appear correctly.
4.  Verify that table horizontal scrolling remains contained within the list container on mobile devices.
5.  Capture screenshots and DOM measurements for the evidence JSON.

Sources: [tests/nurivoyage/stage-3-browser.md:5-20](tests/nurivoyage/stage-3-browser.md#L5-L20), [tests/nurivoyage/stage3.py:122-135](tests/nurivoyage/stage3.py#L122-L135)

## Backend and Frontend Unit Testing

The core EspoCRM distribution includes comprehensive PHP and JavaScript testing suites.

### Integration Testing (PHP)
The `BaseTestCase` class provides the foundation for backend integration tests. It handles application creation, database transaction management, and request simulation.
*  **Transaction Management**: Tests run within a transaction that is rolled back on `tearDown` to maintain database cleanliness.
*  **Application Rebuild**: Metadata and cache are cleared and rebuilt during `setUp` to ensure tests run against the latest configuration.

Sources: [tests/integration/Core/BaseTestCase.php:80-120](tests/integration/Core/BaseTestCase.php#L80-L120), [tests/integration/Core/BaseTestCase.php:218-228](tests/integration/Core/BaseTestCase.php#L218-L228)

### Frontend Utility Testing (JS)
The project uses Jasmine to test frontend utility functions and ACL logic.
*  **Access Checks**: `Utils.checkAccessDataList` validates if a user (Admin, Portal, or Regular) has rights to specific scopes or actions.
*  **Model Logic**: `test.model.js` verifies that Backbone models correctly handle attribute setting, validation, and RESTful sync (POST/PUT/DELETE).

Sources: [frontend/test/spec/test.utils.js:46-100](frontend/test/spec/test.utils.js#L46-L100), [frontend/test/spec/test.model.js:145-185](frontend/test/spec/test.model.js#L145-L185)

## Storage and Email Persistence

Testing ensures that sensitive travel documents and system emails are handled correctly in a local environment.

*  **MinIO Storage**: Tests verify that files uploaded to `NvTravelDocument` are stored in MinIO and are NOT publicly readable (HTTP 403 for anonymous requests).
*  **Mailpit SMTP**: All outbound emails are intercepted by Mailpit. Testing verifies that emails sent from EspoCRM reach the local sink at `http://localhost:8025`.
*  **Object Deletion**: Deleting an `Attachment` record in the CRM must trigger a corresponding deletion of the object in the MinIO bucket.

Sources: [tests/nurivoyage/smoke.py:84-110](tests/nurivoyage/smoke.py#L84-L110), [tests/nurivoyage/smoke.py:133-144](tests/nurivoyage/smoke.py#L133-L144), [README.md:40-45](README.md#L40-L45)

## Conclusion

The Quality Assurance framework for NuriVoyage combines automated infrastructure checks with granular role-based security validation. By requiring successful "smoke" test evidence before manual UAT, the project maintains high confidence in the stability of its travel-specific customizations. The use of synthetic data and local service captures (MinIO/Mailpit) allows for full end-to-end testing without risking production data or external communications.
