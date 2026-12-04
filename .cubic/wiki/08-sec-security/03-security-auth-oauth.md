---
title: "Authentication and OAuth"
wiki_page_id: "security-auth-oauth"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Core/Authentication/Authentication.php](application/Espo/Core/Authentication/Authentication.php)
- [application/Espo/Core/Authentication/AuthenticationData.php](application/Espo/Core/Authentication/AuthenticationData.php)
- [application/Espo/Core/Authentication/Oidc/ConfigDataProvider.php](application/Espo/Core/Authentication/Oidc/ConfigDataProvider.php)
- [application/Espo/Core/Authentication/HeaderKey.php](application/Espo/Core/Authentication/HeaderKey.php)
- [schema/metadata/authenticationMethods.json](schema/metadata/authenticationMethods.json)
- [schema/metadata/app/authentication2FAMethods.json](schema/metadata/app/authentication2FAMethods.json)
- [application/Espo/Resources/i18n/en_US/Settings.json](application/Espo/Resources/i18n/en_US/Settings.json)
</details>

# Authentication and OAuth

Authentication in EspoCRM manages user identity verification through multiple methods including internal credentials, API tokens, and OpenID Connect (OIDC). The system employs a centralized `Authentication` class to process login requests, enforce Two-Factor Authentication (2FA), and manage session tokens.

The OAuth and OIDC implementation allows the application to act as a client to external identity providers. It supports features like Single Sign-On (SSO), automatic user creation upon successful external authentication, and team synchronization based on provider claims.

## Core Authentication Architecture

The authentication process starts with `AuthenticationData`, an immutable data structure containing the username, password, and requested method. The `Authentication` class acts as the entry point, coordinating between login factories, token managers, and audit loggers.

### Authentication Process Flow

The following diagram illustrates the high-level sequence of a login request:

```mermaid
sequenceDiagram
    participant R as Request
    participant A as Authentication Service
    participant M as Method Provider
    participant LF as Login Factory
    participant AT as Auth Token Manager
    participant AL as Auth Log Repository

    R->>A: login(AuthenticationData)
    A->>M: Get authentication method
    A->>LF: Create Login instance
    A->>AT: Validate/Create AuthToken
    A->>AL: Record attempt in AuthLog
    alt Successful Login
        A->>A: Check User Status (Active/System)
        A-->>R: Return Result (Success)
    else 2FA Required
        A-->>R: Return Result (SecondStepRequired)
    end
```

