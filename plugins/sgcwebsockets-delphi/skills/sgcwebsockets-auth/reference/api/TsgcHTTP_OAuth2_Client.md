# TsgcHTTP_OAuth2_Client

unit: sgcHTTP
Edition: Standard

Add `sgcHTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `LocalServerOptions: TsgcHTTPOAuth_LocalServerOptions` | [TsgcHTTPOAuth_LocalServerOptions](../types/TsgcHTTPOAuth_LocalServerOptions.md) | `__property TsgcHTTPOAuth_LocalServerOptions * LocalServerOptions;` | Configuration for the local HTTP listener that receives the authorization-code redirect from the browser. |
| `AuthorizationServerOptions: TsgcHTTPOAuth_AuthorizationServer` | [TsgcHTTPOAuth_AuthorizationServer](../types/TsgcHTTPOAuth_AuthorizationServer.md) | `__property TsgcHTTPOAuth_AuthorizationServer * AuthorizationServerOptions;` | Endpoints published by the external OAuth 2.0 authorization server the client talks to. |
| `OAuth2Options: TsgcHTTPOAuth2_Options` | [TsgcHTTPOAuth2_Options](../types/TsgcHTTPOAuth2_Options.md) | `__property TsgcHTTPOAuth2_Options * OAuth2Options;` | Client identity and grant-type selection driving the OAuth 2.0 flow. |
| `HTTPClientOptions: TsgcHTTPClient_Options` | [TsgcHTTPClient_Options](../types/TsgcHTTPClient_Options.md) | `__property TsgcHTTPClient_Options * HTTPClientOptions;` | TLS and logging configuration of the internal HTTP client used to POST to the token, revocation and introspection endpoints. |
| `DPoPOptions: TsgcHTTPOAuth2_DPoP_Options` | [TsgcHTTPOAuth2_DPoP_Options](../types/TsgcHTTPOAuth2_DPoP_Options.md) | `__property TsgcHTTPOAuth2_DPoP_Options * DPoPOptions;` | DPoP (Demonstrating Proof-of-Possession, RFC 9449) key material and signing options attached to token requests and protected resource calls. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string exposing the sgcWebSockets library version. |
| `AccessToken: String (read-only)` | `String` | `__property UnicodeString AccessToken /* read-only */;` |  |
| `TokenType: String (read-only)` | `String` | `__property UnicodeString TokenType /* read-only */;` |  |
| `CurrentExpiresIn: Integer (read-only)` | `Integer` | `__property int CurrentExpiresIn /* read-only */;` |  |
| `CurrentRefreshToken: String (read-only)` | `String` | `__property UnicodeString CurrentRefreshToken /* read-only */;` |  |
| `DPoPNonce: String (read-only)` | `String` | `__property UnicodeString DPoPNonce /* read-only */;` |  |
| `IdentityAssertionOptions: TsgcHTTPOAuth2_IdentityAssertion_Options` | [TsgcHTTPOAuth2_IdentityAssertion_Options](../types/TsgcHTTPOAuth2_IdentityAssertion_Options.md) | `__property TsgcHTTPOAuth2_IdentityAssertion_Options * IdentityAssertionOptions;` |  |
| `IdentityAssertion: String (read-only)` | `String` | `__property UnicodeString IdentityAssertion /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBeforeAuthorizeCode: TsgcOnAuth2BeforeAuthorizeCode` | [TsgcOnAuth2BeforeAuthorizeCode](../types/TsgcOnAuth2BeforeAuthorizeCode.md) | `__property TsgcOnAuth2BeforeAuthorizeCode * OnBeforeAuthorizeCode;` | Fires before the client opens the browser to request user authorization. |
| `OnAfterAuthorizeCode: TsgcOnAuth2AfterAuthorizeCode` | [TsgcOnAuth2AfterAuthorizeCode](../types/TsgcOnAuth2AfterAuthorizeCode.md) | `__property TsgcOnAuth2AfterAuthorizeCode * OnAfterAuthorizeCode;` | Fires when the authorization server redirects back with the authorization code. |
| `OnErrorAuthorizeCode: TsgcOnAuth2ErrorAuthorizeCode` | [TsgcOnAuth2ErrorAuthorizeCode](../types/TsgcOnAuth2ErrorAuthorizeCode.md) | `__property TsgcOnAuth2ErrorAuthorizeCode * OnErrorAuthorizeCode;` | Fires when the authorization server returns an error during the authorization code step. |
| `OnBeforeAccessToken: TsgcOnAuth2BeforeAccessToken` | [TsgcOnAuth2BeforeAccessToken](../types/TsgcOnAuth2BeforeAccessToken.md) | `__property TsgcOnAuth2BeforeAccessToken * OnBeforeAccessToken;` | Fires before the client posts to the token endpoint to exchange the code for an access token. |
| `OnAfterAccessToken: TsgcOnAuth2AfterAccessToken` | [TsgcOnAuth2AfterAccessToken](../types/TsgcOnAuth2AfterAccessToken.md) | `__property TsgcOnAuth2AfterAccessToken * OnAfterAccessToken;` | Fires when the token endpoint returns a successful access-token response. |
| `OnErrorAccessToken: TsgcOnAuth2ErrorAccessToken` | [TsgcOnAuth2ErrorAccessToken](../types/TsgcOnAuth2ErrorAccessToken.md) | `__property TsgcOnAuth2ErrorAccessToken * OnErrorAccessToken;` | Fires when the token endpoint rejects the access-token request. |
| `OnBeforeRefreshToken: TsgcOnAuth2BeforeRefreshToken` | [TsgcOnAuth2BeforeRefreshToken](../types/TsgcOnAuth2BeforeRefreshToken.md) | `__property TsgcOnAuth2BeforeRefreshToken * OnBeforeRefreshToken;` | Fires before the client posts to the token endpoint to redeem the refresh token. |
| `OnAfterRefreshToken: TsgcOnAuth2AfterRefreshToken` | [TsgcOnAuth2AfterRefreshToken](../types/TsgcOnAuth2AfterRefreshToken.md) | `__property TsgcOnAuth2AfterRefreshToken * OnAfterRefreshToken;` | Fires when the token endpoint returns a new access token from a refresh_token grant. |
| `OnErrorRefreshToken: TsgcOnAuth2ErrorRefreshToken` | [TsgcOnAuth2ErrorRefreshToken](../types/TsgcOnAuth2ErrorRefreshToken.md) | `__property TsgcOnAuth2ErrorRefreshToken * OnErrorRefreshToken;` | Fires when the token endpoint rejects the refresh_token grant. |
| `OnHTTPResponse: TsgcOnAuth2HTTPResponse` | [TsgcOnAuth2HTTPResponse](../types/TsgcOnAuth2HTTPResponse.md) | `__property TsgcOnAuth2HTTPResponse * OnHTTPResponse;` | Fires just before the local HTTP server sends the browser-facing response after the authorization redirect. |
| `OnBeforeRevokeToken: TsgcOnAuth2BeforeRevokeToken` | [TsgcOnAuth2BeforeRevokeToken](../types/TsgcOnAuth2BeforeRevokeToken.md) | `__property TsgcOnAuth2BeforeRevokeToken * OnBeforeRevokeToken;` | Fires before the client posts to the revocation endpoint (RFC 7009). |
| `OnAfterRevokeToken: TsgcOnAuth2AfterRevokeToken` | [TsgcOnAuth2AfterRevokeToken](../types/TsgcOnAuth2AfterRevokeToken.md) | `__property TsgcOnAuth2AfterRevokeToken * OnAfterRevokeToken;` | Fires after the revocation endpoint successfully invalidates the token. |
| `OnErrorRevokeToken: TsgcOnAuth2ErrorRevokeToken` | [TsgcOnAuth2ErrorRevokeToken](../types/TsgcOnAuth2ErrorRevokeToken.md) | `__property TsgcOnAuth2ErrorRevokeToken * OnErrorRevokeToken;` | Fires when the revocation endpoint returns an error. |
| `OnBeforeIntrospectToken: TsgcOnAuth2BeforeIntrospectToken` | [TsgcOnAuth2BeforeIntrospectToken](../types/TsgcOnAuth2BeforeIntrospectToken.md) | `__property TsgcOnAuth2BeforeIntrospectToken * OnBeforeIntrospectToken;` | Fires before the client posts to the introspection endpoint (RFC 7662). |
| `OnAfterIntrospectToken: TsgcOnAuth2AfterIntrospectToken` | [TsgcOnAuth2AfterIntrospectToken](../types/TsgcOnAuth2AfterIntrospectToken.md) | `__property TsgcOnAuth2AfterIntrospectToken * OnAfterIntrospectToken;` | Fires after the introspection endpoint returns the token metadata. |
| `OnErrorIntrospectToken: TsgcOnAuth2ErrorIntrospectToken` | [TsgcOnAuth2ErrorIntrospectToken](../types/TsgcOnAuth2ErrorIntrospectToken.md) | `__property TsgcOnAuth2ErrorIntrospectToken * OnErrorIntrospectToken;` | Fires when the introspection endpoint returns an error. |
| `OnDeviceCode: TsgcOnAuth2DeviceCode` | [TsgcOnAuth2DeviceCode](../types/TsgcOnAuth2DeviceCode.md) | `__property TsgcOnAuth2DeviceCode * OnDeviceCode;` | Fires when the Device Code flow issues the user code that must be entered on a secondary device (RFC 8628). |
| `OnDeviceCodeExpired: TsgcOnAuth2DeviceCodeExpired` | [TsgcOnAuth2DeviceCodeExpired](../types/TsgcOnAuth2DeviceCodeExpired.md) | `__property TsgcOnAuth2DeviceCodeExpired * OnDeviceCodeExpired;` | Fires when the device code expires before the user completes authorization. |
| `OnDPoPSign: TsgcOnDPoPSignEvent` | [TsgcOnDPoPSignEvent](../types/TsgcOnDPoPSignEvent.md) | `__property TsgcOnDPoPSignEvent OnDPoPSign;` | Fires when a DPoP proof needs to be signed, allowing the application to override the default signing implementation. |
| `OnBeforeTokenExchange: TsgcOnAuth2BeforeTokenExchange` | [TsgcOnAuth2BeforeTokenExchange](../types/TsgcOnAuth2BeforeTokenExchange.md) | `__property TsgcOnAuth2BeforeTokenExchange * OnBeforeTokenExchange;` |  |
| `OnAfterTokenExchange: TsgcOnAuth2AfterTokenExchange` | [TsgcOnAuth2AfterTokenExchange](../types/TsgcOnAuth2AfterTokenExchange.md) | `__property TsgcOnAuth2AfterTokenExchange * OnAfterTokenExchange;` |  |
| `OnErrorTokenExchange: TsgcOnAuth2ErrorTokenExchange` | [TsgcOnAuth2ErrorTokenExchange](../types/TsgcOnAuth2ErrorTokenExchange.md) | `__property TsgcOnAuth2ErrorTokenExchange * OnErrorTokenExchange;` |  |
| `OnAuthToken: TsgcOnAuthToken` | [TsgcOnAuthToken](../types/TsgcOnAuthToken.md) | `__property TsgcOnAuthToken * OnAuthToken;` |  |
| `OnAuthTokenError: TsgcOnAuthTokenError` | [TsgcOnAuthTokenError](../types/TsgcOnAuthTokenError.md) | `__property TsgcOnAuthTokenError * OnAuthTokenError;` |  |

## Methods

Delphi

```pascal
procedure Start;
procedure Refresh(const aRefreshToken: String);
procedure Revoke(const aToken: String; const aTokenTypeHint: String = '');
procedure Introspect(const aToken: String; const aTokenTypeHint: String = '');
procedure Stop;
function GetDPoPProof(const aMethod, aURL, aAccessToken: String): String;
function GetDPoPJWKThumbprint: String;
procedure GenerateDPoPKeyPair;
function PublicKeyToJWK(const aPEM: String): String;
```

C++Builder

```cpp
void __fastcall Start();
void __fastcall Refresh(const UnicodeString aRefreshToken);
void __fastcall Revoke(const UnicodeString aToken, const UnicodeString aTokenTypeHint = '');
void __fastcall Introspect(const UnicodeString aToken, const UnicodeString aTokenTypeHint = '');
void __fastcall Stop();
UnicodeString __fastcall GetDPoPProof(const UnicodeString aMethod, const UnicodeString aURL, const UnicodeString aAccessToken);
UnicodeString __fastcall GetDPoPJWKThumbprint();
void __fastcall GenerateDPoPKeyPair();
UnicodeString __fastcall PublicKeyToJWK(const UnicodeString aPEM);
```

| Methods | Description |
| --- | --- |
| `Start` | Starts the configured OAuth2 flow to obtain an access token. |
| `Refresh` | Requests a new access token using a refresh token. |
| `Revoke` | Revokes an access or refresh token per RFC 7009. |
| `Introspect` | Queries token status and metadata per RFC 7662. |
| `Stop` | Aborts any pending OAuth2 flow and shuts the local redirect server. |
| `GenerateDPoPKeyPair` | Creates a DPoP-compliant key pair and populates DPoPOptions. |
| `PublicKeyToJWK` | Converts a PEM-encoded public key to its JWK (JSON Web Key) representation. |

