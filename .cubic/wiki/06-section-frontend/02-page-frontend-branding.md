---
title: "Branding, Theming, and UI"
wiki_page_id: "page-frontend-branding"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [branding/README.md](branding/README.md)
- [AGENTS.md](AGENTS.md)
- [README.md](README.md)
- [branding/pdf/README.md](branding/pdf/README.md)
- [application/Espo/Core/Utils/ClientManager.php](application/Espo/Core/Utils/ClientManager.php)
- [client/custom/nurivoyage-head.js](client/custom/nurivoyage-head.js)
- [schema/metadata/app/client.json](schema/metadata/app/client.json)
- [tests/nurivoyage/stage3.py](tests/nurivoyage/stage3.py)
</details>

# Branding, Theming, and UI

The NuriVoyage branding system provides a custom visual identity for the travel management platform. It overrides the default EspoCRM interface using custom themes, metadata, and asset publication scripts without modifying the core application files. The system ensures a consistent experience across the web application, email templates, and PDF specifications.

Sources: [branding/README.md:1-5](branding/README.md#L1-L5), [README.md:214-219](README.md#L214-L219)

## Visual Identity and Palette

The NuriVoyage brand uses a specific color palette and set of visual assets. The primary interface uses a cyan canvas, royal blue navigation elements, and gold accents.

### Core Color Palette

| Element | Hex Code | Description |
| :--- | :--- | :--- |
| Web Page Canvas | **#C2F9FF** | Applied globally to all web page backgrounds. |
| Primary Nav/Links | **#123B7A** | Royal blue used for buttons, links, and navigation. |
| Text and Headings | **#0B1F3A** | Deep navy for body copy and titles. |
| Browser Theme Hint | **#C9A227** | Gold used for the `theme-color` meta tag and accents. |
| Decorative Accents | **#E7D59A** | Soft gold for icons and secondary accents. |
| Content Cards/Inputs| **#FFFFFF** | Pure white used for readability in cards and printed PDF paper. |

Sources: [branding/README.md:7-15](branding/README.md#L7-L15), [AGENTS.md:5-7](AGENTS.md#L5-L7)

### Asset Management
The branding system utilizes original supplied artwork for identity:
- **Logo**: `branding/logo/utnt-logo.png` (UTNT company logo).
- **Favicon**: `branding/favicon/plane.png` (Plane artwork).

The publication script `scripts/nurivoyage/publish-branding.py` copies these assets to `client/custom/branding` to make them accessible to the running application.

Sources: [branding/README.md:19-27](branding/README.md#L19-L27), [tests/nurivoyage/stage3.py:75-80](tests/nurivoyage/stage3.py#L75-L80)

## UI Architecture and Customization

The UI is customized through a NuriVoyage metadata theme that imports EspoCRM's "Light" CSS and overrides specific design tokens.

### Component Overrides
The system replaces standard views with custom subclasses located in `client/custom`:
- **LoginView**: Retains native authentication logic but uses a branded template.
- **NavbarView**: Adds identity labels and accessible navigation while retaining native ACL filtering.
- **Head Script**: `client/custom/nurivoyage-head.js` injects a version badge, sets the browser `theme-color`, and removes zoom restrictions in the viewport tag.

Sources: [branding/README.md:30-36](branding/README.md#L30-L36), [client/custom/nurivoyage-head.js:3-23](client/custom/nurivoyage-head.js#L3-L23)

### Client Rendering Flow
The `ClientManager` class handles the rendering of the main HTML page, including the injection of branded metadata and assets.

```mermaid
flowchart TD
    Start[Request Main Page] --> Metadata[Load app.client Metadata]
    Metadata --> Favicon[Get Favicon from app.client.favicon]
    Metadata --> CSS[Load cssList including custom themes]
    CSS --> JS[Load scriptList including nurivoyage-head.js]
    JS --> Render[ClientManager renders HTML]
    Render --> Browser[Browser applies #C2F9FF background]
    Browser --> ThemeColor[Apply #C9A227 gold theme hint]
```

The diagram shows how branding metadata and custom scripts are loaded by the `ClientManager` to produce the themed UI.
Sources: [application/Espo/Core/Utils/ClientManager.php:218-285](application/Espo/Core/Utils/ClientManager.php#L218-L285), [schema/metadata/app/client.json:67-73](schema/metadata/app/client.json#L67-L73)

## Branding Extensions

### Email and Document Templates
Branding is extended to communication channels via HTML and plain-text templates. These templates use the brand palette and placeholder variables for dynamic data.

- **Email**: Found in `branding/email/`, these templates use royal blue and gold accents.
- **PDF Foundation**: Located in `branding/pdf/`, these are A4 print-layout specifications for Quotations, Invoices, and Purchase Orders. They use white backgrounds for print readability.

Sources: [branding/README.md:19-21](branding/README.md#L19-L21), [branding/pdf/README.md:1-12](branding/pdf/README.md#L1-L12)

### Navigation Grouping
The UI navigation is organized into specific functional groups:
1. **Sales**
2. **Operations**
3. **Purchasing & Finance**
4. **Workspace**

These groups contain the 19 custom modules implemented for the travel platform, such as Customers (renamed from Accounts), Bookings, and Itineraries.

Sources: [tests/nurivoyage/stage3.py:84-90](tests/nurivoyage/stage3.py#L84-L90), [README.md:231-240](README.md#L231-L240)

## Technical Implementation Details

### Metadata Configuration
The frontend client configuration is governed by JSON schemas. The `favicon` and `cssList` properties are used to inject branding.

```json
{
    "favicon": "client/custom/branding/plane.png",
    "cssList": [
        "__APPEND__",
        "client/custom/css/nurivoyage.css"
    ]
}
```

Sources: [schema/metadata/app/client.json:67-75](schema/metadata/app/client.json#L67-L75), [tests/nurivoyage/stage3.py:68-73](tests/nurivoyage/stage3.py#L68-L73)

### Browser Hints and Accessibility
The system provides hints to the browser while maintaining accessibility standards:
- **Theme Color**: Injected via `<meta name="theme-color" content="#C9A227">`.
- **Contrast**: The palette maintains a minimum text contrast ratio of 4.5:1.
- **Viewport**: The custom head script removes `user-scalable=no` to allow browser zoom.
- **Identity**: A version badge (e.g., `v10.0.11.00`) is appended to the body for tracking.

Sources: [branding/README.md:14-16](branding/README.md#L14-L16), [client/custom/nurivoyage-head.js:18-23](client/custom/nurivoyage-head.js#L18-L23), [tests/nurivoyage/stage3.py:118-123](tests/nurivoyage/stage3.py#L118-L123)

## Summary

The Branding, Theming, and UI system transforms the standard EspoCRM interface into the NuriVoyage platform. By using a cyan and gold palette, custom metadata-driven views, and a dedicated publication workflow, the system achieves deep visual customization while remaining compatible with the core v10.0.11 distribution. All branding assets are tracked in the repository and published to the client directory during the bootstrap process.

Sources: [README.md:214-220](README.md#L214-L220), [branding/README.md:38-42](branding/README.md#L38-L42)
