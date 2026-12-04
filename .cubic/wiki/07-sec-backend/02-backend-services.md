---
title: "Services and Dependency Injection"
wiki_page_id: "backend-services"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Core/Application.php](application/Espo/Core/Application.php)
- [application/Espo/Classes/AppInfo/Container.php](application/Espo/Classes/AppInfo/Container.php)
- [application/Espo/Tools/EntityManager/EntityManager.php](application/Espo/Tools/EntityManager/EntityManager.php)
- [application/Espo/Core/Utils/ClientManager.php](application/Espo/Core/Utils/ClientManager.php)
- [tests/integration/Core/BaseTestCase.php](tests/integration/Core/BaseTestCase.php)
- [install/core/Installer.php](install/core/Installer.php)
</details>

# Services and Dependency Injection

Services and Dependency Injection (DI) form the core architectural foundation of the application. The system manages object lifecycles and dependencies through a central container, ensuring that components receive their required collaborators without manual instantiation. This approach supports SOLID principles, static typing, and high testability across the backend PHP API and the frontend single-page application.

The central `Container` stores service definitions and manages their instantiation. The `Application` class acts as the entry point, initializing this container and providing access to core services such as `Metadata`, `Config`, and the `InjectableFactory`.

Sources: [README.md](README.md), [application/Espo/Core/Application.php:40-62](application/Espo/Core/Application.php#L40-L62)

## Application Container and Bootstrapping

The bootstrapping process begins with the `Application` class, which initializes the `Container` using a `ContainerBuilder`. During initialization, the application sets the default timezone to UTC and registers autoloaders.

### Initialization Flow

The following diagram illustrates how the application initializes the service container and preloads essential services.

```mermaid
flowchart TD
    Start[New Application] --> InitContainer[Init ContainerBuilder]
    InitContainer --> BuildContainer[Build Container Instance]
    BuildContainer --> RegisterAutoload[Register Autoloaders]
    RegisterAutoload --> PreloadServices[Preload Services]
    PreloadServices --> AppReady[Application Ready]
    
    subgraph Preload Logic
    PreloadServices --> GetMeta[Get app/containerServices metadata]
    GetMeta --> CheckPreload{is preload true?}
    CheckPreload -- Yes --> Instantiate[Container Instantiates Service]
    end
```

Sources: [application/Espo/Core/Application.php:48-60](application/Espo/Core/Application.php#L48-L60), [application/Espo/Core/Application.php:123-132](application/Espo/Core/Application.php#L123-L132)

### Preloaded Services
The application automatically instantiates services marked with the `preload` parameter in the `app/containerServices` metadata. This ensures that critical infrastructure components are available immediately upon application start.

Sources: [application/Espo/Core/Application.php:123-132](application/Espo/Core/Application.php#L123-L132)

## Core Service Components

The container manages a variety of system services. These are categorized into internal loaders and metadata-defined services.

| Service Category | Description | Source Reference |
| :--- | :--- | :--- |
| **InjectableFactory** | Creates objects with automated dependency resolution. | [application/Espo/Core/Application.php:97](application/Espo/Core/Application.php#L97) |
| **Metadata** | Manages application definitions, entity structures, and layouts. | [application/Espo/Tools/EntityManager/EntityManager.php:84](application/Espo/Tools/EntityManager/EntityManager.php#L84) |
| **Config** | Provides access to system and application configuration parameters. | [application/Espo/Core/Application.php:115](application/Espo/Core/Application.php#L115) |
| **FileManager** | Handles file system operations and permission mapping. | [install/core/Installer.php:127](install/core/Installer.php#L127) |
| **DataManager** | Orchestrates cache clearing and system rebuilds. | [application/Espo/Tools/EntityManager/EntityManager.php:90](application/Espo/Tools/EntityManager/EntityManager.php#L90) |

### Service Discovery
The `AppInfo\Container` class provides tools to inspect registered services. It identifies services from `application/Espo/Core/Loaders` and `custom/Espo/Custom/Core/Loaders`.

Sources: [application/Espo/Classes/AppInfo/Container.php:45-68](application/Espo/Classes/AppInfo/Container.php#L45-L68)

## Injectable Factory and Hooks

The `InjectableFactory` is the primary mechanism for creating objects that require dependency injection. It is used extensively to instantiate "Hooks" during entity management operations.

### Entity Manager Hook Execution
When the `EntityManager` performs operations (create, update, delete), it retrieves hook class names from metadata and uses the `InjectableFactory` to instantiate them.

```mermaid
sequenceDiagram
    participant EM as EntityManager
    participant Meta as Metadata
    participant Factory as InjectableFactory
    participant Hook as Service Hook

    EM->>Meta: Get updateHookClassNameList
    Meta-->>EM: Array of class strings
    loop for each class
        EM->>Factory: create(className)
        Factory->>Hook: __construct(Dependencies)
        Factory-->>EM: Hook Instance
        EM->>Hook: process(params, previousParams)
    end
```

Sources: [application/Espo/Tools/EntityManager/EntityManager.php:452-468](application/Espo/Tools/EntityManager/EntityManager.php#L452-L468), [application/Espo/Tools/EntityManager/EntityManager.php:91](application/Espo/Tools/EntityManager/EntityManager.php#L91)

## Dependency Injection in Testing

The integration test suite utilizes the container to provide a clean state for every test case. The `BaseTestCase` allows for manual binding overrides, enabling developers to mock or replace services for specific scenarios.

*  **Service Access:** Tests access services via `getContainer()->getByClass()`.
*  **Binding Overrides:** The `prepareBinding` method allows developers to pass a `Closure` that interacts with the `Binder` to reconfigure service definitions before the application starts.
*  **Container Reset:** Tests can trigger a reset of specific services (e.g., `entityManager`, `metadata`, `config`) to clear internal state between executions.

Sources: [tests/integration/Core/BaseTestCase.php:120-155](tests/integration/Core/BaseTestCase.php#L120-L155), [tests/integration/Core/BaseTestCase.php:245-257](tests/integration/Core/BaseTestCase.php#L245-L257)

## Frontend Service DI

The frontend is a Single-Page Application (SPA) that utilizes its own service DI framework. The `ClientManager` prepares the environment by injecting loader parameters into the main HTML.

### Frontend Initialization Logic
1.  The `ClientManager` renders `html/main.html` with encoded `loaderParams`.
2.  `loaderParams` include the `basePath`, `cacheTimestamp`, and a `libsConfig` derived from `loaderParamsProvider`.
3.  The frontend `App` class is instantiated with these parameters, enabling the JavaScript-side DI to resolve modules and services.

Sources: [application/Espo/Core/Utils/ClientManager.php:188-223](application/Espo/Core/Utils/ClientManager.php#L188-L223), [html/main.html:20-40](html/main.html#L20-L40)

## Summary

The Dependency Injection system provides a unified way to manage backend PHP services and frontend JavaScript modules. By centralizing object creation in the `Container` and `InjectableFactory`, the application maintains a decoupled architecture where components like `EntityManager`, `ClientManager`, and `Installer` can interact through defined interfaces without direct instantiation dependencies.

Sources: [README.md](README.md), [application/Espo/Core/Application.php](application/Espo/Core/Application.php)
