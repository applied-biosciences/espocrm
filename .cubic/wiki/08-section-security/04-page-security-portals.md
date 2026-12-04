---
title: "Portals and Integrations"
wiki_page_id: "page-security-portals"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [custom/Espo/Custom/Controllers/NvIntegrationEndpoint.php](custom/Espo/Custom/Controllers/NvIntegrationEndpoint.php)
- [custom/Espo/Custom/Controllers/NvPortalAccess.php](custom/Espo/Custom/Controllers/NvPortalAccess.php)
- [custom/Espo/Custom/Controllers/NvApiClient.php](custom/Espo/Custom/Controllers/NvApiClient.php)
- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
- [scripts/nurivoyage/bootstrap.php](scripts/nurivoyage/bootstrap.php)
</details>

# Portals and Integrations

Portals and Integrations in NuriVoyage manage external access for customers and suppliers, scoped API clients, and the health of integration endpoints. This system provides a secure layer for third-party interactions while maintaining strict data governance through secret references rather than storing actual credential values in the database.

The module tracks scoped API clients, portal invitations (customer/supplier), allowed permission scopes, and integration health metadata. It ensures that external parties interact only with authorized data subsets, such as bookings, itineraries, or invoices.
Sources: [README.md:183-186](README.md#L183-L186), [CHANGELOG.md:46-48](CHANGELOG.md#L46-L48), [scripts/nurivoyage/bootstrap.php:123-125](scripts/nurivoyage/bootstrap.php#L123-L125)

## Architecture and Components

The integration architecture consists of three primary entities that handle different aspects of external connectivity. These entities are managed via custom controllers and are initialized during the system bootstrap process.

### Core Entities

| Entity | Description | Purpose |
| :--- | :--- | :--- |
| `NvApiClient` | Scoped API client records. | Manages credentials (via references) and access scopes for external applications. |
| `NvPortalAccess` | Access controls for portals. | Manages invitations and active sessions for Customer and Supplier portals. |
| `NvIntegrationEndpoint` | Integration health metadata. | Monitors the health and configuration of third-party API endpoints. |

Sources: [CHANGELOG.md:46-48](CHANGELOG.md#L46-L48), [scripts/nurivoyage/bootstrap.php:123-125](scripts/nurivoyage/bootstrap.php#L123-L125)

### Data Flow for External Access

The following diagram illustrates how NuriVoyage handles external requests through the API and Portal layers.

```mermaid
flowchart TD
    EXT[External Party] --> AUTH{Auth Layer}
    AUTH -->|API Client| API_C[NvApiClient]
    AUTH -->|Portal User| PORTAL[NvPortalAccess]
    
    API_C -->|Validate Scopes| DATA[(CRM Data)]
    PORTAL -->|Validate Consent| DATA
    
    DATA --> ENDP[NvIntegrationEndpoint]
    ENDP -->|Health Check| THIRD_P[Third Party Service]
```

The diagram shows the transition from external request authentication to data access, governed by scopes and endpoint health checks.
Sources: [README.md:183-186](README.md#L183-L186), [scripts/nurivoyage/bootstrap.php:168-175](scripts/nurivoyage/bootstrap.php#L168-L175)

## Security and Governance

Security is enforced through least-privilege Access Control Lists (ACLs) and the use of secret references. Management and Finance roles possess administrative rights over these records, while operational roles have restricted or "own-only" visibility.

*  **Secret References:** Credentials like API keys or tokens are represented by string references (e.g., `LOCAL_SECRET_REF_CUSTOMER_PORTAL`) rather than raw values.
*  **Role Boundaries:** 
  *  **Management:** Full administrative access (`create`, `read`, `edit`).
  *  **Finance:** Read-only access to portal and client records for audit purposes.
  *  **Sales/Operations:** Generally restricted from modifying integration settings.
*  **Scopes:** Granular permissions such as `booking:read`, `itinerary:read`, or `supplier:write` define exactly what data an integration can access.

Sources: [README.md:185-186](README.md#L185-L186), [scripts/nurivoyage/bootstrap.php:118-129](scripts/nurivoyage/bootstrap.php#L118-L129), [scripts/nurivoyage/bootstrap.php:168-175](scripts/nurivoyage/bootstrap.php#L168-L175)

## Integration Endpoints

Integration endpoints represent connections to external providers. NuriVoyage tracks the status of these connections to ensure system reliability.

### Example: Frankfurter FX Integration
The system includes a pre-configured integration for exchange rates via Frankfurter. It is defined as a public provider requiring no credentials.
*  **Provider:** Frankfurter
*  **Type:** Frankfurter FX
*  **Endpoint:** `https://api.frankfurter.dev/v2`
*  **Scopes:** `rates:read`

Sources: [scripts/nurivoyage/bootstrap.php:174-175](scripts/nurivoyage/bootstrap.php#L174-L175), [CHANGELOG.md:104-106](CHANGELOG.md#L104-L106)

### Endpoint Status Monitoring
The `NvIntegrationEndpoint` controller manages the metadata for these connections, including:
*  `status`: Current health status (e.g., "Healthy", "Configured").
*  `lastCheckedAt`: Timestamp of the last health verification.
*  `healthMessage`: Descriptive feedback regarding the endpoint state.

Sources: [custom/Espo/Custom/Controllers/NvIntegrationEndpoint.php:1-30](custom/Espo/Custom/Controllers/NvIntegrationEndpoint.php#L1-L30), [scripts/nurivoyage/bootstrap.php:174-177](scripts/nurivoyage/bootstrap.php#L174-L177)

## Implementation Details

The controllers for these features extend the standard EspoCRM template controllers but are customized for the NuriVoyage namespace.

```php
namespace Espo\Custom\Controllers;

use Espo\Core\Templates\Controllers\Base;

class NvApiClient extends Base
{
}
```

*File: custom/Espo/Custom/Controllers/NvApiClient.php:24-28*

### Integration Setup Procedure

To verify or initialize integrations in a local environment:
1.  Run `scripts/local bootstrap` to reconcile the configuration and seed synthetic fixtures.
2.  Navigate to **Integrations & Portal** in the application menu.
3.  Review `NvApiClient` for registered third-party applications.
4.  Check `NvIntegrationEndpoint` to verify the health of the Frankfurter FX or Webhook providers.

Sources: [README.md:46-47](README.md#L46-L47), [scripts/nurivoyage/bootstrap.php:1-10](scripts/nurivoyage/bootstrap.php#L1-L10)

## Summary

The Portals and Integrations system provides a secure, auditable framework for NuriVoyage to interact with external entities. By utilizing `NvApiClient` for application access, `NvPortalAccess` for user-facing portals, and `NvIntegrationEndpoint` for service monitoring, the platform ensures that all external data exchange is scoped, consented, and healthy.
Sources: [README.md:183-186](README.md#L183-L186), [CHANGELOG.md:46-52](CHANGELOG.md#L46-L52)
