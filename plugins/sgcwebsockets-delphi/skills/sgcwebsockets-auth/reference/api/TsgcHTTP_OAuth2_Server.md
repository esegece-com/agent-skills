# TsgcHTTP_OAuth2_Server

unit: sgcHTTP
Edition: Enterprise

Add `sgcHTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

This component provides the OAuth2 protocol implementation in Server Side Components.

This component provides the OAuth2 protocol implementation in Server Side Components.

The server components have a property called Authorization.OAuth.OAuth2 where you can assign an instance of TsgcHTTP_OAuth2_Server, so if Authentication is enabled and OAuh2 property is attached to OAuth2 Server Component, the WebSocket and HTTP Requests require a Bearer Token to be processed, if not the connection will be closed automatically.

```pascal
    OAuth2 := TsgcHTTP_OAuth2_Server.Create(nil);
    Server.Authentication.Enabled := True;
    Server.Authentication.OAuth.OAuth2 := OAuth2;
```

```cpp
    TsgcHTTP_OAuth2_Server *OAuth2 = new TsgcHTTP_OAuth2_Server(this);
    Server->Authentication->Enabled = true;
    Server->Authentication->OAuth->OAuth2 = OAuth2;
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

**Register App**

Use Apps.AddApp to add a new Application to OAuth2 server, you must set the following parameters:

- **App Name:** is the name of the Application. Example: MyApp
- **RedirectURI:** is where the responses will be redirected. Example: http://127.0.0.1:8080
- **ClientId:** is public information and is the ID of the client.
- **ClientSecret:** must be kept confidential.

Optionally you can set the following parameters:

- **ExpiresIn:** by default is 3600 seconds, so the token will expire in 1 hour, you can set a greater value if you need.
- **RefreshToken:** by default refresh tokens are supported, if not, set this parameter to false.
- **AllowedGrantTypes:** by default all grant types are supported (auth2Code and auth2ClientCredentials), but the server can be configured to only allow Code Authorization or only Client Credentials.

**Delete App**

Use Apps.RemoveApp to delete an existing App.

**AddToken**

If the server has been restarted while there were some token issued, you can recover these tokens using the method AddToken before starting the OAuth2 Server and after registering the Apps

- **AppName:** the name of the application.
- **Token:** access token.
- **Expires:** when the token expires.
- **RefreshToken:** refresh token.

**RemoveToken**

Removes an already issued Token.

### OAuth2Options

The OAuth2Options property allows configuring the server endpoints and optional features.

**Revocation**

Token revocation per RFC 7009. When enabled, clients can revoke previously issued access or refresh tokens.

- **OAuth2Options.Revocation.Enabled:** set to True to enable the revocation endpoint.
- **OAuth2Options.Revocation.URL:** the endpoint URL path. Default: /sgc/oauth2/revoke

**Introspection**

Token introspection per RFC 7662. When enabled, resource servers can query the authorization server to determine the active state and metadata of a token.

- **OAuth2Options.Introspection.Enabled:** set to True to enable the introspection endpoint.
- **OAuth2Options.Introspection.URL:** the endpoint URL path. Default: /sgc/oauth2/introspect

**DeviceAuthorization**

Device Authorization Grant per RFC 8628. When enabled, input-constrained devices can request authorization by having the user authorize on a secondary device.

