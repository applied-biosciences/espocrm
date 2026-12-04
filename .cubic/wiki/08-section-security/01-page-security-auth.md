---
title: "Authentication, OAuth, & 2FA"
wiki_page_id: "page-security-auth"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Core/Authentication/AuthenticationData.php](application/Espo/Core/Authentication/AuthenticationData.php)
- [application/Espo/Core/Authentication/Oidc/ConfigDataProvider.php](application/Espo/Core/Authentication/Oidc/ConfigDataProvider.php)
- [schema/metadata/authenticationMethods.json](schema/metadata/authenticationMethods.json)
- [schema/metadata/app/authentication2FAMethods.json](schema/metadata/app/authentication2FAMethods.json)
- [application/Espo/Resources/i18n/en_US/Settings.json](application/Espo/Resources/i18n/en_US/Settings.json)
- [application/Espo/Resources/i18n/en_US/User.json](application/Espo/Resources/i18n/en_US/User.json)
- [application/Espo/Resources/i18n/en_US/Admin.json](application/Espo/Resources/i18n/en_US/Admin.json)
</details>

# Authentication, OAuth, & 2FA

EspoCRM provides a multi-layered security framework that handles identity verification through traditional credentials, external OpenID Connect (OIDC) providers, and Two-Factor Authentication (2FA). The system centralizes authentication logic to support both standard web-based logins and pure API requests using specialized headers.

The architecture allows for extensible authentication methods defined in system metadata. It supports granular control over user sessions, including token lifetime, concurrent login prevention, and IP whitelisting to ensure secure access to CRM data.

