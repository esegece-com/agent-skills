# TsgcHTTP_OAuth2_Server

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This component provides the OAuth2 protocol implementation in Server Side Components.

This component provides the OAuth2 protocol implementation in Server Side Components.

The server components have a property called Authorization.OAuth.OAuth2 where you can assign an instance of TsgcHTTP_OAuth2_Server, so if Authentication is enabled and OAuh2 property is attached to OAuth2 Server Component, the WebSocket and HTTP Requests require a Bearer Token to be processed, if not the connection will be closed automatically.

```csharp
    OAuth2 = new TsgcHTTP_OAuth2_Server();
    Server.Authentication.Enabled = true;
    Server.Authentication.OAuth.OAuth2 = OAuth2;
```

The server supports the following authorization types:

- **auth2Code:** It's used to perform authentication and authorization in the majority of application types, including single page applications, web applications, and natively installed applications. The flow enables apps to securely acquire access_tokens that can be used to access resources secured, as well as refresh tokens to get additional access_tokens, and ID tokens for the signed in user.

- **auth2ClientCredentials:** This type of grant is commonly used for server-to-server interactions that must run in the background, without immediate interaction with a user. These types of applications are often referred to as daemons or service accounts.

- **password** (Resource Owner Password Credentials): Allows an application to sign in the user by directly handling their credentials. The client sends the user's username and password to the token endpoint.

- **urn:ietf:params:oauth:grant-type:device_code** (Device Code): Device Authorization Grant per RFC 8628. Enables input-constrained devices (smart TVs, IoT devices) to obtain user authorization by having the user authorize on a secondary device.

The Authorization type can be customized when registering the App, by default, all authorization types are supported.

### EndPoints

By default, the component is configured with the following endpoints to handle Authorization and Token request

**Authorization:** /sgc/oauth2/auth

**Token:** /sgc/oauth2/token

**Revocation:** /sgc/oauth2/revoke

**Introspection:** /sgc/oauth2/introspect

**Device Authorization:** /sgc/oauth2/device

**Device Verification:** /sgc/oauth2/device/verify

So if server is listening on port 443 and domain is www.esegece.com, the EndPoints will be:

**Authorization:** https://www.esegece.com/sgc/oauth2/auth

**Token:** https://www.esegece.com/sgc/oauth2/token

**Revocation:** https://www.esegece.com/sgc/oauth2/revoke

**Introspection:** https://www.esegece.com/sgc/oauth2/introspect

**Device Authorization:** https://www.esegece.com/sgc/oauth2/device

**Device Verification:** https://www.esegece.com/sgc/oauth2/device/verify

The endpoints can be configured in OAuth2Options property.

By default, **PKCE** (is an extension to the Authorization Code flow to prevent CSRF and authorization code injection attacks) is enabled.

### Configuration

Before you can begin the OAuth2 process, you must register which Apps will be available, this is done using Apps property of OAuth2 server component.

#### Register App

Use Apps.AddApp to add a new Application to OAuth2 server, you must set the following parameters:

- **App Name:** is the name of the Application. Example: MyApp
- **RedirectURI:** is where the responses will be redirected. Example: http://127.0.0.1:8080
- **ClientId:** is public information and is the ID of the client.
- **ClientSecret:** must be kept confidential.

Optionally you can set the following parameters:

- **ExpiresIn:** by default is 3600 seconds, so the token will expire in 1 hour, you can set a greater value if you need.
- **RefreshToken:** by default refresh tokens are supported, if not, set this parameter to false.
- **AllowedGrantTypes:** by default all grant types are supported (auth2Code and auth2ClientCredentials), but the server can be configured to only allow Code Authorization or only Client Credentials.

#### Delete App

Use Apps.RemoveApp to delete an existing App.

#### AddToken

If the server has been restarted while there were some token issued, you can recover these tokens using the method AddToken before starting the OAuth2 Server and after registering the Apps

- **AppName:** the name of the application.
- **Token:** access token.
- **Expires:** when the token expires.
- **RefreshToken:** refresh token.

