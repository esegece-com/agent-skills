# TsgcHTTP_OAuth2_Server_Provider

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This component allows you to integrate External OAuth2 Providers (like Azure AD, Google, Facebook.

This component allows you to integrate External OAuth2 Providers (like Azure AD, Google, Facebook...) in your server component (like an HTP server), so an user can login using the Azure AD credentials and if the authentication is successful, the HTTP server can provide access to protected resources.

The server components have a property called Authorization.OAuth.OAuth2Provider where you can assign an instance of TsgcHTTP_OAuth2_Server_Provider, so if Authentication is enabled and OAuh2Provider property is attached to OAuth2 Provider Server Component, the WebSocket and HTTP Requests require a Cookie / Bearer Token to be processed, if not the connection will be closed automatically.

```csharp
    OAuth2Provider = new TsgcHTTP_OAuth2_ServerProvider();
    Server.Authentication.Enabled = true;
    Server.Authentication.OAuth.OAuth2Provider = OAuth2Provider;
```

### Register OAuth2 Provider

Before the server is started, you must configure the OAuth2 Providers that the server will use to authenticate. Use the method **RegisterProvider** to configure the OAuth2 Providers, this method has the following parameters:

- **Name:** is the name of the provider, it can be any name, is just to identify the provider later.
- **ClientId:** is the public client Id, this value is provided by the OAuth2 Provider.
- **ClientSecret:** is the private client secret (must be keep confidential), this value is provided by the OAuth2 Provider.
- **AuthorizeURL:** is the URL where the OAuth2 client will redirect to login (the connection is using a web browser).
- **TokenURL:** is the URL the server will use to validate the token provided after a successful authorization (the connection is server to server).
- **Scope:** is the value of the scope/s.
- **URL:** is the URL of the HTTP Server that will be used to redirect to the Authorization URL.
- **CallbackURL:** is the URL configured in the OAuth2 Provider that will process the response sent from the OAuth2 server after a successful Authorization.

**Example:** to configure Azure AD, it requires a tenant-id which is added to the OAuth2 URLs, ClientId, ClientSecret, Scope and a CallbackURL.

RegisterProvider( 'azure', 'your-client-id', 'your-client-secret', 'https://login.microsoftonline.com/your-tenant-id/oauth2/v2.0/authorize', 'https://login.microsoftonline.com/your-tenant-id/oauth2/v2.0/token', 'user.read', '/login', 'https://localhost/callback' );

To delete an existing Provider, use the method **UnRegisterProvider**.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcHTTPOAuthApps Apps { get; set; }` | [TsgcHTTPOAuthApps](../types/TsgcHTTPOAuthApps.md) | |
| `string LastError { get; }` | `string` | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `TsgcHTTPOAuth2ServerProvider_Options OAuth2Options { get; set; }` | [TsgcHTTPOAuth2ServerProvider_Options](../types/TsgcHTTPOAuth2ServerProvider_Options.md) | Resource-server configuration: outbound HTTP client tuning, server-side cookie store and list of private endpoints that require a valid Bearer token. |
| `TsgcHTTPOAuthProviders Providers { get; set; }` | [TsgcHTTPOAuthProviders](../types/TsgcHTTPOAuthProviders.md) | |
| `bool QueueMessages { get; set; }` | `bool` | |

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
| `OnOAuth2BeforeRequest` | [TsgcHTTPOAuth2BeforeRequestEvent](../types/TsgcHTTPOAuth2BeforeRequestEvent.md) | Fires before the Resource Server processes any inbound HTTP request; lets the application inspect, rewrite or cancel the request before Bearer-token validation runs. |
| `OnOAuth2IsPrivateEndpoint` | [TsgcHTTPOAuth2IsPrivateEndpointEvent](../types/TsgcHTTPOAuth2IsPrivateEndpointEvent.md) | Fires when the Resource Server needs to decide whether a URL requires Bearer-token authentication; lets the application answer with a dynamic pattern match. |
| `OnOAuth2ProviderTokenUnknown` | [TsgcHTTPOAuth2ProviderTokenUnknownEvent](../types/TsgcHTTPOAuth2ProviderTokenUnknownEvent.md) | Fires after Bearer-token validation fails (missing, unknown or expired token), giving the application a chance to shape the 401 response sent back to the client. |
| `OnOAuth2ProviderTokenValid` | [TsgcHTTPOAuth2ProviderTokenValidEvent](../types/TsgcHTTPOAuth2ProviderTokenValidEvent.md) | Fires after the Resource Server successfully validates an inbound Bearer token, giving the application a chance to inspect the token and customize the response. |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcHTTPOAuth2ProviderToken AddToken(TsgcHTTPOAuthProvider aProvider, string aToken, string aScope, DateTime aExpires, string aRefreshToken)` | [TsgcHTTPOAuth2ProviderToken](../types/TsgcHTTPOAuth2ProviderToken.md) | Inserts an externally-issued access/refresh token into the Resource Server token cache so subsequent Bearer-token validations succeed without a round-trip to the external identity provider. |
| `void ClearProviders()` | `void` | Removes every external identity provider currently registered in the Resource Server federation list. |
| `string Delete(string aToken, string aURL, List<string> aHeaders, string aBody)` | `string` | Sends an HTTP DELETE request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session. |
| `string Delete(TsgcHTTPRequest aRequest, string aURL, List<string> aHeaders, string aBody)` | `string` | Sends an HTTP DELETE request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session. |
| `void Dispose()` | `void` | |
| `bool DoProcessHTTP(TsgcWSConnection aConnection, List<string> aHeaders)` | `bool` | Main HTTP pipeline hook that validates the Bearer token on inbound requests, dispatches provider login/callback URLs and enforces protection of private endpoints. |
| `string Get(string aToken, string aURL, List<string> aHeaders)` | `string` | Sends an HTTP GET request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session. |
| `string Get(TsgcHTTPRequest aRequest, string aURL, List<string> aHeaders)` | `string` | Sends an HTTP GET request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session. |
| `TsgcHTTPOAuthApp GetApp(string aName)` | [TsgcHTTPOAuthApp](../types/TsgcHTTPOAuthApp.md) | |
| `TsgcHTTPOAuthApp GetAppByClientId(string aClientId)` | [TsgcHTTPOAuthApp](../types/TsgcHTTPOAuthApp.md) | |
| `TsgcHTTPOAuthProvider GetProviderByCallbackRequest(List<string> aHeaders)` | [TsgcHTTPOAuthProvider](../types/TsgcHTTPOAuthProvider.md) | |
| `TsgcHTTPOAuthProvider GetProviderByLoginRequest(List<string> aHeaders)` | [TsgcHTTPOAuthProvider](../types/TsgcHTTPOAuthProvider.md) | |
| `bool IsOAuth2TokenValid(TsgcWSConnection aConnection, List<string> aHeaders)` | `bool` | Validates the Bearer token presented with an inbound request against the Resource Server cache, either by parsing the request headers or by taking the raw token string. |
| `bool IsOAuth2TokenValid(TsgcWSConnection aConnection, string aToken)` | `bool` | Validates the Bearer token presented with an inbound request against the Resource Server cache, either by parsing the request headers or by taking the raw token string. |
| `bool IsPrivateEndpoint(string aEndpoint)` | `bool` | Returns whether a given URL is flagged as private and therefore requires a valid Bearer token / session cookie to be served. |
| `string Patch(string aToken, string aURL, string aBody, List<string> aHeaders)` | `string` | Sends an HTTP PATCH request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session. |
| `string Patch(TsgcHTTPRequest aRequest, string aURL, string aBody, List<string> aHeaders)` | `string` | Sends an HTTP PATCH request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session. |
| `string Post(string aToken, string aURL, string aBody, List<string> aHeaders)` | `string` | Sends an HTTP POST request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session. |
| `string Post(TsgcHTTPRequest aRequest, string aURL, string aBody, List<string> aHeaders)` | `string` | Sends an HTTP POST request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session. |
| `string Put(string aToken, string aURL, string aBody, List<string> aHeaders)` | `string` | Sends an HTTP PUT request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session. |
| `string Put(TsgcHTTPRequest aRequest, string aURL, string aBody, List<string> aHeaders)` | `string` | Sends an HTTP PUT request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session. |
| `void QueueClear()` | `void` | |
| `bool RegisterApp(string aName, string aRedirectURI, out string clientId, out string clientSecret)` | `bool` | Registers an OAuth 2.0 client application on the Resource Server and returns its generated credentials. |
| `bool RegisterProvider(string aName, string aClientId, string aClientSecret, string aAuthorizeURL, string aTokenURL, string aScope, string aURL, string aCallbackURL)` | `bool` | Registers an external OAuth 2.0 identity provider (Azure AD, Google, Microsoft, Facebook, GitHub...) so the Resource Server can delegate user sign-in to it. |
| `bool RemoveToken(string aID)` | `bool` | Revokes a Bearer token currently held in the Resource Server cache, looking it up by the server-side session identifier. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `bool UnRegisterApp(string aName)` | `bool` | Removes a previously registered OAuth 2.0 client application from the Resource Server. |
| `bool UnRegisterProvider(string aName)` | `bool` | Removes a previously registered external identity provider from the Resource Server. |

## Method details

### AddToken

Inserts an externally-issued access/refresh token into the Resource Server token cache so subsequent Bearer-token validations succeed without a round-trip to the external identity provider.

```csharp
TsgcHTTPOAuth2ProviderToken AddToken(TsgcHTTPOAuthProvider aProvider, string aToken, string aScope, DateTime aExpires, string aRefreshToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aProvider` | `TsgcHTTPOAuthProvider` | External identity provider (Azure AD, Google, Microsoft, GitHub...) that issued the token. Must be one of the providers already registered via RegisterProvider. |
| `aToken` | `string` | The access token string that the server should accept as valid when presented in an `Authorization: Bearer` header. |
| `aScope` | `string` | OAuth 2.0 scope string associated with the token (space-separated list such as `'openid email profile'`). |
| `aExpires` | `DateTime` | Absolute expiration timestamp of the access token. Once `Now` exceeds this value the entry is treated as expired and Bearer-token validation fails. |
| `aRefreshToken` | `string` | Refresh token paired with the access token. Pass an empty string if the external provider does not issue refresh tokens for this flow. |

**Returns:** Returns the newly inserted token record, or the existing entry when the token was already cached. (`TsgcHTTPOAuth2ProviderToken`)

**Remarks**

Call `AddToken` after an out-of-band token exchange, or to pre-seed the cache on server startup when tokens were persisted across a restart. The method only updates the in-memory token table; it does not contact the external provider. After insertion, IsOAuth2TokenValid returns `True` for requests that present the same Bearer token.

### ClearProviders

Removes every external identity provider currently registered in the Resource Server federation list.

```csharp
void ClearProviders();
```

**Remarks**

Empties the internal `Providers` collection in a single call. After invoking this method, no external identity provider (Azure AD, Google, Microsoft, Facebook, GitHub...) is available to authenticate users, and login requests that land on the server will fail until RegisterProvider is called again. Typically used when reloading server configuration at runtime.

### Delete

Sends an HTTP DELETE request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session.

```csharp
string Delete(string aToken, string aURL, List<string> aHeaders, string aBody);
string Delete(TsgcHTTPRequest aRequest, string aURL, List<string> aHeaders, string aBody);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToken` | `string` | The Bearer access token previously obtained for the caller, without the `Bearer` prefix. Must match an entry added through AddToken or obtained through a successful authorization callback. |
| `aURL` | `string` | Absolute URL of the protected resource on the external provider to which the DELETE request is sent. |
| `aHeaders` | `List<string>` | Optional extra request headers appended after the automatic `Authorization`/`DPoP` headers; pass `nil` when no extras are needed. |
| `aBody` | `string` | Optional request body to accompany the DELETE (some APIs accept a JSON payload on DELETE). Pass an empty string for a bodiless call. |

**Returns:** Returns the raw HTTP response body received from the remote endpoint. (`string`)

**Remarks**

Use this overload when your code already holds the Bearer token explicitly (for example, after calling AddToken). The Resource Server opens an outbound connection using `OAuth2Options.HTTPClientOptions`, adds the `Authorization: Bearer` header and, when DPoP is configured, the matching proof header.

Use this overload inside an Indy `OnCommandGet` / `OnCommandOther` handler: the method resolves the token straight from the incoming `TIdHTTPRequestInfo`, removing the need to parse the `Authorization` header manually. The caller still owns the response shape and can forward the returned body to `AResponseInfo`.

### DoProcessHTTP

Main HTTP pipeline hook that validates the Bearer token on inbound requests, dispatches provider login/callback URLs and enforces protection of private endpoints.

```csharp
bool DoProcessHTTP(TsgcWSConnection aConnection, List<string> aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | The active HTTP connection that is serving the current request. Used to send the OAuth2 response (redirect to the identity provider, session cookie, `401 Unauthorized`, etc.). |
| `aHeaders` | `List<string>` | Raw request headers and request line. The method inspects the URL, Bearer token and session cookie to decide whether the request should be allowed, challenged or redirected to the external identity provider. |

**Returns:** Returns `True` when the request was fully handled by the component (login redirect, callback processing, `401` response) so the caller should stop further processing; returns `False` when the URL is public or the Bearer token is valid, so the caller can continue with the normal HTTP pipeline. (`bool`)

**Remarks**

This is the main HTTP pipeline hook of the Resource Server. When the component is attached to an HTTP server via `Authentication.OAuth.OAuth2Provider`, this method is called automatically on every inbound request: it raises OnOAuth2BeforeRequest, queries IsPrivateEndpoint (and the matching OnOAuth2IsPrivateEndpoint event), validates the Bearer token with IsOAuth2TokenValid, and redirects the browser to the external identity provider login URL when a protected resource is hit without a valid session. Only call `DoProcessHTTP` directly in advanced scenarios where you drive the HTTP pipeline yourself.

### Get

Sends an HTTP GET request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session.

```csharp
string Get(string aToken, string aURL, List<string> aHeaders);
string Get(TsgcHTTPRequest aRequest, string aURL, List<string> aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToken` | `string` | The Bearer access token previously obtained for the caller, without the `Bearer` prefix. Must match an entry added through AddToken or obtained through a successful authorization callback. |
| `aURL` | `string` | Absolute URL of the protected resource on the external provider to retrieve. |
| `aHeaders` | `List<string>` | Optional extra request headers appended after the automatic `Authorization`/`DPoP` headers; pass `nil` when no extras are needed. |

**Returns:** Returns the raw HTTP response body received from the remote endpoint. (`string`)

**Remarks**

Use this overload when your code already holds the Bearer token explicitly. The Resource Server opens an outbound connection using `OAuth2Options.HTTPClientOptions`, adds the `Authorization: Bearer` header and, when DPoP is configured, the matching proof header.

Use this overload inside an Indy `OnCommandGet` handler: the method resolves the caller's token straight from the incoming `TIdHTTPRequestInfo`, so you do not have to parse the `Authorization` header or the session cookie manually.

### IsOAuth2TokenValid

Validates the Bearer token presented with an inbound request against the Resource Server cache, either by parsing the request headers or by taking the raw token string.

```csharp
bool IsOAuth2TokenValid(TsgcWSConnection aConnection, List<string> aHeaders);
bool IsOAuth2TokenValid(TsgcWSConnection aConnection, string aToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | The connection on which the protected-resource request was received. |
| `aHeaders` | `List<string>` | Request headers. The method extracts the `Authorization: Bearer <token>` header, falls back to the OAuth2 session cookie configured in `OAuth2Options.Cookies`, and validates the resulting token against the internal cache. |
| `aToken` | `string` | The raw access-token string, already stripped of the `Bearer` prefix. |

**Returns:** Returns `True` when a valid, non-expired Bearer token / session cookie is present; `False` when the token is missing, malformed, unknown or expired. Returns `True` when the token exists in the Resource Server cache and is still valid; `False` otherwise. (`bool`)

**Remarks**

Use this overload from an HTTP pipeline hook where you hold the full header list. On success it fires OnOAuth2ProviderTokenValid; on failure it fires OnOAuth2ProviderTokenUnknown so you can shape the 401 response.

Use this overload when the token has already been extracted (for example, from a WebSocket sub-protocol handshake, a query-string parameter or a custom header). It is the low-level building block used by the first overload and by DoProcessHTTP.

### IsPrivateEndpoint

Returns whether a given URL is flagged as private and therefore requires a valid Bearer token / session cookie to be served.

```csharp
bool IsPrivateEndpoint(string aEndpoint);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aEndpoint` | `string` | The URL, or the path portion of the URL, to test. For example `'/api/orders'` or `'/public/index.html'`. |

**Returns:** Returns `True` when the URL matches one of the patterns in `OAuth2Options.PrivateEndpoints` or when the OnOAuth2IsPrivateEndpoint handler marks it as private; `False` when the URL is public. (`bool`)

**Remarks**

Called internally by DoProcessHTTP on every inbound request to decide whether the Bearer token has to be validated. You can call it yourself when you implement a custom HTTP pipeline and want the same gating logic. The method first consults the static list configured in `OAuth2Options.PrivateEndpoints`, then fires OnOAuth2IsPrivateEndpoint so the application can override the decision at runtime (for example, from a database).

### Patch

Sends an HTTP PATCH request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session.

```csharp
string Patch(string aToken, string aURL, string aBody, List<string> aHeaders);
string Patch(TsgcHTTPRequest aRequest, string aURL, string aBody, List<string> aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToken` | `string` | The Bearer access token previously obtained for the caller, without the `Bearer` prefix. Must match an entry added through AddToken or obtained through a successful authorization callback. |
| `aURL` | `string` | Absolute URL of the protected resource on the external provider to patch. |
| `aBody` | `string` | Request body to send with the PATCH (typically a JSON merge-patch or JSON-patch document). |
| `aHeaders` | `List<string>` | Optional extra request headers appended after the automatic `Authorization`/`DPoP` headers; pass `nil` when no extras are needed. |

**Returns:** Returns the raw HTTP response body received from the remote endpoint. (`string`)

**Remarks**

Use this overload when your code already holds the Bearer token explicitly. The Resource Server opens an outbound connection using `OAuth2Options.HTTPClientOptions`, adds the `Authorization: Bearer` header and, when DPoP is configured, the matching proof header.

Use this overload inside an Indy `OnCommandOther` handler to proxy a PATCH verb that the browser sent to your server. The method resolves the caller's token from the incoming `TIdHTTPRequestInfo`, so you do not have to parse the `Authorization` header or the session cookie manually.

### Post

Sends an HTTP POST request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session.

```csharp
string Post(string aToken, string aURL, string aBody, List<string> aHeaders);
string Post(TsgcHTTPRequest aRequest, string aURL, string aBody, List<string> aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToken` | `string` | The Bearer access token previously obtained for the caller, without the `Bearer` prefix. Must match an entry added through AddToken or obtained through a successful authorization callback. |
| `aURL` | `string` | Absolute URL of the protected resource on the external provider to which the POST request is sent. |
| `aBody` | `string` | Request body to send with the POST (form-encoded, JSON, XML...). The `Content-Type` must be supplied in `aHeaders` when different from the default. |
| `aHeaders` | `List<string>` | Optional extra request headers appended after the automatic `Authorization`/`DPoP` headers; pass `nil` when no extras are needed. |

**Returns:** Returns the raw HTTP response body received from the remote endpoint. (`string`)

**Remarks**

Use this overload when your code already holds the Bearer token explicitly. The Resource Server opens an outbound connection using `OAuth2Options.HTTPClientOptions`, adds the `Authorization: Bearer` header and, when DPoP is configured, the matching proof header.

Use this overload inside an Indy `OnCommandGet` / `OnCommandOther` handler to proxy a browser POST through the OAuth2 pipeline in one call, reusing the session token that the client already presented. The method does not write to `AResponseInfo`; forward the returned string yourself.

### Put

Sends an HTTP PUT request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session.

```csharp
string Put(string aToken, string aURL, string aBody, List<string> aHeaders);
string Put(TsgcHTTPRequest aRequest, string aURL, string aBody, List<string> aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToken` | `string` | The Bearer access token previously obtained for the caller, without the `Bearer` prefix. Must match an entry added through AddToken or obtained through a successful authorization callback. |
| `aURL` | `string` | Absolute URL of the protected resource on the external provider to replace. |
| `aBody` | `string` | Full replacement payload for the target resource (JSON, XML, binary, ...). |
| `aHeaders` | `List<string>` | Optional extra request headers appended after the automatic `Authorization`/`DPoP` headers; pass `nil` when no extras are needed. |

**Returns:** Returns the raw HTTP response body received from the remote endpoint. (`string`)

**Remarks**

Use this overload when your code already holds the Bearer token explicitly. PUT is used when the client supplies the full new representation of the resource; use Patch for partial updates.

Use this overload inside an Indy `OnCommandOther` handler to proxy a browser PUT through the OAuth2 pipeline; the method resolves the caller's token straight from the incoming request.

### RegisterApp

Registers an OAuth 2.0 client application on the Resource Server and returns its generated credentials.

```csharp
bool RegisterApp(string aName, string aRedirectURI, out string clientId, out string clientSecret);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Logical name of the application. Must be unique on this server and is used to correlate tokens with the app. |
| `aRedirectURI` | `string` | Redirect URI associated with the application; incoming authorization requests must supply a matching `redirect_uri`. |
| `clientId` | `out string` | Output parameter that receives the generated public client identifier. |
| `clientSecret` | `out string` | Output parameter that receives the generated client secret. Keep confidential. |

**Returns:** Returns `True` when the application is registered and the credentials are filled in; `False` when a duplicate `aName` already exists. (`bool`)

**Remarks**

Use `RegisterApp` during Resource Server configuration to declare every client application allowed to consume your protected API through this component. Call UnRegisterApp to remove it later.

### RegisterProvider

Registers an external OAuth 2.0 identity provider (Azure AD, Google, Microsoft, Facebook, GitHub...) so the Resource Server can delegate user sign-in to it.

```csharp
bool RegisterProvider(string aName, string aClientId, string aClientSecret, string aAuthorizeURL, string aTokenURL, string aScope, string aURL, string aCallbackURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Unique name of the provider (for example, `'azure'`, `'google'`, `'github'`). Used later to identify tokens issued through this provider. |
| `aClientId` | `string` | Public client identifier issued to this Resource Server by the external identity provider. |
| `aClientSecret` | `string` | Client secret issued to this Resource Server by the external identity provider. Keep confidential. |
| `aAuthorizeURL` | `string` | Authorization endpoint of the external provider, where the user's browser is redirected to sign in. |
| `aTokenURL` | `string` | Token endpoint of the external provider, where the server-to-server exchange of the authorization code for an access token takes place. |
| `aScope` | `string` | Space-separated list of scopes requested from the external provider (for example, `'user.read'` for Microsoft Graph). |
| `aURL` | `string` | URL on **this** HTTP server that triggers the redirect to `aAuthorizeURL` (for example, `'/login'`). |
| `aCallbackURL` | `string` | Callback URL registered at the external provider. The provider redirects the browser back to this URL with the authorization code, and the Resource Server handles the response automatically. |

**Returns:** Returns `True` when the provider is added to the internal list; `False` when a provider with the same `aName` is already registered. (`bool`)

**Remarks**

Configure every external identity provider before the HTTP server is started. When an unauthenticated user hits a private endpoint, the Resource Server redirects the browser to `aAuthorizeURL`; after the user signs in, the provider posts the code to `aCallbackURL`, the Resource Server exchanges it at `aTokenURL` and stores the resulting Bearer token in its cache. Call UnRegisterProvider or ClearProviders to remove entries.

### RemoveToken

Revokes a Bearer token currently held in the Resource Server cache, looking it up by the server-side session identifier.

```csharp
bool RemoveToken(string aID);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aID` | `string` | Session identifier stored in the OAuth2 cookie (or the internal token id). This is the public handle that maps to the private access token inside the Resource Server cache. |

**Returns:** Returns `True` when the matching entry is found and removed; `False` when no entry with that id exists. (`bool`)

**Remarks**

After the token is removed, any subsequent request that presents the same session cookie or Bearer token fails the IsOAuth2TokenValid check and the client is treated as unauthorized. Use this method to implement a logout endpoint or to drop stale sessions.

### UnRegisterApp

Removes a previously registered OAuth 2.0 client application from the Resource Server.

```csharp
bool UnRegisterApp(string aName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Logical name of the application to remove. Must match the value used in RegisterApp. |

**Returns:** Returns `True` when the application is found and removed; `False` when no application with the supplied name exists. (`bool`)

**Remarks**

Removing the application prevents further sessions from being opened on its behalf but does not automatically drop tokens already cached. Call RemoveToken when you also need to revoke existing sessions.

### UnRegisterProvider

Removes a previously registered external identity provider from the Resource Server.

```csharp
bool UnRegisterProvider(string aName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Unique name of the provider to remove (for example, `'azure'`). Must match the value used in RegisterProvider. |

**Returns:** Returns `True` when the provider is found and removed; `False` when no matching provider exists. (`bool`)

**Remarks**

After removal, the provider no longer accepts new sign-ins and subsequent callbacks that reference it are rejected. Use ClearProviders to drop every provider in one call.

