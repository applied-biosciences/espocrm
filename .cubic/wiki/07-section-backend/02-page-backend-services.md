---
title: "Dependency Injection & Services"
wiki_page_id: "page-backend-services"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Core/Application.php](application/Espo/Core/Application.php)
- [application/Espo/Classes/AppInfo/Container.php](application/Espo/Classes/AppInfo/Container.php)
- [application/Espo/Tools/EntityManager/EntityManager.php](application/Espo/Tools/EntityManager/EntityManager.php)
- [application/Espo/Core/DataManager.php](application/Espo/Core/DataManager.php)
- [tests/integration/Core/BaseTestCase.php](tests/integration/Core/BaseTestCase.php)
- [install/core/Installer.php](install/core/Installer.php)
</details>

# Dependency Injection & Services

The Dependency Injection (DI) system in EspoCRM manages the instantiation and lifecycle of application services through a central Service Container. This architecture adheres to SOLID principles, utilizing interfaces and static typing to provide a decoupled environment for business logic, metadata management, and database operations.

The application initializes the container during the early stages of its lifecycle, ensuring that all subsequent operations have access to required dependencies. This system supports both core services and custom extensions added via the `custom/` directory.

Sources: [README.md:144-150](README.md#L144-L150), [application/Espo/Core/Application.php:51-64](application/Espo/Core/Application.php#L51-L64)

## Application Container

The `Espo\Core\Container` class acts as the registry for all services. It is constructed by the `ContainerBuilder`, which incorporates application parameters to configure the environment. The container provides access to singletons and factory-generated objects across the backend.

### Service Initialization Flow

The `Application` class triggers the container build and subsequently initializes preloads—services marked with a `preload` parameter in metadata.

```mermaid
flowchart TD
    Start[Application Construct] --> InitEnv[Set UTC Timezone]
    InitEnv --> BuildCont[ContainerBuilder Build]
    BuildCont --> InitAuto[Register Autoloaders]
    InitAuto --> Preload[Init Preloads from Metadata]
    Preload --> Ready[Application Ready]
```

The diagram shows the sequence of events from application instantiation to a ready state where services are available.
Sources: [application/Espo/Core/Application.php:46-59](application/Espo/Core/Application.php#L46-L59), [application/Espo/Core/Application.php:123-131](application/Espo/Core/Application.php#L123-L131)

### Core Service Registry

Services are categorized into core loaders and metadata-defined services. Core services include critical infrastructure components.

| Service Name | Class Reference | Description |
| :--- | :--- | :--- |
| `injectableFactory` | `Espo\Core\InjectableFactory` | Creates objects with dependency injection. |
| `metadata` | `Espo\Core\Utils\Metadata` | Manages JSON-based application definitions. |
| `config` | `Espo\Core\Utils\Config` | Accesses application configuration parameters. |
| `entityManager` | `Espo\ORM\EntityManager` | Handles entity persistence and retrieval. |
| `dataManager` | `Espo\Core\DataManager` | Manages system rebuilds and cache clearing. |
| `fileManager` | `Espo\Core\Utils\File\Manager` | Provides file system operation abstractions. |

Sources: [application/Espo/Classes/AppInfo/Container.php:38-47](application/Espo/Classes/AppInfo/Container.php#L38-L47), [application/Espo/Core/Application.php:91-115](application/Espo/Core/Application.php#L91-L115)

## Injectable Factory

The `InjectableFactory` is the primary mechanism for manual instantiation of classes that require dependencies. It resolves constructor arguments automatically by querying the container or using explicit bindings.

### Usage in Components
- **EntityManager**: Uses the factory to process hooks during entity lifecycle events (create, update, delete).
- **Application**: Uses it to create `RunnerRunner` for executing application tasks.
- **Installer**: Employs it to create `DatabaseHelper` and other setup utilities.

Sources: [application/Espo/Tools/EntityManager/EntityManager.php:570-575](application/Espo/Tools/EntityManager/EntityManager.php#L570-L575), [application/Espo/Core/Application.php:73-74](application/Espo/Core/Application.php#L73-L74), [install/core/Installer.php:101-102](install/core/Installer.php#L101-L102)

## Dependency Injection in Testing

The `BaseTestCase` provides integration testing utilities that leverage the container to reset state between tests. This ensures isolation by clearing specific service instances from the container.

```mermaid
sequenceDiagram
    participant Test as Integration Test
    participant Container as Service Container
    participant EM as EntityManager
    
    Test->>Container: getByClass(EntityManager)
    Container-->>Test: Return instance
    Test->>EM: Perform operations
    Test->>Container: reset([entityManager, metadata, config])
    Note over Container: Instances are destroyed
    Test->>Container: getByClass(EntityManager)
    Container-->>Test: Return NEW instance
```

This diagram illustrates how the container manages service lifecycles during integration tests to prevent state leakage.
Sources: [tests/integration/Core/BaseTestCase.php:181-193](tests/integration/Core/BaseTestCase.php#L181-L193), [tests/integration/Core/BaseTestCase.php:213-225](tests/integration/Core/BaseTestCase.php#L213-L225)

## Service Metadata & Preloading

Services can be defined in metadata under `app.containerServices`. This configuration allows the application to identify which services should be instantiated immediately upon startup.

- **Preload Attribute**: If set to `true`, the `Application` class calls `$this->container->get($name)` during initialization.
- **Dynamic Registration**: The container automatically detects loaders in `application/Espo/Core/Loaders` and `custom/Espo/Custom/Core/Loaders`.

Sources: [application/Espo/Core/Application.php:123-131](application/Espo/Core/Application.php#L123-L131), [application/Espo/Classes/AppInfo/Container.php:49-54](application/Espo/Classes/AppInfo/Container.php#L49-L54)

## Data Management & Cache

The `DataManager` service is responsible for orchestrating the application's "rebuild" process, which synchronizes the container's state with physical metadata and database schemas.

### Rebuild Logic
1. **Clear Cache**: Removes files in `data/cache` and clears system data cache providers.
2. **Rebuild Metadata**: Reloads `Metadata` and `OrmMetadataData` objects.
3. **Database Sync**: Synchronizes the database schema with the current metadata definitions.
4. **Action Processing**: Executes post-rebuild actions via `RebuildActionProcessor`.

Sources: [application/Espo/Core/DataManager.php:72-84](application/Espo/Core/DataManager.php#L72-L84), [application/Espo/Core/DataManager.php:94-114](application/Espo/Core/DataManager.php#L94-L114)

## Summary

The Dependency Injection and Service system provides the foundation for EspoCRM's extensibility. By centralizing object creation in the `Container` and providing the `InjectableFactory` for dynamic instantiation, the project ensures that components remain modular and testable. The integration of metadata-driven service definitions allows for seamless overrides and additions by custom modules.