Sources: [application/Espo/Core/Authentication/Authentication.php:103-211](application/Espo/Core/Authentication/Authentication.php#L103-L211), [application/Espo/Core/Authentication/AuthenticationData.php:37-47](application/Espo/Core/Authentication/AuthenticationData.php#L37-L47)

### Key Components

| Component | Description | Source |
| :--- | :--- | :--- |
| `Authentication` | Primary service handling the login/logout lifecycle and security checks. | [Authentication.php:69](Authentication.php#L69) |
| `AuthenticationData` | Immutable object carrying credentials and method info. | [AuthenticationData.php:33](AuthenticationData.php#L33) |
| `AuthTokenManager` | Manages the creation, renewal, and inactivation of session tokens. | [Authentication.php:181-205](Authentication.php#L181-L205) |
| `LoginFactory` | Instantiates specific login implementations (e.g., OIDC, LDAP, Internal). | [Authentication.php:605-618](Authentication.php#L605-L618) |
| `HookManager` | Executes custom code before, during, or after the authentication process. | [Authentication.php:571-603](Authentication.php#L571-L603) |

## OpenID Connect (OIDC) Integration

EspoCRM supports OIDC for external authentication. The `ConfigDataProvider` manages OIDC settings, which can be defined globally in system settings or specifically for a Portal.

### OIDC Configuration Parameters

The system utilizes several OIDC-specific parameters to manage the handshake with the Identity Provider (IdP):

*  **Endpoints:** Authorization, Token, UserInfo, and JWKS endpoints.
*  **Credentials:** Client ID and Client Secret.
*  **Behavior:** `oidcCreateUser` (boolean) determines if new users are created automatically; `oidcSync` ensures user data is updated on every login.
*  **Security:** Supports PKCE (`oidcAuthorizationPkce`) and JWT signature algorithm whitelisting.

Sources: [application/Espo/Core/Authentication/Oidc/ConfigDataProvider.php:83-145](application/Espo/Core/Authentication/Oidc/ConfigDataProvider.php#L83-L145), [application/Espo/Resources/i18n/en_US/Settings.json:151-175](application/Espo/Resources/i18n/en_US/Settings.json#L151-L175)

### User and Team Synchronization

If `oidcSyncTeams` is enabled, the system maps IdP groups to EspoCRM teams using the `oidcGroupClaim`.

```mermaid
flowchart TD
    A[IdP Login Success] --> B{Sync User?}
    B -- Yes --> C[Update User Attributes]
    C --> D{Sync Teams?}
    D -- Yes --> E[Map Claims to Espo Teams]
    E --> F[Update User Team Membership]
    B -- No --> G[Proceed with Auth]
```

Sources: [application/Espo/Core/Authentication/Oidc/ConfigDataProvider.php:147-195](application/Espo/Core/Authentication/Oidc/ConfigDataProvider.php#L147-L195), [application/Espo/Resources/i18n/en_US/Settings.json:442-446](application/Espo/Resources/i18n/en_US/Settings.json#L442-L446)

## Two-Factor Authentication (2FA)

2FA adds a secondary verification step after successful primary authentication. The system supports multiple methods such as TOTP, Email, and SMS.

### 2FA Logic
1.  **Check Availability:** The system checks if 2FA is enabled globally and for the specific user.
2.  **Method Selection:** The `TwoFactorMethodProvider` retrieves the user's preferred 2FA method.
3.  **Interception:** If 2FA is required, the `Authentication` service returns a result indicating that a second step is necessary.
4.  **Verification:** A specific 2FA login class (implementing `Espo\Core\Authentication\TwoFactor\Login`) verifies the code.

Sources: [application/Espo/Core/Authentication/Authentication.php:293-309](application/Espo/Core/Authentication/Authentication.php#L293-L309), [schema/metadata/app/authentication2FAMethods.json:10-33](schema/metadata/app/authentication2FAMethods.json#L10-L33)

## API and Token Authentication

For pure API requests, EspoCRM allows authentication via headers instead of standard front-end login forms.

### Authentication Headers

The application recognizes specific headers for managing session secrets and token-based requests:

| Header | Description |
| :--- | :--- |
| `Espo-Authorization` | Standard header containing the auth token or credentials. |
| `Espo-Authorization-By-Token` | If set to `true`, forces the system to treat the password field as a token only. |
| `Espo-Authorization-Create-Token-Secret` | Requests the creation of a persistent secret in a cookie for session recovery. |

Sources: [application/Espo/Core/Authentication/HeaderKey.php:33-36](application/Espo/Core/Authentication/HeaderKey.php#L33-L36), [application/Espo/Core/Authentication/Authentication.php:315-321](application/Espo/Core/Authentication/Authentication.php#L315-L321)

### Token Security
The system provides a "Secret" mechanism for tokens. If a secret is created, it is stored in a `HttpOnly` cookie. Subsequent requests using the token must also provide the matching secret from the cookie, or the token is considered invalid.

Sources: [application/Espo/Core/Authentication/Authentication.php:446-466](application/Espo/Core/Authentication/Authentication.php#L446-L466), [application/Espo/Core/Authentication/Authentication.php:635-645](application/Espo/Core/Authentication/Authentication.php#L635-L645)

## Security Controls and Logging

The `Authentication` service enforces several security checks before granting access:
*  **Active Status:** Prevents login for inactive users.
*  **System Users:** Restricts system-only accounts from interactive login.
*  **Portal Boundaries:** Ensures portal users cannot access the main CRM and vice-versa, unless explicitly permitted.
*  **Maintenance Mode:** Blocks non-admin users when the application is in maintenance mode.
*  **Concurrent Sessions:** If `authTokenPreventConcurrent` is set in configuration, the system inactivates older tokens for the user upon a new login.

Sources: [application/Espo/Core/Authentication/Authentication.php:243-291](application/Espo/Core/Authentication/Authentication.php#L243-L291), [application/Espo/Core/Authentication/Authentication.php:333-338](application/Espo/Core/Authentication/Authentication.php#L333-L338)

### Authentication Logging
Every authentication attempt is recorded in the `AuthLogRecord` entity (unless disabled in settings). The log captures the username, IP address, request method, URL, and the specific reason for denial (e.g., `CREDENTIALS`, `INACTIVE_USER`, `FORBIDDEN`).

Sources: [application/Espo/Core/Authentication/Authentication.php:406-444](application/Espo/Core/Authentication/Authentication.php#L406-L444), [application/Espo/Resources/i18n/en_US/Settings.json:30-45](application/Espo/Resources/i18n/en_US/Settings.json#L30-L45)

## Summary

The Authentication and OAuth system provides a robust, multi-layered security framework. It balances internal credential management with modern external standards like OIDC. By utilizing centralized services for token management, 2FA, and audit logging, the architecture ensures that identity verification is consistent across the API, Portals, and the main web interface.