#### RemoveToken

Removes an already issued Token.

### OAuth2Options

The OAuth2Options property allows configuring the server endpoints and optional features.

#### Revocation

Token revocation per RFC 7009. When enabled, clients can revoke previously issued access or refresh tokens.

- **OAuth2Options.Revocation.Enabled:** set to True to enable the revocation endpoint.
- **OAuth2Options.Revocation.URL:** the endpoint URL path. Default: /sgc/oauth2/revoke

#### Introspection

Token introspection per RFC 7662. When enabled, resource servers can query the authorization server to determine the active state and metadata of a token.

- **OAuth2Options.Introspection.Enabled:** set to True to enable the introspection endpoint.
- **OAuth2Options.Introspection.URL:** the endpoint URL path. Default: /sgc/oauth2/introspect

#### DeviceAuthorization

Device Authorization Grant per RFC 8628. When enabled, input-constrained devices can request authorization by having the user authorize on a secondary device.

- **OAuth2Options.DeviceAuthorization.Enabled:** set to True to enable the device authorization endpoint.
- **OAuth2Options.DeviceAuthorization.URL:** the endpoint URL path for device code requests. Default: /sgc/oauth2/device
- **OAuth2Options.DeviceAuthorization.VerificationURL:** the endpoint URL path for the user verification page. Default: /sgc/oauth2/device/verify
- **OAuth2Options.DeviceAuthorization.ExpiresIn:** the lifetime in seconds of the device code. Default: 600 (10 minutes).
- **OAuth2Options.DeviceAuthorization.Interval:** the minimum polling interval in seconds that the client should use when polling the token endpoint. Default: 5.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcHTTPOAuthApps Apps { get; set; }` | [TsgcHTTPOAuthApps](../types/TsgcHTTPOAuthApps.md) | |
| `string LastError { get; }` | `string` | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `TsgcHTTPOAuth2Server_Options OAuth2Options { get; set; }` | [TsgcHTTPOAuth2Server_Options](../types/TsgcHTTPOAuth2Server_Options.md) | Authorization-server configuration: endpoint URLs, token lifetimes, PKCE, DPoP, revocation, introspection and device-code settings. |
| `TsgcHTTPOAuthProviders Providers { get; set; }` | [TsgcHTTPOAuthProviders](../types/TsgcHTTPOAuthProviders.md) | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcHTTPServer_Users Users { get; set; }` | [TsgcHTTPServer_Users](../types/TsgcHTTPServer_Users.md) | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnOAuth2AfterAccessToken` | [TsgcHTTPOAuth2AfterAccessTokenEvent](../types/TsgcHTTPOAuth2AfterAccessTokenEvent.md) | Fires after the /token endpoint successfully issues an access token. |
| `OnOAuth2AfterIntrospectToken` | [TsgcHTTPOAuth2AfterIntrospectTokenEvent](../types/TsgcHTTPOAuth2AfterIntrospectTokenEvent.md) | Fires after the /introspect endpoint processes a token introspection request (RFC 7662). |
| `OnOAuth2AfterRefreshToken` | [TsgcHTTPOAuth2AfterRefreshTokenEvent](../types/TsgcHTTPOAuth2AfterRefreshTokenEvent.md) | Fires after the /token endpoint successfully renews an access token using the refresh_token grant. |
| `OnOAuth2AfterRevokeToken` | [TsgcHTTPOAuth2AfterRevokeTokenEvent](../types/TsgcHTTPOAuth2AfterRevokeTokenEvent.md) | Fires after the /revoke endpoint processes a token revocation request (RFC 7009). |
| `OnOAuth2AfterValidateAccessToken` | [TsgcHTTPOAuth2AfterValidateAccessTokenEvent](../types/TsgcHTTPOAuth2AfterValidateAccessTokenEvent.md) | Fires after the server has validated an access token on a resource request and lets the application accept or override the result. |
| `OnOAuth2Authentication` | [TsgcHTTPOAuth2AuthenticationEvent](../types/TsgcHTTPOAuth2AuthenticationEvent.md) | Validates user credentials submitted on the sign-in page during the authorize flow. |
| `OnOAuth2BeforeDispatchPage` | [TsgcHTTPOAuth2BeforeDispatchPageEvent](../types/TsgcHTTPOAuth2BeforeDispatchPageEvent.md) | Fires before an OAuth2 HTML page (sign-in, consent, device verification) is rendered so the application can customize the HTML. |
| `OnOAuth2BeforeRequest` | [TsgcHTTPOAuth2BeforeRequestEvent](../types/TsgcHTTPOAuth2BeforeRequestEvent.md) | Fires before any OAuth2 endpoint processes an incoming HTTP request; lets the application inspect, rewrite or cancel the request. |
| `OnOAuth2DeviceAuthorization` | [TsgcHTTPOAuth2DeviceAuthorizationEvent](../types/TsgcHTTPOAuth2DeviceAuthorizationEvent.md) | Fires after the /device_authorization endpoint issues a device_code and user_code pair (RFC 8628). |
| `OnOAuth2DeviceCodeVerification` | [TsgcHTTPOAuth2DeviceCodeVerificationEvent](../types/TsgcHTTPOAuth2DeviceCodeVerificationEvent.md) | Fires when the user submits a user_code on the device verification page (RFC 8628) so the application can authorize or deny the device. |
| `OnOAuth2ResponseError` | [TsgcHTTPOAuth2ResponseErrorEvent](../types/TsgcHTTPOAuth2ResponseErrorEvent.md) | Fires when the server is about to return an OAuth2 error response (invalid_grant, invalid_client, access_denied, etc.) so the application can override status, body or headers. |
| `OnOAuth2Unauthorized` | [TsgcHTTPOAuth2UnauthorizedEvent](../types/TsgcHTTPOAuth2UnauthorizedEvent.md) | Fires when a protected endpoint rejects a request because the bearer token is missing, invalid or expired. |
| `OnOAuth2ValidateDPoP` | [TsgcHTTPOAuth2ValidateDPoPEvent](../types/TsgcHTTPOAuth2ValidateDPoPEvent.md) | Fires when a resource request carries a DPoP proof header so the application can verify the proof-of-possession (RFC 9449). |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool AddToken(string aAppName, string aToken, DateTime aExpires, string aRefreshToken, string aScope)` | `bool` | Pre-seeds an access/refresh token pair into the server token store for a registered application. |
| `void ClearProviders()` | `void` | Removes every external identity provider registered in the server federation list. |
| `void Dispose()` | `void` | |
| `bool DoProcessHTTP(TsgcWSConnection aConnection, List<string> aHeaders)` | `bool` | Main HTTP request pipeline hook that dispatches OAuth 2.0 protocol endpoints on the server. |
| `TsgcHTTPOAuth2Request ExchangeAuthorizationCode(string aCode, string aCodeVerifier, TsgcWSConnection aConnection)` | [TsgcHTTPOAuth2Request](../types/TsgcHTTPOAuth2Request.md) | |
| `TsgcHTTPOAuthApp GetApp(string aName)` | [TsgcHTTPOAuthApp](../types/TsgcHTTPOAuthApp.md) | |
| `TsgcHTTPOAuthApp GetAppByClientId(string aClientId)` | [TsgcHTTPOAuthApp](../types/TsgcHTTPOAuthApp.md) | |
| `void GetOAuth2ResponseError(TsgcWSConnection aConnection, ref int aResponseCode, ref string aResponseText, ref List<string> aHeaders)` | `void` | |
| `TsgcHTTPOAuthProvider GetProviderByCallbackRequest(List<string> aHeaders)` | [TsgcHTTPOAuthProvider](../types/TsgcHTTPOAuthProvider.md) | |
| `TsgcHTTPOAuthProvider GetProviderByLoginRequest(List<string> aHeaders)` | [TsgcHTTPOAuthProvider](../types/TsgcHTTPOAuthProvider.md) | |
| `bool IsOAuth2TokenValid(TsgcWSConnection aConnection, List<string> aHeaders)` | `bool` | Validates an incoming Bearer access token presented by the client, either by parsing the request headers or by taking the raw token string. |
| `bool IsOAuth2TokenValid(TsgcWSConnection aConnection, string aToken)` | `bool` | Validates an incoming Bearer access token presented by the client, either by parsing the request headers or by taking the raw token string. |
| `bool IsOAuth2Unauthorized(TsgcWSConnection aConnection)` | `bool` | Checks whether a request on the given connection must be rejected with an OAuth 2.0 unauthorized response. |
| `TsgcHTTPOAuth2Request IssueAuthorizationCode(string aClientId, string aRedirectURI, string aScope, string aState, TsgcOAuth2GrantTypes aGrantType, string aCodeChallenge, string aCodeChallengeMethod)` | [TsgcHTTPOAuth2Request](../types/TsgcHTTPOAuth2Request.md) | |
| `void QueueClear()` | `void` | |
| `bool RegisterApp(string aName, string aRedirectURI, out string clientId, out string clientSecret)` | `bool` | Registers a new OAuth 2.0 client application on the server and returns its generated credentials. |
| `bool RegisterProvider(string aName, string aClientId, string aClientSecret, string aAuthorizeURL, string aTokenURL, string aScope, string aURL, string aCallbackURL)` | `bool` | Registers an external identity provider (Google, GitHub, Microsoft, etc.) so the server can delegate federated sign-in to it. |
| `bool RemoveToken(string aToken)` | `bool` | Revokes a specific access token previously issued by the server. |
| `bool RemoveTokenByRefreshToken(string aRefreshToken)` | `bool` | Revokes the token pair identified by its refresh token value. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `bool UnRegisterApp(string aName)` | `bool` | Removes a previously registered OAuth 2.0 client application from the server. |
| `bool UnRegisterProvider(string aName)` | `bool` | Removes a previously registered external identity provider from the server. |

