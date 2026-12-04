---
title: "REST API and Routing"
wiki_page_id: "page-backend-api"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Controllers/ApiIndex.php](application/Espo/Controllers/ApiIndex.php)
- [schema/routes.json](schema/routes.json)
- [schema/metadata/app/api.json](schema/metadata/app/api.json)
- [install/core/config.php](install/core/config.php)
- [application/Espo/Core/Utils/ClientManager.php](application/Espo/Core/Utils/ClientManager.php)
- [composer.json](composer.json)
</details>

# REST API and Routing

EspoCRM provides a REST API backend written in PHP that serves as the communication layer for its Single-Page Application (SPA) frontend. The system uses a structured routing mechanism to map HTTP requests to specific controllers and actions, facilitating integration with external applications.

The API architecture follows a modular approach where routes are defined via JSON metadata, allowing for flexible endpoint management. The backend leverages the Slim framework to handle PSR-7 requests and responses, ensuring standardized web messaging.

Sources: [README.md](README.md), [composer.json:30-31](composer.json#L30-L31), [application/Espo/Core/Utils/ClientManager.php:57](application/Espo/Core/Utils/ClientManager.php#L57)

## Routing Architecture

Routing in EspoCRM is primarily driven by metadata configuration. The system differentiates between standard routes, which map to specific action classes or controllers, and specialized routes for portals or authentication.

### Route Definitions
API routes are defined in a structured format that specifies the path, HTTP method, and the corresponding backend handler.

```mermaid
flowchart TD
    Req[Incoming Request] --> Match{Route Matcher}
    Match -->|Method + Path| Auth[Authentication Check]
    Auth -->|Valid| Middleware[Route Middleware]
    Middleware -->|Process| Handler[Action/Controller]
    Handler --> Res[JSON Response]
```

The diagram above illustrates the logical flow from a client request to the final backend handler execution.

Routes utilize parameters prefixed with colons (e.g., `:id`) to parse dynamic values from the URI. These parameters are then passed to the designated controller or action class.

Sources: [schema/routes.json:11-82](schema/routes.json#L11-L82), [application/Espo/Controllers/ApiIndex.php:33-37](application/Espo/Controllers/ApiIndex.php#L33-L37)

### Route Properties
The following table describes the configuration properties available for route definitions:

| Property | Type | Description |
| :--- | :--- | :--- |
| `route` | string | The URI path (e.g., `/MyScope/:id/myAction`). |
| `method` | enum | HTTP methods: `get`, `post`, `put`, `delete`, `options`, `patch`. |
| `noAuth` | boolean | If true, the route does not require authentication. |
| `actionClassName` | string | Class implementing `Espo\Core\Api\Action` to handle the request. |
| `consumes` | array | Restricted media types (e.g., `application/json`). |
| `params` | object | Mapping for `controller` and `action` names. |

Sources: [schema/routes.json:15-77](schema/routes.json#L15-L77)

## Middleware and Interceptors

The API utilizes multiple layers of middleware to process requests before they reach the controller or after authentication is verified.

### Global and Route Middleware
Middleware is organized into specific lists within the application metadata:
*  **Global Middleware:** Applied to all API requests and processed before authentication.
*  **Route Middleware:** Applied to specific `{method}_{route}` combinations before authentication.
*  **Action/Controller Middleware:** Processed after authentication for specific actions or controllers.

```mermaid
graph TD
    A[Request Start] --> B[Global Middleware]
    B --> C[Route Middleware]
    C --> D{Authentication}
    D -->|Success| E[Action Middleware]
    E --> F[Controller Middleware]
    F --> G[Execute Action]
```

The flow shows the sequential execution of middleware based on the authentication state of the request.

Sources: [schema/metadata/app/api.json:9-62](schema/metadata/app/api.json#L9-L62)

## Webserver Configuration and URL Rewriting

For the REST API to function, the webserver must be configured to route requests through the API entry point (`/api/v1/index.php`).

### Nginx Configuration
Nginx requires specific rewrite rules to handle API, OAuth, and portal access endpoints.

```nginx
location /api/v1/ {
    if (!-e $request_filename){
        rewrite ^/api/v1/(.*)$ /api/v1/index.php last; break;
    }
}

location /oauth/ {
    if (!-e $request_filename){
        rewrite ^/oauth/(.*)$ /oauth/index.php last; break;
    }
}
```

Sources: [install/core/config.php:41-52](install/core/config.php#L41-L52)

### Apache Configuration
Apache requires the `mod_rewrite` module. The `RewriteBase` must be correctly set to the API path to ensure proper URI parsing.

Sources: [index.php:45-48](index.php#L45-L48), [install/core/config.php:33-35](install/core/config.php#L33-L35)

## Frontend Integration

The frontend client communicates with the API using a defined base URL, typically `api/v1`. The `ClientManager` class handles the rendering of the main HTML shell, injecting the necessary `apiUrl` and `basePath` for the SPA to initiate requests.

### Client-Side Request Parameters
The client utilizes a `router` component to parse options and parameters from the URL fragments.

| Parameter | Description |
| :--- | :--- |
| `apiUrl` | The base path for API requests (default: `api/v1`). |
| `ajaxTimeout` | The timeout limit for AJAX requests (default: 60000ms). |
| `cacheTimestamp` | Used for cache busting on API and asset requests. |

Sources: [application/Espo/Core/Utils/ClientManager.php:57-65, 237-240](application/Espo/Core/Utils/ClientManager.php#L57-L65), [frontend/test/spec/test.router.js:33-48](frontend/test/spec/test.router.js#L33-L48)

## Summary

The EspoCRM REST API and Routing system provides a robust framework for handling business logic requests. By combining JSON-based route metadata, multi-layered middleware, and standard PSR-7 messaging, the architecture maintains a clear separation between the URI structure and the backend execution logic. Accurate webserver rewriting remains critical for ensuring that requests are correctly dispatched to the PHP entry points.
