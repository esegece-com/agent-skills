# TsgcHTTP_OAuth2_Server

unit: sgcHTTP
Edition: Enterprise

Add `sgcHTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
function IsOAuth2Unauthorized(aConnection: TsgcWSConnection): Boolean;
procedure GetOAuth2ResponseError(const aConnection: TsgcWSConnection; var aResponseCode: Integer; var aResponseText: string; var aHeaders: TStringList);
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
bool __fastcall AddToken(const UnicodeString aAppName, const UnicodeString aToken, System::TDateTime aExpires, const UnicodeString aRefreshToken, const UnicodeString aScope = '');
bool __fastcall RemoveToken(const UnicodeString aToken);
bool __fastcall RemoveTokenByRefreshToken(const UnicodeString aRefreshToken);
bool __fastcall DoProcessHTTP(TsgcWSConnection * const aConnection, TStringList * const aHeaders);
bool __fastcall IsOAuth2TokenValid(TsgcWSConnection * const aConnection, TStringList * const aHeaders);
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

