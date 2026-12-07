# TsgcMailOAuth2

unit: sgcAuth_Mail_OAuth2
Edition: Enterprise

Add `sgcAuth_Mail_OAuth2` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `AccessToken: String (read-only)` | `String` | `__property UnicodeString AccessToken /* read-only */;` | Current access token, read-only. |
| `RefreshToken: String` | `String` | `__property UnicodeString RefreshToken;` | Refresh token, assign the stored value before calling Refresh. |
| `ExpiresAt: TDateTime (read-only)` | `TDateTime` | `__property System::TDateTime ExpiresAt /* read-only */;` | UTC date and time when the access token expires, 0 when unknown. |
| `Provider: TsgcMailOAuth2Provider` | [TsgcMailOAuth2Provider](../types/TsgcMailOAuth2Provider.md) | `__property TsgcMailOAuth2Provider Provider;` | Mail provider: Microsoft 365, Gmail or a custom OAuth2 server. |
| `Protocols: TsgcMailOAuth2Protocols` | `TsgcMailOAuth2Protocols` | `__property TsgcMailOAuth2Protocols Protocols;` | Mail protocols the access token is requested for (Microsoft 365). |
| `Flow: TsgcMailOAuth2Flow` | [TsgcMailOAuth2Flow](../types/TsgcMailOAuth2Flow.md) | `__property TsgcMailOAuth2Flow Flow;` | OAuth2 flow used by Start: authorization code with PKCE or device code. |
| `TenantId: String` | `String` | `__property UnicodeString TenantId;` | Microsoft Entra tenant used in the Microsoft 365 endpoints. |
| `ClientId: String` | `String` | `__property UnicodeString ClientId;` | Client ID of the application registered with the provider. |
| `ClientSecret: String` | `String` | `__property UnicodeString ClientSecret;` | Client secret of the application, when the provider issued one. |
| `CustomAuthURL: String` | `String` | `__property UnicodeString CustomAuthURL;` | Authorization endpoint used when Provider is mopCustom. |
| `CustomTokenURL: String` | `String` | `__property UnicodeString CustomTokenURL;` | Token endpoint used when Provider is mopCustom. |
| `CustomDeviceAuthorizationURL: String` | `String` | `__property UnicodeString CustomDeviceAuthorizationURL;` | Device authorization endpoint used when Provider is mopCustom and Flow is mofDeviceCode. |
| `CustomScope: String` | `String` | `__property UnicodeString CustomScope;` | Space separated scopes requested when Provider is mopCustom. |
| `LocalServerOptions: TsgcHTTPOAuth_LocalServerOptions` | [TsgcHTTPOAuth_LocalServerOptions](../types/TsgcHTTPOAuth_LocalServerOptions.md) | `__property TsgcHTTPOAuth_LocalServerOptions * LocalServerOptions;` | Local HTTP server which receives the redirect of the authorization code flow. |
| `HTTPClientOptions: TsgcHTTPClient_Options` | [TsgcHTTPClient_Options](../types/TsgcHTTPClient_Options.md) | `__property TsgcHTTPClient_Options * HTTPClientOptions;` | Options of the internal HTTP client which calls the token endpoint. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string exposing the sgcWebSockets library version. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnTokensChanged: TsgcMailOAuth2TokensEvent` | [TsgcMailOAuth2TokensEvent](../types/TsgcMailOAuth2TokensEvent.md) | `__property TsgcMailOAuth2TokensEvent OnTokensChanged;` | Fired when new tokens are received, after Start and after every Refresh. |
| `OnDeviceCode: TsgcMailOAuth2DeviceCodeEvent` | [TsgcMailOAuth2DeviceCodeEvent](../types/TsgcMailOAuth2DeviceCodeEvent.md) | `__property TsgcMailOAuth2DeviceCodeEvent OnDeviceCode;` | Fired by the device code flow with the code the user must enter on the verification page. |
| `OnError: TsgcMailOAuth2ErrorEvent` | [TsgcMailOAuth2ErrorEvent](../types/TsgcMailOAuth2ErrorEvent.md) | `__property TsgcMailOAuth2ErrorEvent OnError;` | Fired when the provider returns an OAuth2 error or the device code expires. |

## Methods

Delphi

```pascal
procedure Start;
procedure Stop;
function Refresh: Boolean;
function GetScope: String;
function GetAuthURL: String;
function GetTokenURL: String;
function GetDeviceAuthorizationURL: String;
function GetXOAuth2Raw(const aUser: String): String;
function GetXOAuth2(const aUser: String): String;
function GetOAuthBearerRaw(const aUser, aHost: String; aPort: Integer): String;
function GetOAuthBearer(const aUser, aHost: String; aPort: Integer): String;
```

C++Builder

```cpp
void __fastcall Start();
void __fastcall Stop();
bool __fastcall Refresh();
UnicodeString __fastcall GetScope();
UnicodeString __fastcall GetAuthURL();
UnicodeString __fastcall GetTokenURL();
UnicodeString __fastcall GetDeviceAuthorizationURL();
UnicodeString __fastcall GetXOAuth2Raw(const UnicodeString aUser);
UnicodeString __fastcall GetXOAuth2(const UnicodeString aUser);
UnicodeString __fastcall GetOAuthBearerRaw(const UnicodeString aUser, const UnicodeString aHost, int aPort);
UnicodeString __fastcall GetOAuthBearer(const UnicodeString aUser, const UnicodeString aHost, int aPort);
```

| Methods | Description |
| --- | --- |
| `Start` | Starts the configured flow: opens the browser (PKCE) or requests a device code. |
| `Stop` | Stops a running flow and the local HTTP server. |
| `Refresh` | Requests a new access token with the RefreshToken, synchronously. |
| `GetScope` | Returns the scope requested for the current Provider and Protocols. |
| `GetAuthURL` | Returns the authorization endpoint for the current Provider. |
| `GetTokenURL` | Returns the token endpoint for the current Provider. |
| `GetDeviceAuthorizationURL` | Returns the device authorization endpoint for the current Provider. |
| `GetXOAuth2Raw` | Returns the SASL XOAUTH2 initial response without Base64 encoding. |
| `GetXOAuth2` | Returns the Base64 SASL XOAUTH2 initial response for a user and the current access token. |
| `GetOAuthBearerRaw` | Returns the SASL OAUTHBEARER initial response without Base64 encoding. |
| `GetOAuthBearer` | Returns the Base64 SASL OAUTHBEARER (RFC 7628) initial response. |

