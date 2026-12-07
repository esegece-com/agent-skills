# TsgcHTTP_OAuth2_Server_Provider

unit: sgcHTTP
Edition: Enterprise

Add `sgcHTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

This component allows you to integrate External OAuth2 Providers (like Azure AD, Google, Facebook.

This component allows you to integrate External OAuth2 Providers (like Azure AD, Google, Facebook...) in your server component (like an HTP server), so an user can login using the Azure AD credentials and if the authentication is successful, the HTTP server can provide access to protected resources.

The server components have a property called Authorization.OAuth.OAuth2Provider where you can assign an instance of TsgcHTTP_OAuth2_Server_Provider, so if Authentication is enabled and OAuh2Provider property is attached to OAuth2 Provider Server Component, the WebSocket and HTTP Requests require a Cookie / Bearer Token to be processed, if not the connection will be closed automatically.

```pascal
    OAuth2Provider := TsgcHTTP_OAuth2_Server_Provider.Create(nil);
    Server.Authentication.Enabled := True;
    Server.Authentication.OAuth.OAuth2Provider := OAuth2Provider;
```

```cpp
    TsgcHTTP_OAuth2_Server_Provider *OAuth2Provider = new TsgcHTTP_OAuth2_Server_Provider(this);
    Server->Authentication->Enabled = true;
    Server->Authentication->OAuth->OAuth2Provider = OAuth2Provider;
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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OAuth2Options: TsgcHTTPOAuth2ServerProvider_Options` | [TsgcHTTPOAuth2ServerProvider_Options](../types/TsgcHTTPOAuth2ServerProvider_Options.md) | `__property TsgcHTTPOAuth2ServerProvider_Options * OAuth2Options;` | Resource-server configuration: outbound HTTP client tuning, server-side cookie store and list of private endpoints that require a valid Bearer token. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string exposing the sgcWebSockets library version. |
| `Apps: TsgcHTTPOAuthApps` | [TsgcHTTPOAuthApps](../types/TsgcHTTPOAuthApps.md) | `__property TsgcHTTPOAuthApps * Apps;` |  |
| `Providers: TsgcHTTPOAuthProviders` | [TsgcHTTPOAuthProviders](../types/TsgcHTTPOAuthProviders.md) | `__property TsgcHTTPOAuthProviders * Providers;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnOAuth2BeforeRequest: TsgcHTTPOAuth2BeforeRequestEvent` | [TsgcHTTPOAuth2BeforeRequestEvent](../types/TsgcHTTPOAuth2BeforeRequestEvent.md) | `__property TsgcHTTPOAuth2BeforeRequestEvent OnOAuth2BeforeRequest;` | Fires before the Resource Server processes any inbound HTTP request; lets the application inspect, rewrite or cancel the request before Bearer-token validation runs. |
| `OnOAuth2ProviderTokenValid: TsgcHTTPOAuth2ProviderTokenValidEvent` | [TsgcHTTPOAuth2ProviderTokenValidEvent](../types/TsgcHTTPOAuth2ProviderTokenValidEvent.md) | `__property TsgcHTTPOAuth2ProviderTokenValidEvent OnOAuth2ProviderTokenValid;` | Fires after the Resource Server successfully validates an inbound Bearer token, giving the application a chance to inspect the token and customize the response. |
| `OnOAuth2ProviderTokenUnknown: TsgcHTTPOAuth2ProviderTokenUnknownEvent` | [TsgcHTTPOAuth2ProviderTokenUnknownEvent](../types/TsgcHTTPOAuth2ProviderTokenUnknownEvent.md) | `__property TsgcHTTPOAuth2ProviderTokenUnknownEvent OnOAuth2ProviderTokenUnknown;` | Fires after Bearer-token validation fails (missing, unknown or expired token), giving the application a chance to shape the 401 response sent back to the client. |
| `OnOAuth2IsPrivateEndpoint: TsgcHTTPOAuth2IsPrivateEndpointEvent` | [TsgcHTTPOAuth2IsPrivateEndpointEvent](../types/TsgcHTTPOAuth2IsPrivateEndpointEvent.md) | `__property TsgcHTTPOAuth2IsPrivateEndpointEvent OnOAuth2IsPrivateEndpoint;` | Fires when the Resource Server needs to decide whether a URL requires Bearer-token authentication; lets the application answer with a dynamic pattern match. |

## Methods

Delphi

```pascal
function AddToken(const aProvider: TsgcHTTPOAuthProvider; const aToken, aScope: string; aExpires: TDateTime; const aRefreshToken: string): TsgcHTTPOAuth2ProviderToken;
function RemoveToken(const aID: String): Boolean;
function IsPrivateEndpoint(const aEndpoint: string): Boolean;
function DoProcessHTTP(const aConnection: TsgcWSConnection; const aHeaders: TStringList): Boolean;
function IsOAuth2TokenValid(const aConnection: TsgcWSConnection; const aHeaders: TStringList): Boolean;
function IsOAuth2TokenValid(const aConnection: TsgcWSConnection; const aToken: String): Boolean;
function Get(const aToken, aURL: String; const aHeaders: TStrings = nil): String;
function Get(const aRequestInfo: TIdHTTPRequestInfo; const aURL: String; const aHeaders: TStrings = nil): String;
function Post(const aToken, aURL, aBody: String; const aHeaders: TStrings = nil): String;
function Post(const aRequestInfo: TIdHTTPRequestInfo; const aURL, aBody: String; const aHeaders: TStrings = nil): String;
function Delete(const aToken, aURL: String; const aHeaders: TStrings = nil; const aBody: string = ''): String;
function Delete(const aRequestInfo: TIdHTTPRequestInfo; const aURL: String; const aHeaders: TStrings = nil; const aBody: string = ''): String;
function Patch(const aToken, aURL, aBody: String; const aHeaders: TStrings = nil): String;
function Patch(const aRequestInfo: TIdHTTPRequestInfo; const aURL, aBody: String; const aHeaders: TStrings = nil): String;
function Put(const aToken, aURL, aBody: String; const aHeaders: TStrings = nil): String;
function Put(const aRequestInfo: TIdHTTPRequestInfo; const aURL, aBody: String; const aHeaders: TStrings = nil): String;
function RegisterApp(const aName, aRedirectURI: String; var ClientId, ClientSecret: string): Boolean;
function UnRegisterApp(const aName: string): Boolean;
function GetApp(const aName: string): TsgcHTTPOAuthApp;
function GetAppByClientId(const aClientId: string): TsgcHTTPOAuthApp;
function RegisterProvider(const aName, aClientId, aClientSecret, aAuthorizeURL, aTokenURL, aScope, aURL, aCallbackURL: string): Boolean;
function UnRegisterProvider(const aName: string): Boolean;
function GetProviderByLoginRequest(const aHeaders: TStringList): TsgcHTTPOAuthProvider;
function GetProviderByCallbackRequest(const aHeaders: TStringList): TsgcHTTPOAuthProvider;
procedure ClearProviders;
```

C++Builder

```cpp
TsgcHTTPOAuth2ProviderToken * __fastcall AddToken(TsgcHTTPOAuthProvider * const aProvider, const UnicodeString aToken, const UnicodeString aScope, System::TDateTime aExpires, const UnicodeString aRefreshToken);
bool __fastcall RemoveToken(const UnicodeString aID);
bool __fastcall IsPrivateEndpoint(const UnicodeString aEndpoint);
bool __fastcall DoProcessHTTP(TsgcWSConnection * const aConnection, TStringList * const aHeaders);
bool __fastcall IsOAuth2TokenValid(TsgcWSConnection * const aConnection, TStringList * const aHeaders);
bool __fastcall IsOAuth2TokenValid(TsgcWSConnection * const aConnection, const UnicodeString aToken);
UnicodeString __fastcall Get(const UnicodeString aToken, const UnicodeString aURL, TStrings * const aHeaders = nil);
UnicodeString __fastcall Get(TIdHTTPRequestInfo * const aRequestInfo, const UnicodeString aURL, TStrings * const aHeaders = nil);
UnicodeString __fastcall Post(const UnicodeString aToken, const UnicodeString aURL, const UnicodeString aBody, TStrings * const aHeaders = nil);
UnicodeString __fastcall Post(TIdHTTPRequestInfo * const aRequestInfo, const UnicodeString aURL, const UnicodeString aBody, TStrings * const aHeaders = nil);
UnicodeString __fastcall Delete(const UnicodeString aToken, const UnicodeString aURL, TStrings * const aHeaders = nil, const UnicodeString aBody = '');
UnicodeString __fastcall Delete(TIdHTTPRequestInfo * const aRequestInfo, const UnicodeString aURL, TStrings * const aHeaders = nil, const UnicodeString aBody = '');
UnicodeString __fastcall Patch(const UnicodeString aToken, const UnicodeString aURL, const UnicodeString aBody, TStrings * const aHeaders = nil);
UnicodeString __fastcall Patch(TIdHTTPRequestInfo * const aRequestInfo, const UnicodeString aURL, const UnicodeString aBody, TStrings * const aHeaders = nil);
UnicodeString __fastcall Put(const UnicodeString aToken, const UnicodeString aURL, const UnicodeString aBody, TStrings * const aHeaders = nil);
UnicodeString __fastcall Put(TIdHTTPRequestInfo * const aRequestInfo, const UnicodeString aURL, const UnicodeString aBody, TStrings * const aHeaders = nil);
bool __fastcall RegisterApp(const UnicodeString aName, const UnicodeString aRedirectURI, UnicodeString &ClientId, UnicodeString &ClientSecret);
bool __fastcall UnRegisterApp(const UnicodeString aName);
TsgcHTTPOAuthApp * __fastcall GetApp(const UnicodeString aName);
TsgcHTTPOAuthApp * __fastcall GetAppByClientId(const UnicodeString aClientId);
bool __fastcall RegisterProvider(const UnicodeString aName, const UnicodeString aClientId, const UnicodeString aClientSecret, const UnicodeString aAuthorizeURL, const UnicodeString aTokenURL, const UnicodeString aScope, const UnicodeString aURL, const UnicodeString aCallbackURL);
bool __fastcall UnRegisterProvider(const UnicodeString aName);
TsgcHTTPOAuthProvider * __fastcall GetProviderByLoginRequest(TStringList * const aHeaders);
TsgcHTTPOAuthProvider * __fastcall GetProviderByCallbackRequest(TStringList * const aHeaders);
void __fastcall ClearProviders();
```

| Methods | Description |
| --- | --- |
| `AddToken` | Inserts an externally-issued access/refresh token into the Resource Server token cache so subsequent Bearer-token validations succeed without a round-trip to the external identity provider. |
| `RemoveToken` | Revokes a Bearer token currently held in the Resource Server cache, looking it up by the server-side session identifier. |
| `IsPrivateEndpoint` | Returns whether a given URL is flagged as private and therefore requires a valid Bearer token / session cookie to be served. |
| `DoProcessHTTP` | Main HTTP pipeline hook that validates the Bearer token on inbound requests, dispatches provider login/callback URLs and enforces protection of private endpoints. |
| `IsOAuth2TokenValid` | Validates the Bearer token presented with an inbound request against the Resource Server cache, either by parsing the request headers or by taking the raw token string. |
| `Get` | Sends an HTTP GET request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session. |
| `Post` | Sends an HTTP POST request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session. |
| `Delete` | Sends an HTTP DELETE request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session. |
| `Patch` | Sends an HTTP PATCH request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session. |
| `Put` | Sends an HTTP PUT request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session. |
| `RegisterApp` | Registers an OAuth 2.0 client application on the Resource Server and returns its generated credentials. |
| `UnRegisterApp` | Removes a previously registered OAuth 2.0 client application from the Resource Server. |
| `RegisterProvider` | Registers an external OAuth 2.0 identity provider (Azure AD, Google, Microsoft, Facebook, GitHub...) so the Resource Server can delegate user sign-in to it. |
| `UnRegisterProvider` | Removes a previously registered external identity provider from the Resource Server. |
| `ClearProviders` | Removes every external identity provider currently registered in the Resource Server federation list. |

## Method details

### AddToken

Inserts an externally-issued access/refresh token into the Resource Server token cache so subsequent Bearer-token validations succeed without a round-trip to the external identity provider.

```pascal
function AddToken(const aProvider: TsgcHTTPOAuthProvider; const aToken, aScope: string; aExpires: TDateTime; const aRefreshToken: string): TsgcHTTPOAuth2ProviderToken;
```

```cpp
TsgcHTTPOAuth2ProviderToken * __fastcall AddToken(TsgcHTTPOAuthProvider * const aProvider, const UnicodeString aToken, const UnicodeString aScope, System::TDateTime aExpires, const UnicodeString aRefreshToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aProvider` | `const TsgcHTTPOAuthProvider` | External identity provider (Azure AD, Google, Microsoft, GitHub...) that issued the token. Must be one of the providers already registered via RegisterProvider. |
| `aToken` | `const string` | The access token string that the server should accept as valid when presented in an `Authorization: Bearer` header. |
| `aScope` | `const string` | OAuth 2.0 scope string associated with the token (space-separated list such as `'openid email profile'`). |
| `aExpires` | `TDateTime` | Absolute expiration timestamp of the access token. Once `Now` exceeds this value the entry is treated as expired and Bearer-token validation fails. |
| `aRefreshToken` | `const string` | Refresh token paired with the access token. Pass an empty string if the external provider does not issue refresh tokens for this flow. |

**Returns:** Returns the newly inserted token record, or the existing entry when the token was already cached. (`TsgcHTTPOAuth2ProviderToken`)

**Remarks**

Call `AddToken` after an out-of-band token exchange, or to pre-seed the cache on server startup when tokens were persisted across a restart. The method only updates the in-memory token table; it does not contact the external provider. After insertion, IsOAuth2TokenValid returns `True` for requests that present the same Bearer token.

**Example**

```pascal
var
  vProvider: TsgcHTTPOAuthProvider;
begin
  vProvider := OAuth2Provider.Providers.Provider['azure'];
  OAuth2Provider.AddToken(vProvider, 'eyJhbGciOi...accesstoken',
    'user.read', Now + EncodeTime(1, 0, 0, 0), 'def456refreshtoken');
end;
```

### RemoveToken

Revokes a Bearer token currently held in the Resource Server cache, looking it up by the server-side session identifier.

```pascal
function RemoveToken(const aID: String): Boolean;
```

```cpp
bool __fastcall RemoveToken(const UnicodeString aID);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aID` | `const String` | Session identifier stored in the OAuth2 cookie (or the internal token id). This is the public handle that maps to the private access token inside the Resource Server cache. |

**Returns:** Returns `True` when the matching entry is found and removed; `False` when no entry with that id exists. (`Boolean`)

**Remarks**

After the token is removed, any subsequent request that presents the same session cookie or Bearer token fails the IsOAuth2TokenValid check and the client is treated as unauthorized. Use this method to implement a logout endpoint or to drop stale sessions.

**Example**

```pascal
// Logout: invalidate the session token linked to the current cookie
if OAuth2Provider.RemoveToken(vSessionID) then
  WriteLn('Session revoked');
```

### IsPrivateEndpoint

Returns whether a given URL is flagged as private and therefore requires a valid Bearer token / session cookie to be served.

```pascal
function IsPrivateEndpoint(const aEndpoint: string): Boolean;
```

```cpp
bool __fastcall IsPrivateEndpoint(const UnicodeString aEndpoint);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aEndpoint` | `const string` | The URL, or the path portion of the URL, to test. For example `'/api/orders'` or `'/public/index.html'`. |

**Returns:** Returns `True` when the URL matches one of the patterns in `OAuth2Options.PrivateEndpoints` or when the OnOAuth2IsPrivateEndpoint handler marks it as private; `False` when the URL is public. (`Boolean`)

**Remarks**

Called internally by DoProcessHTTP on every inbound request to decide whether the Bearer token has to be validated. You can call it yourself when you implement a custom HTTP pipeline and want the same gating logic. The method first consults the static list configured in `OAuth2Options.PrivateEndpoints`, then fires OnOAuth2IsPrivateEndpoint so the application can override the decision at runtime (for example, from a database).

**Example**

```pascal
// Decide at runtime whether the Bearer token must be validated
if OAuth2Provider.IsPrivateEndpoint(Request.URI) then
  if not OAuth2Provider.IsOAuth2TokenValid(Connection, Request.RawHeaders) then
    Response.ResponseNo := 401;
```

### DoProcessHTTP

Main HTTP pipeline hook that validates the Bearer token on inbound requests, dispatches provider login/callback URLs and enforces protection of private endpoints.

```pascal
function DoProcessHTTP(const aConnection: TsgcWSConnection; const aHeaders: TStringList): Boolean;
```

```cpp
bool __fastcall DoProcessHTTP(TsgcWSConnection * const aConnection, TStringList * const aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `const TsgcWSConnection` | The active HTTP connection that is serving the current request. Used to send the OAuth2 response (redirect to the identity provider, session cookie, `401 Unauthorized`, etc.). |
| `aHeaders` | `const TStringList` | Raw request headers and request line. The method inspects the URL, Bearer token and session cookie to decide whether the request should be allowed, challenged or redirected to the external identity provider. |

**Returns:** Returns `True` when the request was fully handled by the component (login redirect, callback processing, `401` response) so the caller should stop further processing; returns `False` when the URL is public or the Bearer token is valid, so the caller can continue with the normal HTTP pipeline. (`Boolean`)

**Remarks**

This is the main HTTP pipeline hook of the Resource Server. When the component is attached to an HTTP server via `Authentication.OAuth.OAuth2Provider`, this method is called automatically on every inbound request: it raises OnOAuth2BeforeRequest, queries IsPrivateEndpoint (and the matching OnOAuth2IsPrivateEndpoint event), validates the Bearer token with IsOAuth2TokenValid, and redirects the browser to the external identity provider login URL when a protected resource is hit without a valid session. Only call `DoProcessHTTP` directly in advanced scenarios where you drive the HTTP pipeline yourself.

**Example**

```pascal
// Advanced: run the OAuth2 Provider gate from a custom HTTP pipeline
procedure TMyServer.OnCommandGet(aConnection: TsgcWSConnection; aHeaders: TStringList);
begin
  if OAuth2Provider.DoProcessHTTP(aConnection, aHeaders) then Exit; // handled
  // ... your own routing for authenticated users
end;
```

### IsOAuth2TokenValid

Validates the Bearer token presented with an inbound request against the Resource Server cache, either by parsing the request headers or by taking the raw token string.

```pascal
function IsOAuth2TokenValid(const aConnection: TsgcWSConnection; const aHeaders: TStringList): Boolean;
function IsOAuth2TokenValid(const aConnection: TsgcWSConnection; const aToken: String): Boolean;
```

```cpp
bool __fastcall IsOAuth2TokenValid(TsgcWSConnection * const aConnection, TStringList * const aHeaders);
bool __fastcall IsOAuth2TokenValid(TsgcWSConnection * const aConnection, const UnicodeString aToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `const TsgcWSConnection` | The connection on which the protected-resource request was received. |
| `aHeaders` | `const TStringList` | Request headers. The method extracts the `Authorization: Bearer <token>` header, falls back to the OAuth2 session cookie configured in `OAuth2Options.Cookies`, and validates the resulting token against the internal cache. |
| `aToken` | `const String` | The raw access-token string, already stripped of the `Bearer` prefix. |

**Returns:** Returns `True` when a valid, non-expired Bearer token / session cookie is present; `False` when the token is missing, malformed, unknown or expired. (`Boolean`)

**Remarks**

Use this overload from an HTTP pipeline hook where you hold the full header list. On success it fires OnOAuth2ProviderTokenValid; on failure it fires OnOAuth2ProviderTokenUnknown so you can shape the 401 response.

Use this overload when the token has already been extracted (for example, from a WebSocket sub-protocol handshake, a query-string parameter or a custom header). It is the low-level building block used by the first overload and by DoProcessHTTP.

**Example**

```pascal
// Gate an inbound request using the request headers
if not OAuth2Provider.IsOAuth2TokenValid(Connection, Request.RawHeaders) then
  Response.ResponseNo := 401;
```

```pascal
// Validate a token extracted from a non-standard location
if not OAuth2Provider.IsOAuth2TokenValid(Connection, vTokenFromQueryString) then
  Connection.Disconnect;
```

### Get

Sends an HTTP GET request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session.

```pascal
function Get(const aToken, aURL: String; const aHeaders: TStrings = nil): String;
function Get(const aRequestInfo: TIdHTTPRequestInfo; const aURL: String; const aHeaders: TStrings = nil): String;
```

```cpp
UnicodeString __fastcall Get(const UnicodeString aToken, const UnicodeString aURL, TStrings * const aHeaders = nil);
UnicodeString __fastcall Get(TIdHTTPRequestInfo * const aRequestInfo, const UnicodeString aURL, TStrings * const aHeaders = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToken` | `const String` | The Bearer access token previously obtained for the caller, without the `Bearer` prefix. Must match an entry added through AddToken or obtained through a successful authorization callback. |
| `aURL` | `const String` | Absolute URL of the protected resource on the external provider to retrieve. |
| `aHeaders` | `const TStrings` | Optional extra request headers appended after the automatic `Authorization`/`DPoP` headers; pass `nil` when no extras are needed. |
| `aRequestInfo` | `const TIdHTTPRequestInfo` | The inbound Indy HTTP request object. The server extracts the Bearer token from its `Authorization` header or the OAuth2 session cookie and uses it to sign the outbound GET. |

**Returns:** Returns the raw HTTP response body received from the remote endpoint. (`String`)

**Remarks**

Use this overload when your code already holds the Bearer token explicitly. The Resource Server opens an outbound connection using `OAuth2Options.HTTPClientOptions`, adds the `Authorization: Bearer` header and, when DPoP is configured, the matching proof header.

Use this overload inside an Indy `OnCommandGet` handler: the method resolves the caller's token straight from the incoming `TIdHTTPRequestInfo`, so you do not have to parse the `Authorization` header or the session cookie manually.

**Example**

```pascal
// GET a resource using a known Bearer token
vResponse := OAuth2Provider.Get('eyJhbGciOi...accesstoken',
  'https://graph.microsoft.com/v1.0/me');
```

```pascal
// Proxy a GET from an Indy request directly through the OAuth2 pipeline
vResponse := OAuth2Provider.Get(ARequestInfo,
  'https://graph.microsoft.com/v1.0/me');
AResponseInfo.ContentText := vResponse;
```

### Post

Sends an HTTP POST request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session.

```pascal
function Post(const aToken, aURL, aBody: String; const aHeaders: TStrings = nil): String;
function Post(const aRequestInfo: TIdHTTPRequestInfo; const aURL, aBody: String; const aHeaders: TStrings = nil): String;
```

```cpp
UnicodeString __fastcall Post(const UnicodeString aToken, const UnicodeString aURL, const UnicodeString aBody, TStrings * const aHeaders = nil);
UnicodeString __fastcall Post(TIdHTTPRequestInfo * const aRequestInfo, const UnicodeString aURL, const UnicodeString aBody, TStrings * const aHeaders = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToken` | `const String` | The Bearer access token previously obtained for the caller, without the `Bearer` prefix. Must match an entry added through AddToken or obtained through a successful authorization callback. |
| `aURL` | `const String` | Absolute URL of the protected resource on the external provider to which the POST request is sent. |
| `aBody` | `const String` | Request body to send with the POST (form-encoded, JSON, XML...). The `Content-Type` must be supplied in `aHeaders` when different from the default. |
| `aHeaders` | `const TStrings` | Optional extra request headers appended after the automatic `Authorization`/`DPoP` headers; pass `nil` when no extras are needed. |
| `aRequestInfo` | `const TIdHTTPRequestInfo` | The inbound Indy HTTP request object. The server extracts the Bearer token from its `Authorization` header or the OAuth2 session cookie and uses it to sign the outbound POST. |

**Returns:** Returns the raw HTTP response body received from the remote endpoint. (`String`)

**Remarks**

Use this overload when your code already holds the Bearer token explicitly. The Resource Server opens an outbound connection using `OAuth2Options.HTTPClientOptions`, adds the `Authorization: Bearer` header and, when DPoP is configured, the matching proof header.

Use this overload inside an Indy `OnCommandGet` / `OnCommandOther` handler to proxy a browser POST through the OAuth2 pipeline in one call, reusing the session token that the client already presented. The method does not write to `AResponseInfo`; forward the returned string yourself.

**Example**

```pascal
// POST a JSON payload using a known Bearer token
vResponse := OAuth2Provider.Post('eyJhbGciOi...accesstoken',
  'https://api.example.com/v1/items',
  '{ "name": "widget" }');
```

```pascal
// Proxy a POST from an Indy request directly through the OAuth2 pipeline
vResponse := OAuth2Provider.Post(ARequestInfo,
  'https://api.example.com/v1/items', ARequestInfo.PostStream.DataString);
AResponseInfo.ContentText := vResponse;
```

### Delete

Sends an HTTP DELETE request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session.

```pascal
function Delete(const aToken, aURL: String; const aHeaders: TStrings = nil; const aBody: string = ''): String;
function Delete(const aRequestInfo: TIdHTTPRequestInfo; const aURL: String; const aHeaders: TStrings = nil; const aBody: string = ''): String;
```

```cpp
UnicodeString __fastcall Delete(const UnicodeString aToken, const UnicodeString aURL, TStrings * const aHeaders = nil, const UnicodeString aBody = '');
UnicodeString __fastcall Delete(TIdHTTPRequestInfo * const aRequestInfo, const UnicodeString aURL, TStrings * const aHeaders = nil, const UnicodeString aBody = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToken` | `const String` | The Bearer access token previously obtained for the caller, without the `Bearer` prefix. Must match an entry added through AddToken or obtained through a successful authorization callback. |
| `aURL` | `const String` | Absolute URL of the protected resource on the external provider to which the DELETE request is sent. |
| `aHeaders` | `const TStrings` | Optional extra request headers appended after the automatic `Authorization`/`DPoP` headers; pass `nil` when no extras are needed. |
| `aBody` | `const string` | Optional request body to accompany the DELETE (some APIs accept a JSON payload on DELETE). Pass an empty string for a bodiless call. |
| `aRequestInfo` | `const TIdHTTPRequestInfo` | The inbound Indy HTTP request object. The server extracts the Bearer token from its `Authorization` header or the OAuth2 session cookie and uses it to sign the outbound DELETE. |

**Returns:** Returns the raw HTTP response body received from the remote endpoint. (`String`)

**Remarks**

Use this overload when your code already holds the Bearer token explicitly (for example, after calling AddToken). The Resource Server opens an outbound connection using `OAuth2Options.HTTPClientOptions`, adds the `Authorization: Bearer` header and, when DPoP is configured, the matching proof header.

Use this overload inside an Indy `OnCommandGet` / `OnCommandOther` handler: the method resolves the token straight from the incoming `TIdHTTPRequestInfo`, removing the need to parse the `Authorization` header manually. The caller still owns the response shape and can forward the returned body to `AResponseInfo`.

**Example**

```pascal
// DELETE a resource using a known Bearer token
vResponse := OAuth2Provider.Delete('eyJhbGciOi...accesstoken',
  'https://api.example.com/v1/items/42');
```

```pascal
// Proxy a DELETE from an Indy request directly through the OAuth2 pipeline
vResponse := OAuth2Provider.Delete(ARequestInfo,
  'https://api.example.com/v1/items/42');
AResponseInfo.ContentText := vResponse;
```

### Patch

Sends an HTTP PATCH request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session.

```pascal
function Patch(const aToken, aURL, aBody: String; const aHeaders: TStrings = nil): String;
function Patch(const aRequestInfo: TIdHTTPRequestInfo; const aURL, aBody: String; const aHeaders: TStrings = nil): String;
```

```cpp
UnicodeString __fastcall Patch(const UnicodeString aToken, const UnicodeString aURL, const UnicodeString aBody, TStrings * const aHeaders = nil);
UnicodeString __fastcall Patch(TIdHTTPRequestInfo * const aRequestInfo, const UnicodeString aURL, const UnicodeString aBody, TStrings * const aHeaders = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToken` | `const String` | The Bearer access token previously obtained for the caller, without the `Bearer` prefix. Must match an entry added through AddToken or obtained through a successful authorization callback. |
| `aURL` | `const String` | Absolute URL of the protected resource on the external provider to patch. |
| `aBody` | `const String` | Request body to send with the PATCH (typically a JSON merge-patch or JSON-patch document). |
| `aHeaders` | `const TStrings` | Optional extra request headers appended after the automatic `Authorization`/`DPoP` headers; pass `nil` when no extras are needed. |
| `aRequestInfo` | `const TIdHTTPRequestInfo` | The inbound Indy HTTP request object. The server extracts the Bearer token from its `Authorization` header or the OAuth2 session cookie and uses it to sign the outbound PATCH. |

**Returns:** Returns the raw HTTP response body received from the remote endpoint. (`String`)

**Remarks**

Use this overload when your code already holds the Bearer token explicitly. The Resource Server opens an outbound connection using `OAuth2Options.HTTPClientOptions`, adds the `Authorization: Bearer` header and, when DPoP is configured, the matching proof header.

Use this overload inside an Indy `OnCommandOther` handler to proxy a PATCH verb that the browser sent to your server. The method resolves the caller's token from the incoming `TIdHTTPRequestInfo`, so you do not have to parse the `Authorization` header or the session cookie manually.

**Example**

```pascal
// PATCH a resource using a known Bearer token
vResponse := OAuth2Provider.Patch('eyJhbGciOi...accesstoken',
  'https://api.example.com/v1/items/42',
  '{ "status": "closed" }');
```

```pascal
// Proxy a PATCH from an Indy request directly through the OAuth2 pipeline
vResponse := OAuth2Provider.Patch(ARequestInfo,
  'https://api.example.com/v1/items/42', ARequestInfo.FormParams);
AResponseInfo.ContentText := vResponse;
```

### Put

Sends an HTTP PUT request to a remote URL through the Resource Server OAuth2 pipeline, injecting the Bearer token (and DPoP proof when enabled) that matches the caller's session.

```pascal
function Put(const aToken, aURL, aBody: String; const aHeaders: TStrings = nil): String;
function Put(const aRequestInfo: TIdHTTPRequestInfo; const aURL, aBody: String; const aHeaders: TStrings = nil): String;
```

```cpp
UnicodeString __fastcall Put(const UnicodeString aToken, const UnicodeString aURL, const UnicodeString aBody, TStrings * const aHeaders = nil);
UnicodeString __fastcall Put(TIdHTTPRequestInfo * const aRequestInfo, const UnicodeString aURL, const UnicodeString aBody, TStrings * const aHeaders = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToken` | `const String` | The Bearer access token previously obtained for the caller, without the `Bearer` prefix. Must match an entry added through AddToken or obtained through a successful authorization callback. |
| `aURL` | `const String` | Absolute URL of the protected resource on the external provider to replace. |
| `aBody` | `const String` | Full replacement payload for the target resource (JSON, XML, binary, ...). |
| `aHeaders` | `const TStrings` | Optional extra request headers appended after the automatic `Authorization`/`DPoP` headers; pass `nil` when no extras are needed. |
| `aRequestInfo` | `const TIdHTTPRequestInfo` | The inbound Indy HTTP request object. The server extracts the Bearer token from its `Authorization` header or the OAuth2 session cookie and uses it to sign the outbound PUT. |

**Returns:** Returns the raw HTTP response body received from the remote endpoint. (`String`)

**Remarks**

Use this overload when your code already holds the Bearer token explicitly. PUT is used when the client supplies the full new representation of the resource; use Patch for partial updates.

Use this overload inside an Indy `OnCommandOther` handler to proxy a browser PUT through the OAuth2 pipeline; the method resolves the caller's token straight from the incoming request.

**Example**

```pascal
// PUT the full JSON representation of an item
vResponse := OAuth2Provider.Put('eyJhbGciOi...accesstoken',
  'https://api.example.com/v1/items/42',
  '{ "name": "widget", "price": 19.99 }');
```

```pascal
// Proxy a PUT from an Indy request directly through the OAuth2 pipeline
vResponse := OAuth2Provider.Put(ARequestInfo,
  'https://api.example.com/v1/items/42', ARequestInfo.PostStream.DataString);
AResponseInfo.ContentText := vResponse;
```

### RegisterApp

Registers an OAuth 2.0 client application on the Resource Server and returns its generated credentials.

```pascal
function RegisterApp(const aName, aRedirectURI: String; var ClientId, ClientSecret: string): Boolean;
```

```cpp
bool __fastcall RegisterApp(const UnicodeString aName, const UnicodeString aRedirectURI, UnicodeString &ClientId, UnicodeString &ClientSecret);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const String` | Logical name of the application. Must be unique on this server and is used to correlate tokens with the app. |
| `aRedirectURI` | `const String` | Redirect URI associated with the application; incoming authorization requests must supply a matching `redirect_uri`. |
| `ClientId` | `var string` | Output parameter that receives the generated public client identifier. |
| `ClientSecret` | `var string` | Output parameter that receives the generated client secret. Keep confidential. |

**Returns:** Returns `True` when the application is registered and the credentials are filled in; `False` when a duplicate `aName` already exists. (`Boolean`)

**Remarks**

Use `RegisterApp` during Resource Server configuration to declare every client application allowed to consume your protected API through this component. Call UnRegisterApp to remove it later.

**Example**

```pascal
var
  vClientId, vClientSecret: string;
begin
  if OAuth2Provider.RegisterApp('MyApp', 'http://127.0.0.1:8080',
    vClientId, vClientSecret) then
    WriteLn(Format('Client registered: %s / %s', [vClientId, vClientSecret]));
end;
```

### UnRegisterApp

Removes a previously registered OAuth 2.0 client application from the Resource Server.

```pascal
function UnRegisterApp(const aName: string): Boolean;
```

```cpp
bool __fastcall UnRegisterApp(const UnicodeString aName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const string` | Logical name of the application to remove. Must match the value used in RegisterApp. |

**Returns:** Returns `True` when the application is found and removed; `False` when no application with the supplied name exists. (`Boolean`)

**Remarks**

Removing the application prevents further sessions from being opened on its behalf but does not automatically drop tokens already cached. Call RemoveToken when you also need to revoke existing sessions.

**Example**

```pascal
// Drop an application at runtime
OAuth2Provider.UnRegisterApp('MyApp');
```

### RegisterProvider

Registers an external OAuth 2.0 identity provider (Azure AD, Google, Microsoft, Facebook, GitHub...) so the Resource Server can delegate user sign-in to it.

```pascal
function RegisterProvider(const aName, aClientId, aClientSecret, aAuthorizeURL, aTokenURL, aScope, aURL, aCallbackURL: string): Boolean;
```

```cpp
bool __fastcall RegisterProvider(const UnicodeString aName, const UnicodeString aClientId, const UnicodeString aClientSecret, const UnicodeString aAuthorizeURL, const UnicodeString aTokenURL, const UnicodeString aScope, const UnicodeString aURL, const UnicodeString aCallbackURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const string` | Unique name of the provider (for example, `'azure'`, `'google'`, `'github'`). Used later to identify tokens issued through this provider. |
| `aClientId` | `const string` | Public client identifier issued to this Resource Server by the external identity provider. |
| `aClientSecret` | `const string` | Client secret issued to this Resource Server by the external identity provider. Keep confidential. |
| `aAuthorizeURL` | `const string` | Authorization endpoint of the external provider, where the user's browser is redirected to sign in. |
| `aTokenURL` | `const string` | Token endpoint of the external provider, where the server-to-server exchange of the authorization code for an access token takes place. |
| `aScope` | `const string` | Space-separated list of scopes requested from the external provider (for example, `'user.read'` for Microsoft Graph). |
| `aURL` | `const string` | URL on **this** HTTP server that triggers the redirect to `aAuthorizeURL` (for example, `'/login'`). |
| `aCallbackURL` | `const string` | Callback URL registered at the external provider. The provider redirects the browser back to this URL with the authorization code, and the Resource Server handles the response automatically. |

**Returns:** Returns `True` when the provider is added to the internal list; `False` when a provider with the same `aName` is already registered. (`Boolean`)

**Remarks**

Configure every external identity provider before the HTTP server is started. When an unauthenticated user hits a private endpoint, the Resource Server redirects the browser to `aAuthorizeURL`; after the user signs in, the provider posts the code to `aCallbackURL`, the Resource Server exchanges it at `aTokenURL` and stores the resulting Bearer token in its cache. Call UnRegisterProvider or ClearProviders to remove entries.

**Example**

```pascal
// Register Azure AD as the external identity provider
OAuth2Provider.RegisterProvider(
  'azure',
  'your-client-id',
  'your-client-secret',
  'https://login.microsoftonline.com/your-tenant-id/oauth2/v2.0/authorize',
  'https://login.microsoftonline.com/your-tenant-id/oauth2/v2.0/token',
  'user.read',
  '/login',
  'https://localhost/callback');
```

### UnRegisterProvider

Removes a previously registered external identity provider from the Resource Server.

```pascal
function UnRegisterProvider(const aName: string): Boolean;
```

```cpp
bool __fastcall UnRegisterProvider(const UnicodeString aName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const string` | Unique name of the provider to remove (for example, `'azure'`). Must match the value used in RegisterProvider. |

**Returns:** Returns `True` when the provider is found and removed; `False` when no matching provider exists. (`Boolean`)

**Remarks**

After removal, the provider no longer accepts new sign-ins and subsequent callbacks that reference it are rejected. Use ClearProviders to drop every provider in one call.

**Example**

```pascal
// Disable Azure AD federated login
OAuth2Provider.UnRegisterProvider('azure');
```

### ClearProviders

Removes every external identity provider currently registered in the Resource Server federation list.

```pascal
procedure ClearProviders;
```

```cpp
void __fastcall ClearProviders();
```

**Remarks**

Empties the internal `Providers` collection in a single call. After invoking this method, no external identity provider (Azure AD, Google, Microsoft, Facebook, GitHub...) is available to authenticate users, and login requests that land on the server will fail until RegisterProvider is called again. Typically used when reloading server configuration at runtime.

**Example**

```pascal
// Drop all external providers and reload from configuration
OAuth2Provider.ClearProviders;
OAuth2Provider.RegisterProvider('azure',
  vClientId, vClientSecret,
  'https://login.microsoftonline.com/' + vTenant + '/oauth2/v2.0/authorize',
  'https://login.microsoftonline.com/' + vTenant + '/oauth2/v2.0/token',
  'user.read',
  '/login',
  'https://localhost/callback');
```

