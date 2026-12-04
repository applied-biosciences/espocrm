---
title: "Single-Page Application (Frontend)"
wiki_page_id: "frontend-spa"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [html/main.html](html/main.html)
- [application/Espo/Core/Utils/ClientManager.php](application/Espo/Core/Utils/ClientManager.php)
- [client/src/views/fields/wysiwyg.ts](client/src/views/fields/wysiwyg.ts)
- [client/src/view-helper.js](client/src/view-helper.js)
- [schema/metadata/app/client.json](schema/metadata/app/client.json)
- [README.md](README.md)
- [Gruntfile.js](Gruntfile.js)
</details>

# Single-Page Application (Frontend)

The EspoCRM frontend is a Single-Page Application (SPA) built on a custom framework. It functions by loading a single HTML document and dynamically updating content via a REST API backend. The architecture utilizes nested views, service Dependency Injection (DI), and a metadata-driven approach where JSON schemas define application parameters.

Sources: [README.md:167-168](README.md#L167-L168), [README.md:200-203](README.md#L200-L203)

## Initialization and Bootstrapping

The frontend initializes from a primary HTML template that sets up the environment and executes the client application class.

### Entry Point
The application starts in `html/main.html`. A script block retrieves `loader-params` and instantiates the `App` class using configuration provided by the backend. This includes the API URL, cache timestamps, and internal module lists.

```mermaid
sequenceDiagram
    participant Browser as "Web Browser"
    participant PHP as "ClientManager (PHP)"
    participant App as "App Client (JS)"
    
    Browser->>PHP: Request index
    PHP-->>Browser: Return main.html with config
    Note over Browser: Browser loads scripts
    Browser->>App: new App(config)
    App->>App: run()
    App->>App: app.start()
```

Sources: [html/main.html:14-41](html/main.html#L14-L41), [application/Espo/Core/Utils/ClientManager.php:127-140](application/Espo/Core/Utils/ClientManager.php#L127-L140)

### Client Configuration Metadata
The application behavior is controlled by metadata defined in `schema/metadata/app/client.json`. This schema specifies the JavaScript files, CSS files, and icons included in the frontend.

| Property | Type | Description |
| :--- | :--- | :--- |
| `scriptList` | array | JS files to include on the HTML page. |
| `cssList` | array | CSS files to include on the HTML page. |
| `favicon` | string | URL for the SVG or PNG favicon. |
| `developerModeScriptList` | array | Additional JS files used only in [blocked: developer mode]. |

Sources: [schema/metadata/app/client.json:8-83](schema/metadata/app/client.json#L8-L83)

## View Architecture

The frontend framework relies on a hierarchy of views to render the user interface. Developers typically work with existing form and field view implementations.

### View Helpers and Rendering
The `ViewHelper` class provides utility methods for common frontend tasks, including HTML sanitization, Markdown transformation, and Handlebars helper registration.

*  **Sanitization**: Uses DOMPurify to clean HTML and prevent XSS, specifically forbidding attributes like `data-handler` and `data-action`.
*  **Markdown**: Converts Markdown text to HTML using the `marked` library.
*  **Handlebars**: Registers custom helpers such as `{{translate}}`, `{{button}}`, and `{{dropdownItem}}` to facilitate template rendering.

Sources: [client/src/view-helper.js:31-72](client/src/view-helper.js#L31-L72), [client/src/view-helper.js:460-475](client/src/view-helper.js#L460-L475)

### Complex Field Views: WYSIWYG
The `WysiwygFieldView` illustrates a complex view implementation. It manages a text area that can toggle between plain text and a rich-text editor (Summernote).

*  **Iframe Rendering**: To isolate styles and prevent script execution, the view renders detail content inside a sandboxed `<iframe>`.
*  **Sanitization Hooks**: It moderate-sanitizes HTML before display to ensure security while maintaining formatted content.
*  **Dynamic Logic**: The view observes the `isHtml` attribute on the model to enable or disable rich-text mode dynamically.

```mermaid
flowchart TD
    Start[Render WYSIWYG Field] --> ModeCheck{isEditMode?}
    ModeCheck -- No --> IframeView[Render in Sandboxed Iframe]
    ModeCheck -- Yes --> HtmlCheck{isHtml?}
    HtmlCheck -- Yes --> Summernote[Initialize Summernote Editor]
    HtmlCheck -- No --> Textarea[Display Standard Textarea]
    Summernote --> Sanitize[Sanitize HTML on Change]
```

Sources: [client/src/views/fields/wysiwyg.ts:246-265](client/src/views/fields/wysiwyg.ts#L246-L265), [client/src/views/fields/wysiwyg.ts:291-310](client/src/views/fields/wysiwyg.ts#L291-L310), [client/src/view-helper.js:712-720](client/src/view-helper.js#L712-L720)

## Frontend Build System

EspoCRM uses Grunt to manage the frontend build process, including transpilation, bundling, and asset minification.

### Build Tasks
The `Gruntfile.js` defines several critical tasks for preparing the client:

*  **`transpile`**: Processes source files into browser-compatible JavaScript.
*  **`bundle`**: Combines multiple JavaScript files and templates into a single `espo.js` bundle to reduce HTTP requests.
*  **`less`**: Compiles LESS files into CSS themes.
*  **`uglify`**: Minifies JavaScript bundles and libraries for production use.

Sources: [Gruntfile.js:450-462](Gruntfile.js#L450-L462), [Gruntfile.js:189-204](Gruntfile.js#L189-L204)

### Library Management
External libraries are managed via `frontend/libs.json` and processed by scripts like `js/scripts/prepare-lib.js`. These scripts copy libraries to the `client/lib` directory and strip source mapping URLs to prevent browser console errors in production.

Sources: [js/scripts/prepare-lib.js:46-60](js/scripts/prepare-lib.js#L46-L60), [js/scripts/prepare-lib-original.js:106-125](js/scripts/prepare-lib-original.js#L106-L125)

## Security and Governance

The frontend implements several security layers coordinated by the backend `ClientManager`.

### Content Security Policy (CSP)
The application generates a unique `nonce` for every request to authorize inline scripts. The `ClientManager` sets the `Content-Security-Policy` header, which defaults to restricting script sources to `'self'` and the provided nonce.

Sources: [application/Espo/Core/Utils/ClientManager.php:79-115](application/Espo/Core/Utils/ClientManager.php#L79-L115)

### Security Headers
The following headers are typically written by the `ClientManager`:
*  `X-Content-Type-Options: nosniff`
*  `Strict-Transport-Security` (when HTTPS is enabled)
*  `Content-Security-Policy` (including `frame-ancestors 'self'`)

Sources: [application/Espo/Core/Utils/ClientManager.php:86-124](application/Espo/Core/Utils/ClientManager.php#L86-L124)

## Summary

The EspoCRM frontend is a sophisticated Single-Page Application that prioritizes a minimalist UI and developer extensibility. By leveraging a custom view framework, metadata-driven configuration, and a robust Grunt-based build pipeline, it provides a fast and secure interface for business applications. The system ensures data integrity and security through strict HTML sanitization and server-side enforced Content Security Policies.