- **OAuth2Options.DeviceAuthorization.Enabled:** set to True to enable the device authorization endpoint.
- **OAuth2Options.DeviceAuthorization.URL:** the endpoint URL path for device code requests. Default: /sgc/oauth2/device
- **OAuth2Options.DeviceAuthorization.VerificationURL:** the endpoint URL path for the user verification page. Default: /sgc/oauth2/device/verify
- **OAuth2Options.DeviceAuthorization.ExpiresIn:** the lifetime in seconds of the device code. Default: 600 (10 minutes).
- **OAuth2Options.DeviceAuthorization.Interval:** the minimum polling interval in seconds that the client should use when polling the token endpoint. Default: 5.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OAuth2Options: TsgcHTTPOAuth2Server_Options` | [TsgcHTTPOAuth2Server_Options](../types/TsgcHTTPOAuth2Server_Options.md) | `__property TsgcHTTPOAuth2Server_Options * OAuth2Options;` | Authorization-server configuration: endpoint URLs, token lifetimes, PKCE, DPoP, revocation, introspection and device-code settings. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string exposing the sgcWebSockets library version. |
| `Users: TsgcHTTPServer_Users` | [TsgcHTTPServer_Users](../types/TsgcHTTPServer_Users.md) | `__property TsgcHTTPServer_Users * Users;` |  |
| `Apps: TsgcHTTPOAuthApps` | [TsgcHTTPOAuthApps](../types/TsgcHTTPOAuthApps.md) | `__property TsgcHTTPOAuthApps * Apps;` |  |
| `Providers: TsgcHTTPOAuthProviders` | [TsgcHTTPOAuthProviders](../types/TsgcHTTPOAuthProviders.md) | `__property TsgcHTTPOAuthProviders * Providers;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnOAuth2BeforeRequest: TsgcHTTPOAuth2BeforeRequestEvent` | [TsgcHTTPOAuth2BeforeRequestEvent](../types/TsgcHTTPOAuth2BeforeRequestEvent.md) | `__property TsgcHTTPOAuth2BeforeRequestEvent OnOAuth2BeforeRequest;` | Fires before any OAuth2 endpoint processes an incoming HTTP request; lets the application inspect, rewrite or cancel the request. |
| `OnOAuth2BeforeDispatchPage: TsgcHTTPOAuth2BeforeDispatchPageEvent` | [TsgcHTTPOAuth2BeforeDispatchPageEvent](../types/TsgcHTTPOAuth2BeforeDispatchPageEvent.md) | `__property TsgcHTTPOAuth2BeforeDispatchPageEvent OnOAuth2BeforeDispatchPage;` | Fires before an OAuth2 HTML page (sign-in, consent, device verification) is rendered so the application can customize the HTML. |
| `OnOAuth2Authentication: TsgcHTTPOAuth2AuthenticationEvent` | [TsgcHTTPOAuth2AuthenticationEvent](../types/TsgcHTTPOAuth2AuthenticationEvent.md) | `__property TsgcHTTPOAuth2AuthenticationEvent OnOAuth2Authentication;` | Validates user credentials submitted on the sign-in page during the authorize flow. |
| `OnOAuth2AfterAccessToken: TsgcHTTPOAuth2AfterAccessTokenEvent` | [TsgcHTTPOAuth2AfterAccessTokenEvent](../types/TsgcHTTPOAuth2AfterAccessTokenEvent.md) | `__property TsgcHTTPOAuth2AfterAccessTokenEvent OnOAuth2AfterAccessToken;` | Fires after the /token endpoint successfully issues an access token. |
| `OnOAuth2AfterRefreshToken: TsgcHTTPOAuth2AfterRefreshTokenEvent` | [TsgcHTTPOAuth2AfterRefreshTokenEvent](../types/TsgcHTTPOAuth2AfterRefreshTokenEvent.md) | `__property TsgcHTTPOAuth2AfterRefreshTokenEvent OnOAuth2AfterRefreshToken;` | Fires after the /token endpoint successfully renews an access token using the refresh_token grant. |
| `OnOAuth2AfterValidateAccessToken: TsgcHTTPOAuth2AfterValidateAccessTokenEvent` | [TsgcHTTPOAuth2AfterValidateAccessTokenEvent](../types/TsgcHTTPOAuth2AfterValidateAccessTokenEvent.md) | `__property TsgcHTTPOAuth2AfterValidateAccessTokenEvent OnOAuth2AfterValidateAccessToken;` | Fires after the server has validated an access token on a resource request and lets the application accept or override the result. |
| `OnOAuth2Unauthorized: TsgcHTTPOAuth2UnauthorizedEvent` | [TsgcHTTPOAuth2UnauthorizedEvent](../types/TsgcHTTPOAuth2UnauthorizedEvent.md) | `__property TsgcHTTPOAuth2UnauthorizedEvent OnOAuth2Unauthorized;` | Fires when a protected endpoint rejects a request because the bearer token is missing, invalid or expired. |
| `OnOAuth2ResponseError: TsgcHTTPOAuth2ResponseErrorEvent` | [TsgcHTTPOAuth2ResponseErrorEvent](../types/TsgcHTTPOAuth2ResponseErrorEvent.md) | `__property TsgcHTTPOAuth2ResponseErrorEvent OnOAuth2ResponseError;` | Fires when the server is about to return an OAuth2 error response (invalid_grant, invalid_client, access_denied, etc.) so the application can override status, body or headers. |
| `OnOAuth2AfterRevokeToken: TsgcHTTPOAuth2AfterRevokeTokenEvent` | [TsgcHTTPOAuth2AfterRevokeTokenEvent](../types/TsgcHTTPOAuth2AfterRevokeTokenEvent.md) | `__property TsgcHTTPOAuth2AfterRevokeTokenEvent OnOAuth2AfterRevokeToken;` | Fires after the /revoke endpoint processes a token revocation request (RFC 7009). |
| `OnOAuth2AfterIntrospectToken: TsgcHTTPOAuth2AfterIntrospectTokenEvent` | [TsgcHTTPOAuth2AfterIntrospectTokenEvent](../types/TsgcHTTPOAuth2AfterIntrospectTokenEvent.md) | `__property TsgcHTTPOAuth2AfterIntrospectTokenEvent OnOAuth2AfterIntrospectToken;` | Fires after the /introspect endpoint processes a token introspection request (RFC 7662). |
| `OnOAuth2DeviceAuthorization: TsgcHTTPOAuth2DeviceAuthorizationEvent` | [TsgcHTTPOAuth2DeviceAuthorizationEvent](../types/TsgcHTTPOAuth2DeviceAuthorizationEvent.md) | `__property TsgcHTTPOAuth2DeviceAuthorizationEvent OnOAuth2DeviceAuthorization;` | Fires after the /device_authorization endpoint issues a device_code and user_code pair (RFC 8628). |
| `OnOAuth2DeviceCodeVerification: TsgcHTTPOAuth2DeviceCodeVerificationEvent` | [TsgcHTTPOAuth2DeviceCodeVerificationEvent](../types/TsgcHTTPOAuth2DeviceCodeVerificationEvent.md) | `__property TsgcHTTPOAuth2DeviceCodeVerificationEvent OnOAuth2DeviceCodeVerification;` | Fires when the user submits a user_code on the device verification page (RFC 8628) so the application can authorize or deny the device. |
| `OnOAuth2ValidateDPoP: TsgcHTTPOAuth2ValidateDPoPEvent` | [TsgcHTTPOAuth2ValidateDPoPEvent](../types/TsgcHTTPOAuth2ValidateDPoPEvent.md) | `__property TsgcHTTPOAuth2ValidateDPoPEvent OnOAuth2ValidateDPoP;` | Fires when a resource request carries a DPoP proof header so the application can verify the proof-of-possession (RFC 9449). |

## Methods

Delphi

```pascal
function AddToken(const aAppName, aToken: string; aExpires: TDateTime; const aRefreshToken: string; const aScope: string = ''): Boolean;
function RemoveToken(const aToken: string): Boolean;
function RemoveTokenByRefreshToken(const aRefreshToken: string): Boolean;
function DoProcessHTTP(const aConnection: TsgcWSConnection; const aHeaders: TStringList): Boolean;
function IsOAuth2TokenValid(const aConnection: TsgcWSConnection; const aHeaders: TStringList): Boolean;
function IsOAuth2TokenValid(const aConnection: TsgcWSConnection; const aToken: String): Boolean;
function IsOAuth2Unauthorized(aConnection: TsgcWSConnection): Boolean;
procedure GetOAuth2ResponseError(const aConnection: TsgcWSConnection; var aResponseCode: Integer; var aResponseText: string; var aHeaders: TStringList);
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
bool __fastcall AddToken(const UnicodeString aAppName, const UnicodeString aToken, System::TDateTime aExpires, const UnicodeString aRefreshToken, const UnicodeString aScope = '');
bool __fastcall RemoveToken(const UnicodeString aToken);
bool __fastcall RemoveTokenByRefreshToken(const UnicodeString aRefreshToken);
bool __fastcall DoProcessHTTP(TsgcWSConnection * const aConnection, TStringList * const aHeaders);
bool __fastcall IsOAuth2TokenValid(TsgcWSConnection * const aConnection, TStringList * const aHeaders);
bool __fastcall IsOAuth2TokenValid(TsgcWSConnection * const aConnection, const UnicodeString aToken);
bool __fastcall IsOAuth2Unauthorized(TsgcWSConnection * aConnection);
void __fastcall GetOAuth2ResponseError(TsgcWSConnection * const aConnection, int &aResponseCode, UnicodeString &aResponseText, TStringList * &aHeaders);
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
| `AddToken` | Pre-seeds an access/refresh token pair into the server token store for a registered application. |
| `RemoveToken` | Revokes a specific access token previously issued by the server. |
| `RemoveTokenByRefreshToken` | Revokes the token pair identified by its refresh token value. |
| `DoProcessHTTP` | Main HTTP request pipeline hook that dispatches OAuth 2.0 protocol endpoints on the server. |
| `IsOAuth2TokenValid` | Validates an incoming Bearer access token presented by the client, either by parsing the request headers or by taking the raw token string. |
| `IsOAuth2Unauthorized` | Checks whether a request on the given connection must be rejected with an OAuth 2.0 unauthorized response. |
| `RegisterApp` | Registers a new OAuth 2.0 client application on the server and returns its generated credentials. |
| `UnRegisterApp` | Removes a previously registered OAuth 2.0 client application from the server. |
| `RegisterProvider` | Registers an external identity provider (Google, GitHub, Microsoft, etc.) so the server can delegate federated sign-in to it. |
| `UnRegisterProvider` | Removes a previously registered external identity provider from the server. |
| `ClearProviders` | Removes every external identity provider registered in the server federation list. |

