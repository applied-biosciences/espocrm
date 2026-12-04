---
title: "REST API"
wiki_page_id: "backend-api"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Controllers/ApiIndex.php](application/Espo/Controllers/ApiIndex.php)
- [application/Espo/Tools/App/Api/GetAbout.php](application/Espo/Tools/App/Api/GetAbout.php)
- [application/Espo/Core/Api/Method.php](application/Espo/Core/Api/Method.php)
- [application/Espo/Core/Utils/ClientManager.php](application/Espo/Core/Utils/ClientManager.php)
- [tests/integration/Core/ApiClient.php](tests/integration/Core/ApiClient.php)
- [README.md](README.md)
</details>

# REST API

The EspoCRM REST API serves as the backend communication layer for the NuriVoyage platform. It provides a set of endpoints that allow the frontend single-page application (SPA) and external integrations to perform CRUD operations on business entities like customers, travellers, and bookings. The API is written in PHP and adheres to standard RESTful principles, utilizing HTTP methods for specific actions.

Sources: [README.md:144-147](README.md#L144-L147), [README.md:177-178](README.md#L177-L178)

## Architecture and Design

The API backend is built using the Slim framework and follows a controller-action pattern. The application exposes an `api/v1` base URL for standard requests. For portal-specific access, the path includes the portal ID.

### Core Components

*  **Controllers:** Classes such as `ApiIndex` handle incoming requests and coordinate the response. Sources: [application/Espo/Controllers/ApiIndex.php:32-35](application/Espo/Controllers/ApiIndex.php#L32-L35)
*  **Actions:** Individual classes implementing the `Action` interface, such as `GetAbout`, process specific business logic for a single endpoint. Sources: [application/Espo/Tools/App/Api/GetAbout.php:38-43](application/Espo/Tools/App/Api/GetAbout.php#L38-L43)
*  **Request/Response Wrappers:** Standardized objects manage input data and the outgoing body, headers, and status codes. Sources: [application/Espo/Core/Utils/ClientManager.php:127-135](application/Espo/Core/Utils/ClientManager.php#L127-L135)

### Data Flow

The following diagram illustrates the lifecycle of a typical API request from a client to the backend services.

```mermaid
sequenceDiagram
    participant Client as "API Client / SPA"
    participant Route as "Routing Engine (Slim)"
    participant Controller as "Controller / Action"
    participant Logic as "Core Logic / FileSystem"
    
    Client->>Route: HTTP Method /api/v1/{Action}
    Route->>Controller: Dispatch Request
    Controller->>Logic: Invoke Service/Reader
    Logic-->>Controller: Return Data
    Controller-->>Client: JSON Response (200/201)
```

Sources: [application/Espo/Core/Utils/ClientManager.php:57-65](application/Espo/Core/Utils/ClientManager.php#L57-L65), [tests/integration/Core/ApiClient.php:100-110](tests/integration/Core/ApiClient.php#L100-L110)

## HTTP Methods

The API utilizes standard HTTP verbs to define the action intended for a resource.

| Method | Usage |
| :--- | :--- |
| `GET` | Retrieve resource data or lists. |
| `POST` | Create a new resource. |
| `PUT` | Update an existing resource (full update). |
| `PATCH` | Partially update an existing resource. |
| `DELETE` | Remove a resource. |

Sources: [application/Espo/Core/Api/Method.php:33-44](application/Espo/Core/Api/Method.php#L33-L44), [tests/integration/Core/ApiClient.php:116-130](tests/integration/Core/ApiClient.php#L116-L130)

## Implementation Details

### Client-Side Communication
The `ApiClient` utility facilitates testing and integration by encapsulating cURL operations. It handles Basic Authentication using a username and password, sets the `Content-Type` to `application/json`, and parses headers for status reason reporting.

```php
// Example of request construction in ApiClient
curl_setopt($ch, CURLOPT_USERPWD, $this->userName.':'.$this->password);
curl_setopt($ch, CURLOPT_HTTPAUTH, CURLAUTH_BASIC);
if (isset($jsonData)) {
    curl_setopt($ch, CURLOPT_CUSTOMREQUEST, $method);
    curl_setopt($ch, CURLOPT_POSTFIELDS, $jsonData);
}
```

Sources: [tests/integration/Core/ApiClient.php:107-124](tests/integration/Core/ApiClient.php#L107-L124)

### Security Headers
The API enforces security through headers managed by the `ClientManager`. Key headers include:
*  `X-Content-Type-Options: nosniff`: Prevents MIME type sniffing.
*  `Content-Security-Policy`: Restricts script sources and frame ancestors using a unique `nonce`.
*  `Strict-Transport-Security`: Enforces HTTPS when the site URL begins with `https://`.

Sources: [application/Espo/Core/Utils/ClientManager.php:79-115](application/Espo/Core/Utils/ClientManager.php#L79-L115)

### Common Endpoints

| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/` | `GET` | Returns "EspoCRM REST API" string to verify API availability. |
| `App/about` | `GET` | Returns application version and "about" text from `texts/about.md`. |
| `Account` | `POST` | Creates a new Customer account record. |
| `NvTraveller` | `POST` | Creates a new Traveller record for NuriVoyage. |

Sources: [application/Espo/Controllers/ApiIndex.php:37-40](application/Espo/Controllers/ApiIndex.php#L37-L40), [application/Espo/Tools/App/Api/GetAbout.php:45-53](application/Espo/Tools/App/Api/GetAbout.php#L45-L53), [tests/nurivoyage/smoke.py:100-103](tests/nurivoyage/smoke.py#L100-L103)

## Conclusion

The EspoCRM REST API provides a robust, standardized interface for the NuriVoyage travel management platform. By leveraging the Slim framework and strict HTTP method adherence, it ensures that all business entities—from simple contacts to complex multi-city itineraries—remain accessible and manageable through secure, authenticated JSON exchanges.

Sources: [README.md:144-147](README.md#L144-L147), [tests/nurivoyage/smoke.py:195-215](tests/nurivoyage/smoke.py#L195-L215)
