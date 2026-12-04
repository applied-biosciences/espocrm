---
title: "Single-Page Application (SPA) Framework"
wiki_page_id: "page-frontend-spa"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [html/main.html](html/main.html)
- [client/src/app.js](client/src/app.js)
- [Gruntfile.js](Gruntfile.js)
- [application/Espo/Core/Utils/ClientManager.php](application/Espo/Core/Utils/ClientManager.php)
- [schema/metadata/app/client.json](schema/metadata/app/client.json)
- [README.md](README.md)
- [client/src/view-helper.js](client/src/view-helper.js)
</details>

# Single-Page Application (SPA) Framework

The EspoCRM frontend operates as a custom Single-Page Application (SPA) framework. It uses a REST API backend written in PHP and a JavaScript/TypeScript frontend that utilizes nested views and service Dependency Injection (DI). The framework is built on top of libraries such as Backbone.js and Bullbone to manage models, collections, and views.

Sources: [README.md:183-185](README.md#L183-L185), [README.md:213-214](README.md#L213-L214), [client/src/app.js:50-80](client/src/app.js#L50-L80)

## Core Architecture and Bootstrapping

The application lifecycle begins with the server-side rendering of a base HTML template. The `ClientManager` PHP class processes the `html/main.html` file, injecting configuration parameters, script lists, and security nonces. Once the browser loads the page, it initializes the JavaScript `App` class.

### Application Initialization Flow

The initialization process handles cache setup, service registration, and metadata loading. The following diagram illustrates the sequence from the initial page load to the application start.

```mermaid
sequenceDiagram
    participant Browser
    participant App as "App Class (JS)"
    participant Server as "REST API (PHP)"
    participant Cache as "Browser Cache"

    Browser->>App: new App(options)
    activate App
    App->>Cache: initCache(options)
    App->>App: init(options)
    Note over App: Register Services (DI)
    App->>Server: requestUserData()
    Server-->>App: User, Prefs, Settings, ACL
    App->>App: onAuth()
    App->>Server: loadMetadata()
    Server-->>App: Metadata JSON
    App->>Browser: render masterView
    deactivate App
```

The `App` class serves as the central orchestrator, managing instances of `Metadata`, `Language`, `Settings`, `User`, and `AclManager`. It utilizes a dependency injection container to make these services available throughout the framework.

Sources: [html/main.html:15-45](html/main.html#L15-L45), [client/src/app.js:84-118](client/src/app.js#L84-L118), [application/Espo/Core/Utils/ClientManager.php:127-210](application/Espo/Core/Utils/ClientManager.php#L127-L210), [client/src/app.js:223-268](client/src/app.js#L223-L268)

## Component and View System

The framework uses a hierarchical view system managed by the `ViewFactory`. Views are typically defined in the `client/src/views` directory. The `ViewHelper` class provides utility methods for template rendering, Markdown processing, and DOM sanitization.

### View Factory and Loading

The `ViewFactory` handles the creation and management of view instances. It uses a `viewLoader` to dynamically require JavaScript modules based on their class names.

| Component | Responsibility | Source |
| :--- | :--- | :--- |
| `ViewFactory` | Instantiates views and manages pre-compiled templates. | [client/src/app.js:632-668](client/src/app.js#L632-L668) |
| `ViewHelper` | Provides logic for Handlebars helpers, Markdown, and sanitization. | [client/src/view-helper.js:35-50](client/src/view-helper.js#L35-L50) |
| `LayoutManager` | Manages the metadata-driven layout configurations for different entities. | [client/src/app.js:564-565](client/src/app.js#L564-L565) |
| `DOMPurify` | Sanitizes HTML to prevent XSS attacks during rendering. | [client/src/view-helper.js:93-125](client/src/view-helper.js#L93-L125) |

Sources: [client/src/app.js:563-600](client/src/app.js#L563-L600), [client/src/view-helper.js:35-150](client/src/view-helper.js#L35-L150)

### Rendering Pipeline

The framework utilizes Handlebars for templating. Templates are bundled during the build process to minimize network requests.

```mermaid
flowchart TD
    A[Controller Action] --> B[Create View]
    B --> C[ViewFactory.create]
    C --> D{Template Cached?}
    D -- Yes --> E[Get from Espo.preCompiledTemplates]
    D -- No --> F[Fetch via Resource Loader]
    E --> G[Apply Data to Template]
    F --> G
    G --> H[DOM Injection]
    H --> I[Execute setupHandlers]
```

Sources: [client/src/app.js:664-675](client/src/app.js#L664-L675), [client/src/view-helper.js:775-812](client/src/view-helper.js#L775-L812), [Gruntfile.js:296-305](Gruntfile.js#L296-L305)

## Build and Asset Management

The project uses `Grunt` and `npm` to manage the frontend build pipeline. This includes transpiling TypeScript/JavaScript, compiling LESS to CSS, and bundling templates and libraries.

### Build Tasks Summary

Key build operations are defined in `Gruntfile.js` and `package.json`:

*  **Internal Build:** Compiles CSS, transpiles code, and bundles libraries (`grunt internal`).
*  **Template Bundling:** Aggregates `.tpl` files into a single bundle to reduce HTTP requests (`grunt bundle-templates`).
*  **Library Preparation:** Strips source maps and adds AMD wrappers to third-party libraries (`node js/scripts/prepare-lib.js`).
*  **Minification:** Uses `UglifyJS` and `cssmin` for production asset optimization.

Sources: [Gruntfile.js:476-488](Gruntfile.js#L476-L488), [package.json:11-18](package.json#L11-L18), [js/scripts/prepare-lib.js:58-65](js/scripts/prepare-lib.js#L58-L65)

### Frontend Metadata Configuration

Frontend behavior is controlled via JSON metadata. The `schema/metadata/app/client.json` file defines the structure for including assets:

| Property | Type | Description |
| :--- | :--- | :--- |
| `scriptList` | array | Core JS files included on the main HTML page. |
| `cssList` | array | CSS files included on the main HTML page. |
| `favicon` | string | Path to the application favicon (SVG or PNG). |
| `linkList` | array | Link tags for preloading or external resources. |

Sources: [schema/metadata/app/client.json:7-63](schema/metadata/app/client.json#L7-L63)

## Routing and Action Handling

Navigation within the SPA is managed by the `Router` class, which extends Backbone's routing capabilities.

1.  **Route Detection:** The `Router` listens for URL hash changes based on definitions in `app.clientRoutes` metadata.
2.  **Controller Dispatch:** When a route matches, the `App` class determines the appropriate controller via `getController`.
3.  **Action Execution:** The controller's `doAction` method is invoked, which typically updates the `masterView`.

Sources: [client/src/app.js:446-478](client/src/app.js#L446-L478), [client/src/app.js:490-530](client/src/app.js#L490-L530)

## Security and Communication

The framework implements several layers of security for client-server communication:

*  **Content Security Policy (CSP):** The backend generates nonces for scripts to prevent unauthorized execution.
*  **Authentication:** The `App` class manages authentication tokens, storing them in `Storage` (LocalStorage) and setting `auth-token` cookies.
*  **Ajax Wrapper:** A custom `Ajax` utility automatically attaches authorization headers (`Authorization`, `Espo-Authorization`) to every request.
*  **WebSocket Integration:** The `WebSocketManager` enables real-time updates for parameters and notifications.

Sources: [application/Espo/Core/Utils/ClientManager.php:79-111](application/Espo/Core/Utils/ClientManager.php#L79-L111), [client/src/app.js:930-945](client/src/app.js#L930-L945), [client/src/app.js:1044-1055](client/src/app.js#L1044-L1055)

## Summary

The SPA framework provides a metadata-driven environment where developers primarily interact with views and controllers. By utilizing a centralized `App` instance for service management and a sophisticated build pipeline for asset optimization, the framework ensures a responsive and secure user interface integrated with a robust PHP REST API.

Sources: [README.md:213-218](README.md#L213-L218), [client/src/app.js:50-100](client/src/app.js#L50-L100)