## Method details

### AddToken

Pre-seeds an access/refresh token pair into the server token store for a registered application.

```pascal
function AddToken(const aAppName, aToken: string; aExpires: TDateTime; const aRefreshToken: string; const aScope: string = ''): Boolean;
```

```cpp
bool __fastcall AddToken(const UnicodeString aAppName, const UnicodeString aToken, System::TDateTime aExpires, const UnicodeString aRefreshToken, const UnicodeString aScope = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aAppName` | `const string` | Name of the previously registered application that owns the token. Must match the `aName` used in RegisterApp. |
| `aToken` | `const string` | The access token string that the server should accept as valid when presented by a client. |
| `aExpires` | `TDateTime` | Absolute expiration timestamp of the access token. Once `Now` exceeds this value, the token is treated as expired. |
| `aRefreshToken` | `const string` | Refresh token paired with the access token. Pass an empty string if the application does not use refresh tokens. |
| `aScope` | `const string` | Optional OAuth 2.0 scope string associated with the token (space-separated list). Defaults to empty. |

**Returns:** Returns `True` when the token is added to the internal store; `False` if the application cannot be resolved or the entry already exists. (`Boolean`)

**Remarks**

Use `AddToken` after registering the Apps and before accepting connections to restore tokens that were issued before the server restarted. This keeps already-connected clients from having to re-authorize after a restart. The method only updates the in-memory token table; it does not call any external endpoint nor fire `OnOAuth2AfterAccessToken`.