## Method details

### AddToken

Pre-seeds an access/refresh token pair into the server token store for a registered application.

```csharp
bool AddToken(string aAppName, string aToken, DateTime aExpires, string aRefreshToken, string aScope);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aAppName` | `string` | Name of the previously registered application that owns the token. Must match the `aName` used in RegisterApp. |
| `aToken` | `string` | The access token string that the server should accept as valid when presented by a client. |
| `aExpires` | `DateTime` | Absolute expiration timestamp of the access token. Once `Now` exceeds this value, the token is treated as expired. |
| `aRefreshToken` | `string` | Refresh token paired with the access token. Pass an empty string if the application does not use refresh tokens. |
| `aScope` | `string` | Optional OAuth 2.0 scope string associated with the token (space-separated list). Defaults to empty. |

**Returns:** Returns `True` when the token is added to the internal store; `False` if the application cannot be resolved or the entry already exists. (`bool`)

**Remarks**

Use `AddToken` after registering the Apps and before accepting connections to restore tokens that were issued before the server restarted. This keeps already-connected clients from having to re-authorize after a restart. The method only updates the in-memory token table; it does not call any external endpoint nor fire `OnOAuth2AfterAccessToken`.

### ClearProviders

Removes every external identity provider registered in the server federation list.

```csharp
void ClearProviders();
```

