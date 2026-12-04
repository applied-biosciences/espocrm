---
title: "Automated Smoke Tests and UAT"
wiki_page_id: "page-testing-qa"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [tests/nurivoyage/smoke.py](tests/nurivoyage/smoke.py)
- [tests/nurivoyage/stage3.py](tests/nurivoyage/stage3.py)
- [tests/nurivoyage/stage-3-browser.md](tests/nurivoyage/stage-3-browser.md)
- [README.md](README.md)
- [tests/nurivoyage/release_1001.py](tests/nurivoyage/release_1001.py)
- [scripts/nurivoyage/bootstrap.php](scripts/nurivoyage/bootstrap.php)
</details>

# Automated Smoke Tests and UAT

The NuriVoyage testing framework combines automated end-to-end smoke tests with manual Human User Acceptance Testing (UAT) to validate the integrity of the travel management platform. Automated tests execute synthetic localhost checks, including service health, API authentication, database persistence, and MinIO object storage. Human UAT provides the final layer of validation for branding, responsive UI, and complex travel workflows.

Automated smoke tests update a smoke report (e.g., `docs/testing/stage-2-smoke-test.md`) with evidence for every check. Human UAT is conducted via exact 20-step checklists that must be signed off before a Pull Request is merged.

Sources: [README.md:109-122](README.md#L109-L122), [tests/nurivoyage/smoke.py:84-100](tests/nurivoyage/smoke.py#L84-L100)

## Automated Testing Architecture

The automated suite is written in Python 3 using the standard library to interact with the Docker Compose stack. It executes API requests against the REST backend and validates the state of external services like MariaDB, MinIO, and Mailpit.

### Test Execution Flow

The following diagram illustrates the sequence of an automated smoke test run.

```mermaid
sequenceDiagram
    participant CLI as "Test Runner (Python)"
    participant CRM as "EspoCRM API"
    participant DB as "MariaDB"
    participant S3 as "MinIO Storage"
    participant Mail as "Mailpit"

    CLI->>CRM: GET /api/v1/App/user (Auth Check)
    CRM-->>CLI: 200 OK (User Data)
    CLI->>CRM: POST /api/v1/Account (Create Synthetic)
    CRM->>DB: INSERT INTO account
    CLI->>CRM: POST /api/v1/Attachment (Upload PNG)
    CRM->>S3: PutObject (Encrypted/Private)
    CLI->>CRM: POST /api/v1/Email (Send Test)
    CRM->>Mail: SMTP Delivery
    CLI->>Mail: GET /api/v1/messages (Verify Delivery)
```

The test runner uses local `.env` credentials for Basic Authorization and verifies that resources are created, persisted after restarts, and correctly restricted by role-based access control (RBAC).
Sources: [tests/nurivoyage/smoke.py:43-62](tests/nurivoyage/smoke.py#L43-L62), [tests/nurivoyage/smoke.py:108-144](tests/nurivoyage/smoke.py#L108-L144)

### Core Automated Checks

| Check Name | Purpose | Implementation Detail |
|---|---|---|
| Compose Startup | Ensures containers are running | `docker compose up -d` with 300s deadline |
| MariaDB Health | Validates DB connection | Executes `healthcheck.sh` inside `db` container |
| Record Persistence | Verifies data survives restart | Creates record, runs `compose down`, restarts, and re-fetches |
| MinIO Document Path | Validates S3 storage | Uploads PNG; verifies 403 for anonymous and 200 for Admin/Operations |
| WebSocket Handshake | Checks real-time sync | Performs HTTP 101 upgrade on port 8081 |
| Backup/Restore | Validates disaster recovery | Runs `scripts/local backup`, modifies data, then `scripts/local restore` |

Sources: [tests/nurivoyage/smoke.py:102-184](tests/nurivoyage/smoke.py#L102-L184)

## Role-Based Access Control (RBAC) Validation

Smoke tests rigorously enforce API boundaries between the seven defined roles. This ensures sensitive financial data remains invisible to unauthorized users.

*  **Financial Isolation:** Sales Agents and Operations are denied read/write access to `purchaseCost` fields in `NvBookingItem` and cannot access `NvPurchaseOrder` or `NvSupplierBill`.
*  **Commission Visibility:** Agents are restricted to viewing only their own records in `NvCommission`.
*  **Management Oversight:** The Management role is verified to have read access to all 19 custom modules.
*  **Immutable Audits:** `NvSecurityAudit` records are verified as read-only for all users, including Administrators.

Sources: [tests/nurivoyage/smoke.py:192-218](tests/nurivoyage/smoke.py#L192-L218), [scripts/nurivoyage/bootstrap.php:120-145](scripts/nurivoyage/bootstrap.php#L120-L145)

## Browser Automation and UI Verification

Stage 3 testing introduces browser-specific checks to validate responsive design and branding assets. While CLI tests check the availability of assets (CSS/PNG), browser automation focuses on the Document Object Model (DOM) and visual rendering.

### Viewport Specifications
Tests are executed across four specific viewports to ensure mobile and desktop compatibility:
*  1440×900 (Desktop)
*  1280×800 (Laptop)
*  768×1024 (Tablet)
*  390×844 (Mobile)

Sources: [tests/nurivoyage/stage-3-browser.md:5-7](tests/nurivoyage/stage-3-browser.md#L5-L7)

### Visual and Accessibility Checks
1.  **Canvas Color:** Validates that `body` computed background is `rgb(194, 249, 255)` (#C2F9FF).
2.  **Branding:** Verifies `theme-color` is `#C9A227` (Gold) and the UTNT logo is loaded.
3.  **Responsiveness:** Asserts `documentElement.scrollWidth` does not exceed `innerWidth` to prevent horizontal overflow.
4.  **Touch Targets:** Ensures login and navigation buttons are at least 44px high on mobile viewports.

Sources: [tests/nurivoyage/stage-3-browser.md:8-12](tests/nurivoyage/stage-3-browser.md#L8-L12), [tests/nurivoyage/stage3.py:89-94](tests/nurivoyage/stage3.py#L89-L94)

## Local Development Commands

The `scripts/local` utility provides shortcuts for executing different test suites.

```sh
scripts/local smoke               # Baseline Stage 2 integration tests
scripts/local smoke-stage3        # Branding, email, and asset checks
scripts/local smoke-stage4        # Focused enquiry and lead checks
scripts/local smoke-stage7        # Traveller-photo and itinerary checks
scripts/local smoke-release       # User, PDF, and SMTP integration checks
```

Sources: [README.md:46-51](README.md#L46-L51), [tests/nurivoyage/release_1001.py:1-10](tests/nurivoyage/release_1001.py#L1-L10)

## User Acceptance Testing (UAT) Procedures

Human UAT is a manual process that follows an exact checklist located in `docs/testing/`.

1.  **Environment Setup:** Ensure the local stack is running and healthy.
2.  **Auth Verification:** Log in with all seven role personas (Sales, Operations, Finance, etc.) using credentials from `.local/test-credentials.md`.
3.  **Workflow Execution:** Perform the 20-step checklist, which includes creating a Customer, linking a Traveller, generating a Quote, and verifying the PDF output.
4.  **Evidence Collection:** Capture screenshots of any UI anomalies or branding errors.
5.  **Sign-off:** The human tester must record the completion date and status in the UAT document.

Sources: [README.md:117-122](README.md#L117-L122), [tests/nurivoyage/stage-3-browser.md:23-26](tests/nurivoyage/stage-3-browser.md#L23-L26)

Automated smoke tests and UAT provide a comprehensive gatekeeping mechanism. While the automated suite catches regressions in API logic and service health, UAT ensures the visual and experiential requirements of the travel platform are met before deployment.