**Example**

```pascal
// Register the app first, then restore a previously issued token
OAuth2.RegisterApp('MyApp', 'http://127.0.0.1:8080', vClientId, vClientSecret);
OAuth2.AddToken('MyApp', 'abc123accesstoken', Now + EncodeTime(1, 0, 0, 0),
  'def456refreshtoken', 'read write');
```

### RemoveToken

Revokes a specific access token previously issued by the server.

```pascal
function RemoveToken(const aToken: string): Boolean;
```

```cpp
bool __fastcall RemoveToken(const UnicodeString aToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToken` | `const string` | The access token string to invalidate. It must match a token currently held in the server store. |

**Returns:** Returns `True` when the token is found and removed from the store; `False` when no matching token exists. (`Boolean`)

**Remarks**

After the token is removed, any subsequent request presenting it fails the IsOAuth2TokenValid check and the client is treated as unauthorized. Use RemoveTokenByRefreshToken when you only know the refresh token.

**Example**

```pascal
// Forcibly revoke an access token (for example, after a logout)
if OAuth2.RemoveToken('abc123accesstoken') then
  WriteLn('Token revoked');
```

### RemoveTokenByRefreshToken

Revokes the token pair identified by its refresh token value.

```pascal
function RemoveTokenByRefreshToken(const aRefreshToken: string): Boolean;
```