Sources: [schema/metadata/authenticationMethods.json](schema/metadata/authenticationMethods.json), [application/Espo/Resources/i18n/en_US/Settings.json:140-165](application/Espo/Resources/i18n/en_US/Settings.json#L140-L165)

## Authentication Architecture

The system uses an immutable data structure, `AuthenticationData`, to carry user identity throughout the authentication process. This container stores the username, password (or auth-token), and the specific authentication method being invoked.

### Authentication Data Flow

This diagram illustrates how authentication data is structured and processed for either token-based or credential-based access.

```mermaid
flowchart TD
    Request[Incoming Request] --> AuthData[AuthenticationData Object]
    AuthData --> TokenCheck{By Token Only?}
    TokenCheck -- Yes --> TokenPath[Validate Auth Token]
    TokenCheck -- No --> CredPath[Validate User/Pass/Method]
    TokenPath --> Result[Authentication Result]
    CredPath --> Result
```

The `AuthenticationData` class uses a "with" pattern to return new instances when modifying parameters, ensuring thread-safe data handling for sensitive information.

Sources: [application/Espo/Core/Authentication/AuthenticationData.php:40-107](application/Espo/Core/Authentication/AuthenticationData.php#L40-L107)

### Supported Authentication Methods

Authentication methods are defined via metadata, specifying implementation classes and interface requirements.

| Property | Description | Source |
| :--- | :--- | :--- |
| `implementationClassName` | Backend PHP class implementing `Espo\Core\Authentication\Login`. | [authenticationMethods.json:8-11](authenticationMethods.json#L8-L11) |
| `api` | Boolean flag indicating the method is for pure API requests. | [authenticationMethods.json:12-15](authenticationMethods.json#L12-L15) |
| `credentialsHeader` | Header containing credentials (e.g., `Authorization`, `X-Api-Key`). | [authenticationMethods.json:16-22](authenticationMethods.json#L16-L22) |
| `credentialsHeaderScheme` | Authorization scheme prefix (e.g., `Bearer`). | [authenticationMethods.json:23-29](authenticationMethods.json#L23-L29) |

## OpenID Connect (OIDC) & OAuth

EspoCRM supports OpenID Connect for external identity management. The `ConfigDataProvider` serves as the central hub for retrieving OIDC configuration from either the global system settings or a specific Authentication Provider entity for portals.

### OIDC Configuration Logic

The OIDC integration adapts based on the application state. If a portal is active, it attempts to load settings from the `AuthenticationProvider` entity linked to that portal. Otherwise, it defaults to global system configuration.

```mermaid
flowchart TD
    Start[Get Config Value] --> IsPortal{Is Portal?}
    IsPortal -- Yes --> HasLink{Provider Linked?}
    HasLink -- Yes --> LoadProvider[Fetch from AuthenticationProvider Entity]
    HasLink -- No --> LoadGlobal[Fetch from Global Config]
    IsPortal -- No --> LoadGlobal
    LoadProvider --> Return[Return OIDC Setting]
    LoadGlobal --> Return
```

Sources: [application/Espo/Core/Authentication/Oidc/ConfigDataProvider.php:36-64](application/Espo/Core/Authentication/Oidc/ConfigDataProvider.php#L36-L64)

### Key OIDC Settings

| Function | Configuration Parameter | Description |
| :--- | :--- | :--- |
| `getClientId()` | `oidcClientId` | The unique ID for the OIDC client. |
| `getTokenEndpoint()` | `oidcTokenEndpoint` | URL to exchange authorization codes for tokens. |
| `getUsernameClaim()` | `oidcUsernameClaim` | JWT claim used to identify or create the user. |
| `createUser()` | `oidcCreateUser` | Automatically create users if they do not exist. |
| `syncTeams()` | `oidcSyncTeams` | Synchronizes user teams from OIDC claims on login. |

Sources: [application/Espo/Core/Authentication/Oidc/ConfigDataProvider.php:80-155](application/Espo/Core/Authentication/Oidc/ConfigDataProvider.php#L80-L155)

## Two-Factor Authentication (2FA)

EspoCRM implements a two-step login process to enhance security. Users can apply different 2FA methods to their accounts, which are processed by specific login and setup classes.

### 2FA Components

Definitions for 2FA are stored in `authentication2FAMethods.json`, linking frontend views to backend verification logic.

*  **Login Class:** Processes the second step of the login (must implement `Espo\Core\Authentication\TwoFactor\Login`).
*  **User Setup Class:** Verifies user data during the initial 2FA setup (must implement `Espo\Core\Authentication\TwoFactor\UserSetup`).
*  **User Apply View:** The frontend interface presented to the user during setup.

Sources: [schema/metadata/app/authentication2FAMethods.json:9-25](schema/metadata/app/authentication2FAMethods.json#L9-L25)

### Available 2FA Methods

The system supports multiple delivery channels for the second factor:

| Method | Description | Source |
| :--- | :--- | :--- |
| **TOTP** | Time-based One-Time Password using apps like Google Authenticator. | [Settings.json:265](Settings.json#L265) |
| **Email** | A verification code sent to the user's secondary email address. | [Settings.json:266](Settings.json#L266) |
| **SMS** | A verification code sent via SMS to the user's phone number. | [Settings.json:267](Settings.json#L267) |

## Session & Security Management

Administrators control the behavior of authentication tokens and access restrictions through the System Settings.

### Security Configurations

*  **Auth Token Lifetime:** Defines the hours an access token remains valid. Setting this to `0` disables expiration.
*  **Auth Token Max Idle Time:** Sets the maximum period of inactivity before a session expires.
*  **Prevent Concurrent Logins:** Restricts users to one active session at a time, preventing logins from multiple devices simultaneously.
*  **IP Whitelisting:** Restricts CRM access to a list of allowed IP addresses or CIDR ranges, with optional exclusions for specific users.

Sources: [application/Espo/Resources/i18n/en_US/Settings.json:109-112](application/Espo/Resources/i18n/en_US/Settings.json#L109-L112), [application/Espo/Resources/i18n/en_US/Settings.json:130-134](application/Espo/Resources/i18n/en_US/Settings.json#L130-L134), [application/Espo/Resources/i18n/en_US/Settings.json:215-225](application/Espo/Resources/i18n/en_US/Settings.json#L215-L225)

### Password Strength Requirements

The system enforces password complexity through several configurable parameters:
1.  **Minimum Length:** Enforces a minimum character count.
2.  **Letter/Digit Requirements:** Requires a specific number of letters and digits.
3.  **Special Characters:** Requires a minimum count of special characters.
4.  **Case Sensitivity:** Forces the use of both uppercase and lowercase letters.

Sources: [application/Espo/Resources/i18n/en_US/Settings.json:148-155](application/Espo/Resources/i18n/en_US/Settings.json#L148-L155)

## Summary

The authentication system in EspoCRM is a robust framework that integrates local credential management with modern OAuth/OIDC standards and 2FA. By utilizing metadata-driven authentication methods and immutable data structures for identity handling, the project ensures secure and flexible access control for both web users and external API integrations.