**Remarks**

Empties the internal `Providers` collection in one call. After invoking this method, no external identity provider (Google, GitHub, Microsoft, etc.) is available for federated sign-in until RegisterProvider is called again. Typically used when reloading server configuration at runtime.

### DoProcessHTTP

Main HTTP request pipeline hook that dispatches OAuth 2.0 protocol endpoints on the server.

```csharp
bool DoProcessHTTP(TsgcWSConnection aConnection, List<string> aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | The active HTTP connection that is serving the current request. Used to send the OAuth2 response (redirect, JSON token payload, sign-in HTML, etc.). |
| `aHeaders` | `List<string>` | Raw request headers and request line. The method inspects the method, URL and body to route the request to the Authorization, Token, Revocation, Introspection or Device endpoints. |

**Returns:** Returns `True` when the request matched an OAuth2 endpoint and was fully handled by the component; returns `False` when the URL does not belong to OAuth2 so the caller can continue normal HTTP processing. (`bool`)

**Remarks**

This is the main HTTP pipeline hook of the OAuth2 server. When you attach the component to an HTTP server via `Authentication.OAuth.OAuth2`, requests arriving at `/sgc/oauth2/auth`, `/sgc/oauth2/token`, `/sgc/oauth2/revoke`, `/sgc/oauth2/introspect`, `/sgc/oauth2/device` and `/sgc/oauth2/device/verify` are dispatched automatically by calling this method. You only need to call `DoProcessHTTP` directly in advanced scenarios where you handle the HTTP pipeline yourself (for example, from an `OnCommandGet` handler). The `OnOAuth2BeforeRequest` event is raised first and can cancel processing.

### IsOAuth2TokenValid

Validates an incoming Bearer access token presented by the client, either by parsing the request headers or by taking the raw token string.

```csharp
bool IsOAuth2TokenValid(TsgcWSConnection aConnection, List<string> aHeaders);
bool IsOAuth2TokenValid(TsgcWSConnection aConnection, string aToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | The connection on which the protected resource request was received. |
| `aHeaders` | `List<string>` | Request headers. The method extracts the `Authorization: Bearer <token>` header (and any DPoP proof when `OAuth2Options.DPoP` is enabled) and validates it. |
| `aToken` | `string` | The raw access token string, without the `Bearer` prefix. |

**Returns:** Returns `True` when a valid, non-expired Bearer token is present in the headers; `False` when the header is missing, malformed, unknown or expired. Returns `True` if the token exists in the server store, belongs to a registered application and has not expired; `False` otherwise. (`bool`)

**Remarks**

Use this overload from an HTTP pipeline hook where you already hold the full header list. It fires `OnOAuth2AfterValidateAccessToken` when the check succeeds. When DPoP is enabled the DPoP proof is validated as part of this call.

Use this overload when the token has already been extracted (for example, from a query-string parameter or a custom header). It is the building block used by the other overload and by the automatic validation flow triggered by `Authentication.Enabled`.

### IsOAuth2Unauthorized

Checks whether a request on the given connection must be rejected with an OAuth 2.0 unauthorized response.

```csharp
bool IsOAuth2Unauthorized(TsgcWSConnection aConnection);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | The connection to evaluate. Its request URL and state are inspected to decide whether OAuth2 authorization must be enforced. |

**Returns:** Returns `True` when the request lacks a valid Bearer token and the endpoint requires authorization, so the server should respond with `401 Unauthorized` (or close the connection for WebSocket); returns `False` when the request is either already authorized or explicitly excluded by the `OnOAuth2Unauthorized` event. (`bool`)

**Remarks**

Called internally by the server before dispatching a request to ensure protected endpoints reject unauthenticated access. The `OnOAuth2Unauthorized` event is raised so applications can whitelist URLs (for example, a public `/health` endpoint) that should remain accessible without a Bearer token.

### RegisterApp

Registers a new OAuth 2.0 client application on the server and returns its generated credentials.

```csharp
bool RegisterApp(string aName, string aRedirectURI, out string clientId, out string clientSecret);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Logical name of the application (for example, `'MyApp'`). Must be unique on the server and is used to correlate tokens with the app. |
| `aRedirectURI` | `string` | Redirect URI registered for the authorization code flow (for example, `http://127.0.0.1:8080`). Incoming authorization requests must supply a matching `redirect_uri`. |
| `clientId` | `out string` | Output parameter that receives the generated client identifier. This value is public and is used by the client to identify itself. |
| `clientSecret` | `out string` | Output parameter that receives the generated client secret. Must be kept confidential and shared only with the client application. |

**Returns:** Returns `True` when the application is registered and the credentials are filled in; `False` when a duplicate `aName` already exists. (`bool`)

**Remarks**

Use `RegisterApp` during server configuration to declare every client application that is allowed to obtain tokens. By default the registered application accepts all grant types (authorization code, client credentials, password, device code) and a 1-hour access-token lifetime; those defaults can be adjusted through the `Apps` collection. Call UnRegisterApp to remove it.

### RegisterProvider

Registers an external identity provider (Google, GitHub, Microsoft, etc.) so the server can delegate federated sign-in to it.

```csharp
bool RegisterProvider(string aName, string aClientId, string aClientSecret, string aAuthorizeURL, string aTokenURL, string aScope, string aURL, string aCallbackURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Unique display name of the provider (for example, `'Google'`, `'GitHub'`, `'Microsoft'`). |
| `aClientId` | `string` | Client identifier issued to this server by the external identity provider. |
| `aClientSecret` | `string` | Client secret issued to this server by the external identity provider. Must be kept confidential. |
| `aAuthorizeURL` | `string` | Authorization endpoint of the external provider (where the user is redirected to sign in). |
| `aTokenURL` | `string` | Token endpoint of the external provider (where the authorization code is exchanged for an access token). |
| `aScope` | `string` | Space-separated list of scopes requested from the external provider (for example, `'openid email profile'`). |
| `aURL` | `string` | UserInfo/resource URL used to retrieve the authenticated user profile from the external provider. |
| `aCallbackURL` | `string` | Public callback URL on this server that the external provider should redirect to after user authorization. |

**Returns:** Returns `True` when the provider is added to the internal federation list; `False` when a provider with the same `aName` is already registered. (`bool`)

**Remarks**

Registered providers appear on the sign-in page rendered by the OAuth2 server so users can choose federated login. When a user picks a provider, the server redirects to `aAuthorizeURL`, then handles the callback on `aCallbackURL`, exchanges the code at `aTokenURL` and finally calls `aURL` to fetch the user profile. Call UnRegisterProvider or ClearProviders to remove entries.

### RemoveToken

Revokes a specific access token previously issued by the server.

```csharp
bool RemoveToken(string aToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToken` | `string` | The access token string to invalidate. It must match a token currently held in the server store. |

**Returns:** Returns `True` when the token is found and removed from the store; `False` when no matching token exists. (`bool`)

**Remarks**

After the token is removed, any subsequent request presenting it fails the IsOAuth2TokenValid check and the client is treated as unauthorized. Use RemoveTokenByRefreshToken when you only know the refresh token.

### RemoveTokenByRefreshToken

Revokes the token pair identified by its refresh token value.

```csharp
bool RemoveTokenByRefreshToken(string aRefreshToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aRefreshToken` | `string` | The refresh token whose associated token pair (access + refresh) should be removed from the server store. |

**Returns:** Returns `True` when a matching refresh token is found and the related entry is removed; `False` when no matching token exists. (`bool`)

**Remarks**

Convenient when handling revocation requests that only carry the refresh token (per RFC 7009). Equivalent to RemoveToken but looks up the entry by refresh token instead of access token.

### UnRegisterApp

Removes a previously registered OAuth 2.0 client application from the server.

```csharp
bool UnRegisterApp(string aName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Logical name of the application to remove. Must match the value used in RegisterApp. |

**Returns:** Returns `True` when the application is found and removed; `False` when no application with the supplied name exists. (`bool`)

**Remarks**

Removing the application invalidates future authorization requests that reference it, but does not automatically drop tokens already issued under that application. Call RemoveToken / RemoveTokenByRefreshToken when you also want to revoke existing tokens.

### UnRegisterProvider

Removes a previously registered external identity provider from the server.

```csharp
bool UnRegisterProvider(string aName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Unique name of the provider to remove (for example, `'Google'`). Must match the value used in RegisterProvider. |

**Returns:** Returns `True` when the provider is found and removed; `False` when no matching provider exists. (`bool`)

**Remarks**

After removal, the provider is no longer offered on the federated sign-in page and subsequent callbacks for that provider are rejected. Use ClearProviders to drop all providers at once.