```cpp
bool __fastcall RemoveTokenByRefreshToken(const UnicodeString aRefreshToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aRefreshToken` | `const string` | The refresh token whose associated token pair (access + refresh) should be removed from the server store. |

**Returns:** Returns `True` when a matching refresh token is found and the related entry is removed; `False` when no matching token exists. (`Boolean`)

**Remarks**

Convenient when handling revocation requests that only carry the refresh token (per RFC 7009). Equivalent to RemoveToken but looks up the entry by refresh token instead of access token.

**Example**

```pascal
// Revoke a token pair when only the refresh_token is available
OAuth2.RemoveTokenByRefreshToken('def456refreshtoken');
```

### DoProcessHTTP

Main HTTP request pipeline hook that dispatches OAuth 2.0 protocol endpoints on the server.

```pascal
function DoProcessHTTP(const aConnection: TsgcWSConnection; const aHeaders: TStringList): Boolean;
```

```cpp
bool __fastcall DoProcessHTTP(TsgcWSConnection * const aConnection, TStringList * const aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `const TsgcWSConnection` | The active HTTP connection that is serving the current request. Used to send the OAuth2 response (redirect, JSON token payload, sign-in HTML, etc.). |
| `aHeaders` | `const TStringList` | Raw request headers and request line. The method inspects the method, URL and body to route the request to the Authorization, Token, Revocation, Introspection or Device endpoints. |

**Returns:** Returns `True` when the request matched an OAuth2 endpoint and was fully handled by the component; returns `False` when the URL does not belong to OAuth2 so the caller can continue normal HTTP processing. (`Boolean`)

**Remarks**

This is the main HTTP pipeline hook of the OAuth2 server. When you attach the component to an HTTP server via `Authentication.OAuth.OAuth2`, requests arriving at `/sgc/oauth2/auth`, `/sgc/oauth2/token`, `/sgc/oauth2/revoke`, `/sgc/oauth2/introspect`, `/sgc/oauth2/device` and `/sgc/oauth2/device/verify` are dispatched automatically by calling this method. You only need to call `DoProcessHTTP` directly in advanced scenarios where you handle the HTTP pipeline yourself (for example, from an `OnCommandGet` handler). The `OnOAuth2BeforeRequest` event is raised first and can cancel processing.

**Example**

```pascal
// Advanced: plug OAuth2 dispatch into a custom HTTP server pipeline
procedure TMyServer.OnCommandGet(aConnection: TsgcWSConnection; aHeaders: TStringList);
begin
  if OAuth2.DoProcessHTTP(aConnection, aHeaders) then Exit; // request handled
  // ... your own routing for non-OAuth2 URLs
end;
```

### IsOAuth2TokenValid

Validates an incoming Bearer access token presented by the client, either by parsing the request headers or by taking the raw token string.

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
| `aConnection` | `const TsgcWSConnection` | The connection on which the protected resource request was received. |
| `aHeaders` | `const TStringList` | Request headers. The method extracts the `Authorization: Bearer <token>` header (and any DPoP proof when `OAuth2Options.DPoP` is enabled) and validates it. |
| `aToken` | `const String` | The raw access token string, without the `Bearer` prefix. |

**Returns:** Returns `True` when a valid, non-expired Bearer token is present in the headers; `False` when the header is missing, malformed, unknown or expired. (`Boolean`)

**Remarks**

Use this overload from an HTTP pipeline hook where you already hold the full header list. It fires `OnOAuth2AfterValidateAccessToken` when the check succeeds. When DPoP is enabled the DPoP proof is validated as part of this call.

Use this overload when the token has already been extracted (for example, from a query-string parameter or a custom header). It is the building block used by the other overload and by the automatic validation flow triggered by `Authentication.Enabled`.

**Example**

```pascal
// Validate the Bearer token attached to an inbound HTTP request
if not OAuth2.IsOAuth2TokenValid(Connection, Request.RawHeaders) then
  Response.ResponseNo := 401;
