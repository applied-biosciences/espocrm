---
title: "Branding and Theming"
wiki_page_id: "frontend-branding"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [branding/README.md](branding/README.md)
- [branding/pdf/README.md](branding/pdf/README.md)
- [scripts/nurivoyage/bootstrap.php](scripts/nurivoyage/bootstrap.php)
- [application/Espo/Core/Utils/ClientManager.php](application/Espo/Core/Utils/ClientManager.php)
- [client/custom/nurivoyage-head.js](client/custom/nurivoyage-head.js)
- [tests/nurivoyage/stage3.py](tests/nurivoyage/stage3.py)
- [branding/pdf/invoice.html](branding/pdf/invoice.html)
</details>

# Branding and Theming

Branding and Theming in the NuriVoyage platform implements a custom visual identity for Nuri's Travel on top of the EspoCRM framework. The system replaces default styling with a specific color palette, custom logos, and branded document layouts while preserving native authentication logic and ACL filtering. This implementation relies on the `custom/Espo/Custom` and `client/custom` directories to ensure core files remain unedited.

Sources: [branding/README.md:1-5](branding/README.md#L1-L5), [AGENTS.md:7-9](AGENTS.md#L7-L9), [README.md:162-167](README.md#L162-L167)

## Visual Identity and Palette

The platform uses a specific color palette to maintain brand consistency across the web interface and printed documents. The primary theme overrides standard EspoCRM tokens with brand-specific hex codes.

### Primary Color Palette

| Element | Hex Code | Description |
| :--- | :--- | :--- |
| Web Page Canvas | #C2F9FF | Overrides the default task suggestions for all page backgrounds. |
| Navigation & Buttons | #123B7A | Royal blue used for primary controls, links, and buttons. |
| Text & Headings | #0B1F3A | Deep navy used for body text and headers. |
| Accents | #C9A227 | Gold used for browser theme hints and border accents. |
| Decorative Accents | #E7D59A | Soft gold used for specific icon or decorative elements. |
| Cards & Inputs | #FFFFFF | White used for content containers and form inputs to ensure readability. |

Sources: [branding/README.md:7-14](branding/README.md#L7-L14), [AGENTS.md:5-5](AGENTS.md#L5), [tests/nurivoyage/stage3.py:91-95](tests/nurivoyage/stage3.py#L91-L95)

### Interface Components
The theme modifies specific UI components while maintaining accessibility standards:
- **Navigation:** Active items feature a navy surface with a gold edge.
- **Favicon:** Uses a specific `plane.png` asset byte-for-byte.
- **Logo:** Uses the unchanged `utnt-logo.png` company logo.
- **Browser Hint:** The `meta[name=theme-color]` tag is set to gold (#C9A227).

Sources: [branding/README.md:16-24](branding/README.md#L16-L24), [client/custom/nurivoyage-head.js:13-20](client/custom/nurivoyage-head.js#L13-L20)

## Architecture and Asset Publication

The branding system follows a decoupled architecture where source assets are stored in the `branding/` directory and published to the application's web-accessible paths via automation scripts.

### Asset Flow Diagram

The following diagram illustrates how branding assets move from source to the running application.

```mermaid
flowchart TD
    Source[branding/ Directory] --> Script[publish-branding.py]
    Script --> ClientBranding[client/custom/branding/]
    Script --> ClientPDF[client/custom/branding/pdf/]
    Script --> EmailTemplates[Email Templates]
    
    Bootstrap[scripts/local bootstrap] --> Config[app.client Metadata]
    Config --> CRM[Running EspoCRM Instance]
    
    ClientBranding --> CRM
    ClientPDF --> CRM
```

The `scripts/nurivoyage/publish-branding.py` script manages the synchronization of logo, favicon, and PDF layouts to the `client/custom/branding` directory.

Sources: [branding/README.md:26-31](branding/README.md#L26-L31)

### Theme Configuration
The system applies branding through `application/Espo/Core/Utils/ClientManager.php`, which handles the rendering of the main HTML page and injection of custom assets.

- **Theme Selection:** Set to `NuriVoyage` in system settings.
- **Metadata Overrides:** The `app.client` metadata specifies the `favicon`, `logoSrc`, and `cssList`.
- **Viewport Adjustments:** A custom head script (`nurivoyage-head.js`) removes browser zoom restrictions found in upstream templates by setting `viewport` content to `width=device-width, initial-scale=1`.

Sources: [scripts/nurivoyage/bootstrap.php:23-35](scripts/nurivoyage/bootstrap.php#L23-L35), [application/Espo/Core/Utils/ClientManager.php:230-245](application/Espo/Core/Utils/ClientManager.php#L230-L245), [client/custom/nurivoyage-head.js:21-26](client/custom/nurivoyage-head.js#L21-L26)

## Document Branding (PDF and Email)

Branding extends to outgoing communications through HTML-based templates for emails and PDF design specifications.

### PDF Layout Foundation
Stage 3 provides design specifications for A4 print layouts. These are static HTML previews used as inputs for future template adapters.
- **Files:** `quotation.html`, `invoice.html`, and `purchase-order.html`.
- **Styling:** Uses royal-blue headings, gold rules, and deep-navy text.
- **Print Logic:** Print CSS forces a white background even if the browser preview canvas is cyan.

Sources: [branding/pdf/README.md:1-12](branding/pdf/README.md#L1-L12), [branding/pdf/invoice.html:1-5](branding/pdf/invoice.html#L1-L5)

### Email Integration
Email branding uses HTML and plain-text templates that mirror the web palette.
- **Automation:** `scripts/nurivoyage/bootstrap.php` creates three default `EmailTemplate` records (Quotation, Invoice, Purchase Order).
- **Security:** Smoke tests ensure that HTML email bodies only contain approved `APP_URL` sources and do not point to external untrusted assets.

Sources: [scripts/nurivoyage/bootstrap.php:143-152](scripts/nurivoyage/bootstrap.php#L143-L152), [tests/nurivoyage/stage3.py:75-80](tests/nurivoyage/stage3.py#L75-L80)

## Implementation Controls

Branding is enforced and verified through automated bootstrap and smoke tests.

### Configuration Parameters

| Parameter | Value | Description |
| :--- | :--- | :--- |
| `theme` | `NuriVoyage` | Primary application theme. |
| `userThemesDisabled` | `true` | Prevents users from overriding the brand theme. |
| `loginView` | `custom:views/nurivoyage/login` | Uses a branded login interface. |
| `logoSrc` | `client/custom/branding/utnt-logo.png` | Path to the branded logo. |
| `theme-color` | `#C9A227` | Gold browser chrome hint. |

Sources: [scripts/nurivoyage/bootstrap.php:24-30](scripts/nurivoyage/bootstrap.php#L24-L30), [client/custom/nurivoyage-head.js:20-20](client/custom/nurivoyage-head.js#L20)

### Verification Procedures
The `scripts/local smoke-stage3` command runs integration checks to ensure brand persistence:
1.  **Identity Check:** Validates that `applicationName` is "NuriVoyage" and `companyName` is "Nuri's Travel".
2.  **Asset Check:** Confirms all custom PNGs, CSS, and JS files return HTTP 200 and match source byte-for-byte.
3.  **Contrast Check:** Ensures text contrast ratios meet at least a 4.5:1 ratio for accessibility (e.g., #0B1F3A on #C2F9FF).

Sources: [tests/nurivoyage/stage3.py:46-55](tests/nurivoyage/stage3.py#L46-L55), [tests/nurivoyage/stage3.py:57-64](tests/nurivoyage/stage3.py#L57-L64), [tests/nurivoyage/stage3.py:100-106](tests/nurivoyage/stage3.py#L100-L106)

The Branding and Theming module successfully white-labels the EspoCRM instance into the NuriVoyage platform, ensuring a unified visual experience across web and document interfaces while strictly adhering to non-destructive customization rules.
