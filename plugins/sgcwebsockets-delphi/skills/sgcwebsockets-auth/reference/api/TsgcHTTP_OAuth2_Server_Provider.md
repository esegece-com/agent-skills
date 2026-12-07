# TsgcHTTP_OAuth2_Server_Provider

unit: sgcHTTP
Edition: Enterprise

Add `sgcHTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
function Get(const aToken, aURL: String; const aHeaders: TStrings = nil) : String;
function Post(const aToken, aURL, aBody: String; const aHeaders: TStrings = nil): String;
function Delete(const aToken, aURL: String; const aHeaders: TStrings = nil; const aBody: string = ''): String;
function Patch(const aToken, aURL, aBody: String; const aHeaders: TStrings = nil): String;
function Put(const aToken, aURL, aBody: String; const aHeaders: TStrings = nil): String;
function RegisterApp(const aName, aRedirectURI: String; var ClientId, ClientSecret: string): Boolean;
function UnRegisterApp(const aName: string): Boolean;
function GetApp(const aName: string): TsgcHTTPOAuthApp;
function GetAppByClientId(const aClientId: string): TsgcHTTPOAuthApp;
function RegisterProvider(const aName, aClientId, aClientSecret, aAuthorizeURL, aTokenURL, aScope, aURL, aCallbackURL: string): Boolean;
function UnRegisterProvider(const aName: string): Boolean;
function GetProviderByLoginRequest(const aHeaders: TStringList) : TsgcHTTPOAuthProvider;
function GetProviderByCallbackRequest(const aHeaders: TStringList) : TsgcHTTPOAuthProvider;
procedure ClearProviders;
```

C++Builder

```cpp
TsgcHTTPOAuth2ProviderToken * __fastcall AddToken(TsgcHTTPOAuthProvider * const aProvider, const UnicodeString aToken, const UnicodeString aScope, System::TDateTime aExpires, const UnicodeString aRefreshToken);
bool __fastcall RemoveToken(const UnicodeString aID);
bool __fastcall IsPrivateEndpoint(const UnicodeString aEndpoint);
bool __fastcall DoProcessHTTP(TsgcWSConnection * const aConnection, TStringList * const aHeaders);
bool __fastcall IsOAuth2TokenValid(TsgcWSConnection * const aConnection, TStringList * const aHeaders);
UnicodeString __fastcall Get(const UnicodeString aToken, const UnicodeString aURL, TStrings * const aHeaders = nil);
UnicodeString __fastcall Post(const UnicodeString aToken, const UnicodeString aURL, const UnicodeString aBody, TStrings * const aHeaders = nil);
UnicodeString __fastcall Delete(const UnicodeString aToken, const UnicodeString aURL, TStrings * const aHeaders = nil, const UnicodeString aBody = '');
UnicodeString __fastcall Patch(const UnicodeString aToken, const UnicodeString aURL, const UnicodeString aBody, TStrings * const aHeaders = nil);
UnicodeString __fastcall Put(const UnicodeString aToken, const UnicodeString aURL, const UnicodeString aBody, TStrings * const aHeaders = nil);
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