```

```pascal
// Validate a token extracted from a non-standard location
if not OAuth2.IsOAuth2TokenValid(Connection, vTokenFromQueryString) then
  Connection.Disconnect;
```

### IsOAuth2Unauthorized

Checks whether a request on the given connection must be rejected with an OAuth 2.0 unauthorized response.

```pascal
function IsOAuth2Unauthorized(aConnection: TsgcWSConnection): Boolean;
```

```cpp
bool __fastcall IsOAuth2Unauthorized(TsgcWSConnection * aConnection);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | The connection to evaluate. Its request URL and state are inspected to decide whether OAuth2 authorization must be enforced. |

**Returns:** Returns `True` when the request lacks a valid Bearer token and the endpoint requires authorization, so the server should respond with `401 Unauthorized` (or close the connection for WebSocket); returns `False` when the request is either already authorized or explicitly excluded by the `OnOAuth2Unauthorized` event. (`Boolean`)

**Remarks**

Called internally by the server before dispatching a request to ensure protected endpoints reject unauthenticated access. The `OnOAuth2Unauthorized` event is raised so applications can whitelist URLs (for example, a public `/health` endpoint) that should remain accessible without a Bearer token.

**Example**

```pascal
// Enforce OAuth2 only on /api/* endpoints
if OAuth2.IsOAuth2Unauthorized(Connection) then
  Connection.WriteData('HTTP/1.1 401 Unauthorized' + #13#10#13#10);
```

### RegisterApp

Registers a new OAuth 2.0 client application on the server and returns its generated credentials.

```pascal
function RegisterApp(const aName, aRedirectURI: String; var ClientId, ClientSecret: string): Boolean;
```

```cpp
bool __fastcall RegisterApp(const UnicodeString aName, const UnicodeString aRedirectURI, UnicodeString &ClientId, UnicodeString &ClientSecret);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const String` | Logical name of the application (for example, `'MyApp'`). Must be unique on the server and is used to correlate tokens with the app. |
| `aRedirectURI` | `const String` | Redirect URI registered for the authorization code flow (for example, `http://127.0.0.1:8080`). Incoming authorization requests must supply a matching `redirect_uri`. |
| `ClientId` | `var string` | Output parameter that receives the generated client identifier. This value is public and is used by the client to identify itself. |
| `ClientSecret` | `var string` | Output parameter that receives the generated client secret. Must be kept confidential and shared only with the client application. |

**Returns:** Returns `True` when the application is registered and the credentials are filled in; `False` when a duplicate `aName` already exists. (`Boolean`)

**Remarks**

Use `RegisterApp` during server configuration to declare every client application that is allowed to obtain tokens. By default the registered application accepts all grant types (authorization code, client credentials, password, device code) and a 1-hour access-token lifetime; those defaults can be adjusted through the `Apps` collection. Call UnRegisterApp to remove it.

**Example**

```pascal
var
  vClientId, vClientSecret: string;
begin
  if OAuth2.RegisterApp('MyApp', 'http://127.0.0.1:8080',
    vClientId, vClientSecret) then
    WriteLn(Format('Client registered: %s / %s', [vClientId, vClientSecret]));
end;
```

### UnRegisterApp

Removes a previously registered OAuth 2.0 client application from the server.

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

Removing the application invalidates future authorization requests that reference it, but does not automatically drop tokens already issued under that application. Call RemoveToken / RemoveTokenByRefreshToken when you also want to revoke existing tokens.

**Example**

```pascal
// Drop an application at runtime
OAuth2.UnRegisterApp('MyApp');
```

### RegisterProvider

Registers an external identity provider (Google, GitHub, Microsoft, etc.) so the server can delegate federated sign-in to it.

```pascal
function RegisterProvider(const aName, aClientId, aClientSecret, aAuthorizeURL, aTokenURL, aScope, aURL, aCallbackURL: string): Boolean;
```

```cpp
bool __fastcall RegisterProvider(const UnicodeString aName, const UnicodeString aClientId, const UnicodeString aClientSecret, const UnicodeString aAuthorizeURL, const UnicodeString aTokenURL, const UnicodeString aScope, const UnicodeString aURL, const UnicodeString aCallbackURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const string` | Unique display name of the provider (for example, `'Google'`, `'GitHub'`, `'Microsoft'`). |
| `aClientId` | `const string` | Client identifier issued to this server by the external identity provider. |
| `aClientSecret` | `const string` | Client secret issued to this server by the external identity provider. Must be kept confidential. |
| `aAuthorizeURL` | `const string` | Authorization endpoint of the external provider (where the user is redirected to sign in). |
| `aTokenURL` | `const string` | Token endpoint of the external provider (where the authorization code is exchanged for an access token). |
| `aScope` | `const string` | Space-separated list of scopes requested from the external provider (for example, `'openid email profile'`). |
| `aURL` | `const string` | UserInfo/resource URL used to retrieve the authenticated user profile from the external provider. |
| `aCallbackURL` | `const string` | Public callback URL on this server that the external provider should redirect to after user authorization. |

**Returns:** Returns `True` when the provider is added to the internal federation list; `False` when a provider with the same `aName` is already registered. (`Boolean`)

**Remarks**

Registered providers appear on the sign-in page rendered by the OAuth2 server so users can choose federated login. When a user picks a provider, the server redirects to `aAuthorizeURL`, then handles the callback on `aCallbackURL`, exchanges the code at `aTokenURL` and finally calls `aURL` to fetch the user profile. Call UnRegisterProvider or ClearProviders to remove entries.

**Example**

```pascal
// Register Google as an external identity provider
OAuth2.RegisterProvider('Google',
  'your-google-client-id',
  'your-google-client-secret',
  'https://accounts.google.com/o/oauth2/v2/auth',
  'https://oauth2.googleapis.com/token',
  'openid email profile',
  'https://www.googleapis.com/oauth2/v3/userinfo',
  'https://www.esegece.com/sgc/oauth2/callback');
```

### UnRegisterProvider

Removes a previously registered external identity provider from the server.

```pascal
function UnRegisterProvider(const aName: string): Boolean;
```

```cpp
bool __fastcall UnRegisterProvider(const UnicodeString aName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const string` | Unique name of the provider to remove (for example, `'Google'`). Must match the value used in RegisterProvider. |

**Returns:** Returns `True` when the provider is found and removed; `False` when no matching provider exists. (`Boolean`)

**Remarks**

After removal, the provider is no longer offered on the federated sign-in page and subsequent callbacks for that provider are rejected. Use ClearProviders to drop all providers at once.

**Example**

```pascal
// Disable Google federated login
OAuth2.UnRegisterProvider('Google');
```

### ClearProviders

Removes every external identity provider registered in the server federation list.

```pascal
procedure ClearProviders;
```

```cpp
void __fastcall ClearProviders();
```

**Remarks**

Empties the internal `Providers` collection in one call. After invoking this method, no external identity provider (Google, GitHub, Microsoft, etc.) is available for federated sign-in until RegisterProvider is called again. Typically used when reloading server configuration at runtime.

**Example**

```pascal
// Drop all external providers and reload from configuration
OAuth2.ClearProviders;
OAuth2.RegisterProvider('Google', vClientId, vClientSecret,
  'https://accounts.google.com/o/oauth2/v2/auth',
  'https://oauth2.googleapis.com/token',
  'openid email profile',
  'https://www.googleapis.com/oauth2/v3/userinfo',
  'https://www.esegece.com/sgc/oauth2/callback');
```

