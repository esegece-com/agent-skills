# TsgcHTTP_OAuth2_Client

unit: sgcHTTP
Edition: Standard

Add `sgcHTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

When a client needs a new Access Token, automatically starts an HTTP server to process response from Authorization server.

This component allows you to handle flow between client and the other roles, basically, when you set Active := True, opens a new Web Browser and requests user grant authorization, if successful, authorization server sends a token to application which is processed and with this token, client can connect to resource server. This component, starts a simple HTTP server which handles authorization server responses and uses an HTTP client to request Access Tokens.

GrantType

Client supports the following types of Authorization:

**auth2Code:** It's used to perform authentication and authorization in the majority of application types, including single page applications, web applications, and natively installed applications. The flow enables apps to securely acquire access_tokens that can be used to access resources secured, as well as refresh tokens to get additional access_tokens, and ID tokens for the signed in user.

**auth2CodePKCE:** it's the same authentication flow than auth2Code with PKCE enabled. PKCE (Proof Key for Code Exchange) is a security extension for OAuth 2.0, designed to enhance the security of authorization flows for native and single-page applications. It mitigates the risk of interception attacks, especially in public clients where the authorization code might be exposed to interception in transit. Usually this option is used in native and mobile apps.

auth2ClientCredentials: This type of grant is commonly used for server-to-server interactions that must run in the background, without immediate interaction with a user. These types of applications are often referred to as daemons or service accounts.

**auth2DeviceCode:** Device Authorization Grant (RFC 8628) for input-constrained devices such as smart TVs, media consoles, and IoT devices that lack a browser or have limited input capabilities. The device displays a user code and verification URI; the user visits the URI on a secondary device (phone or computer) and enters the code to authorize.

LocalServerOptions

When a client needs a new Access Token, automatically starts an HTTP server to process response from Authorization server. This server is transparent for user and usually works in localhost. By default uses port 8080 but you can change if needed.

- **IP:** IP server listening, example: 127.0.0.1
- **Port:** by default 8080. When using GrantType = auth2CodePKCE (for desktop and native application), you can set the value of the port to zero and the server will choose a random port.
- **RedirectURL:** (optional) allows customizing the redirect URL, example: http://localhost:8080/oauth/.
- **SSL:** enable this property if local server runs on a secure port (*only supported by Professional and Enterprise Editions).
- **SSLOptions:** allows customizing the SSL properties of server (*only supported by Professional and Enterprise Editions).
- **LogOptions:** allows you to save the log of the Requests/Responses received and sent by the HTTP Internal Server (*Only for Professional and Enterprise Editions).
  - **Enabled:** set to True to enable the log to file.
  - **FileName:** set the file name to store the log file.

AuthorizationServerOptions

Here you must set URL for Authorization and Acces Token, usually these are provided in API specification. Scope is a list of all scopes requested by client. Example:

- **AuthURL:** https://accounts.google.com/o/oauth2/auth
- **TokenURL:** https://accounts.google.com/o/oauth2/token
- **Scope:** https://mail.google.com/
- **RevocationURL:** URL for token revocation endpoint (required for Revoke method). Example: https://accounts.google.com/o/oauth2/revoke
- **IntrospectionURL:** URL for token introspection endpoint (required for Introspect method). Example: https://accounts.google.com/o/oauth2/introspect

OAuth2Options

ClientId is a mandatory field which informs server which is the identification of client. Check your API specification to know how get a ClientId. The same applies for client secret.

Sometimes, server requires a user and password to connect using Basic Authentication, if this is the case, you can setup this in Username/Password fields. Example:

- **GrantType:** Authorization flow type
  - **auth2Code:** trusted apps, like a web-server.
  - **auth2CodePKCE:** untrusted native or mobile apps.
  - **auth2ClientCredentials:** automated apps without user interaction.
  - **auth2ResourceOwnerPassword:** allows an application to sign in the user by directly handling their password
  - **auth2DeviceCode:** Device Authorization Grant (RFC 8628) for input-constrained devices without a browser or with limited input capabilities.
- **ClientId:** 180803918307-eqjtm20gqfhcs6gjklbbrreng022mqqc.apps.googleusercontent.com
- **ClientSecret:** _by1iYYrvVHxC2Z8TbtNEYJN
- **Username:**
- **Password:**

HTTPClientOptions

Here you can customize the Client Options when connects to HTTP Server to request a new token.

**TLSOptions:** if TLS enabled, here you can customize some TLS properties.

**ALPNProtocols:** list of the ALPN protocols which will be sent to server.

**RootCertFile:** path to root certificate file.

**CertFile:** path to certificate file.

**KeyFile:** path to certificate key file.

**Password:** if certificate is secured with a password, set here.

**VerifyCertificate:** if certificate must be verified, enable this property.

**VerifyDepth:** is an Integer property that represents the maximum number of links permitted when verification is performed for the X.509 certificate.

**Version:** by default uses TLS 1.0, if server requires a higher TLS version, here can be selected.

**IOHandler:** select which library you will use to connect using TLS.

**iohOpenSSL:** uses OpenSSL library and is the default for Indy components. Requires to deploy openssl libraries for win32/win64.

**iohSChannel:** uses Secure Channel which is a security protocol implemented by Microsoft for Windows, doesn't require to deploy openssl libraries. Only works in Windows 32/64 bits.

**OpenSSL_Options:** allows defining which OpenSSL API will be used.

**APIVersion:** allows defining which OpenSSL API will be used.

**oslAPI_1_0:** uses API 1.0 OpenSSL, it's latest supported by Indy

**oslAPI_1_1:** uses API 1.1 OpenSSL, requires our custom Indy library and allows using OpenSSL 1.1.1 libraries (with TLS 1.3 support).

**oslAPI_3_0:** uses API 3.0 OpenSSL, requires our custom Indy library and allows using OpenSSL 3.0.0 libraries (with TLS 1.3 support).

**LibPath:** here you can configure where are located the openSSL libraries

**oslpNone:** this is the default, the openSSL libraries should be in the same folder where is the binary or in a known path.

**oslpDefaultFolder:** sets automatically the openSSL path where the libraries should be located for all IDE personalities.

**oslpCustomFolder:** if this is the option selected, define the full path in the property LibPathCustom.

**LibPathCustom:** when LibPath = oslpCustomFolder define here the full path where are located the openSSL libraries.

**UnixSymLinks:** enable or disable the loading of SymLinks under Unix systems (by default is enabled, except under OSX64):

**oslsSymLinksDefault:** by default are enabled except under OSX64 (after MacOS Monterey fails trying to load the library without version.).

**oslsSymLinksLoadFirst:** Load SymLinks and do before trying to load the version libraries.

**oslsSymLinksLoad:** Load SymLinks after trying to load the version libraries.

**oslsSymLinksDontLoad:** don't load the SymLinks.

**SChannel_Options:** allows you to use a certificate from Windows Certificate Store.

**CertHash:** is the certificate Hash. You can find the certificate Hash running a dir command in powershell.

**CertStoreName:** the store name where is stored the certificate. Select one of below:

**scsnMY** (the default)

scsnCA

scsnRoot

scsnTrust

**CertStorePath:** the store path where is stored the certificate. Select one of below:

**scspStoreCurrentUser** (the default)

scspStoreLocalMachine

**LogOptions:** if a filename is set, it will save a log of HTTP requests/responses of the HTTP client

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
| `OnBeforeAuthorizeCode: TsgcOnAuth2BeforeAuthorizeCode` | [TsgcOnAuth2BeforeAuthorizeCode](../types/TsgcOnAuth2BeforeAuthorizeCode.md) | `__property TsgcOnAuth2BeforeAuthorizeCode OnBeforeAuthorizeCode;` | Fires before the client opens the browser to request user authorization. |
| `OnAfterAuthorizeCode: TsgcOnAuth2AfterAuthorizeCode` | [TsgcOnAuth2AfterAuthorizeCode](../types/TsgcOnAuth2AfterAuthorizeCode.md) | `__property TsgcOnAuth2AfterAuthorizeCode OnAfterAuthorizeCode;` | Fires when the authorization server redirects back with the authorization code. |
| `OnErrorAuthorizeCode: TsgcOnAuth2ErrorAuthorizeCode` | [TsgcOnAuth2ErrorAuthorizeCode](../types/TsgcOnAuth2ErrorAuthorizeCode.md) | `__property TsgcOnAuth2ErrorAuthorizeCode OnErrorAuthorizeCode;` | Fires when the authorization server returns an error during the authorization code step. |
| `OnBeforeAccessToken: TsgcOnAuth2BeforeAccessToken` | [TsgcOnAuth2BeforeAccessToken](../types/TsgcOnAuth2BeforeAccessToken.md) | `__property TsgcOnAuth2BeforeAccessToken OnBeforeAccessToken;` | Fires before the client posts to the token endpoint to exchange the code for an access token. |
| `OnAfterAccessToken: TsgcOnAuth2AfterAccessToken` | [TsgcOnAuth2AfterAccessToken](../types/TsgcOnAuth2AfterAccessToken.md) | `__property TsgcOnAuth2AfterAccessToken OnAfterAccessToken;` | Fires when the token endpoint returns a successful access-token response. |
| `OnErrorAccessToken: TsgcOnAuth2ErrorAccessToken` | [TsgcOnAuth2ErrorAccessToken](../types/TsgcOnAuth2ErrorAccessToken.md) | `__property TsgcOnAuth2ErrorAccessToken OnErrorAccessToken;` | Fires when the token endpoint rejects the access-token request. |
| `OnBeforeRefreshToken: TsgcOnAuth2BeforeRefreshToken` | [TsgcOnAuth2BeforeRefreshToken](../types/TsgcOnAuth2BeforeRefreshToken.md) | `__property TsgcOnAuth2BeforeRefreshToken OnBeforeRefreshToken;` | Fires before the client posts to the token endpoint to redeem the refresh token. |
| `OnAfterRefreshToken: TsgcOnAuth2AfterRefreshToken` | [TsgcOnAuth2AfterRefreshToken](../types/TsgcOnAuth2AfterRefreshToken.md) | `__property TsgcOnAuth2AfterRefreshToken OnAfterRefreshToken;` | Fires when the token endpoint returns a new access token from a refresh_token grant. |
| `OnErrorRefreshToken: TsgcOnAuth2ErrorRefreshToken` | [TsgcOnAuth2ErrorRefreshToken](../types/TsgcOnAuth2ErrorRefreshToken.md) | `__property TsgcOnAuth2ErrorRefreshToken OnErrorRefreshToken;` | Fires when the token endpoint rejects the refresh_token grant. |
| `OnHTTPResponse: TsgcOnAuth2HTTPResponse` | [TsgcOnAuth2HTTPResponse](../types/TsgcOnAuth2HTTPResponse.md) | `__property TsgcOnAuth2HTTPResponse OnHTTPResponse;` | Fires just before the local HTTP server sends the browser-facing response after the authorization redirect. |
| `OnBeforeRevokeToken: TsgcOnAuth2BeforeRevokeToken` | [TsgcOnAuth2BeforeRevokeToken](../types/TsgcOnAuth2BeforeRevokeToken.md) | `__property TsgcOnAuth2BeforeRevokeToken OnBeforeRevokeToken;` | Fires before the client posts to the revocation endpoint (RFC 7009). |
| `OnAfterRevokeToken: TsgcOnAuth2AfterRevokeToken` | [TsgcOnAuth2AfterRevokeToken](../types/TsgcOnAuth2AfterRevokeToken.md) | `__property TsgcOnAuth2AfterRevokeToken OnAfterRevokeToken;` | Fires after the revocation endpoint successfully invalidates the token. |
| `OnErrorRevokeToken: TsgcOnAuth2ErrorRevokeToken` | [TsgcOnAuth2ErrorRevokeToken](../types/TsgcOnAuth2ErrorRevokeToken.md) | `__property TsgcOnAuth2ErrorRevokeToken OnErrorRevokeToken;` | Fires when the revocation endpoint returns an error. |
| `OnBeforeIntrospectToken: TsgcOnAuth2BeforeIntrospectToken` | [TsgcOnAuth2BeforeIntrospectToken](../types/TsgcOnAuth2BeforeIntrospectToken.md) | `__property TsgcOnAuth2BeforeIntrospectToken OnBeforeIntrospectToken;` | Fires before the client posts to the introspection endpoint (RFC 7662). |
| `OnAfterIntrospectToken: TsgcOnAuth2AfterIntrospectToken` | [TsgcOnAuth2AfterIntrospectToken](../types/TsgcOnAuth2AfterIntrospectToken.md) | `__property TsgcOnAuth2AfterIntrospectToken OnAfterIntrospectToken;` | Fires after the introspection endpoint returns the token metadata. |
| `OnErrorIntrospectToken: TsgcOnAuth2ErrorIntrospectToken` | [TsgcOnAuth2ErrorIntrospectToken](../types/TsgcOnAuth2ErrorIntrospectToken.md) | `__property TsgcOnAuth2ErrorIntrospectToken OnErrorIntrospectToken;` | Fires when the introspection endpoint returns an error. |
| `OnDeviceCode: TsgcOnAuth2DeviceCode` | [TsgcOnAuth2DeviceCode](../types/TsgcOnAuth2DeviceCode.md) | `__property TsgcOnAuth2DeviceCode OnDeviceCode;` | Fires when the Device Code flow issues the user code that must be entered on a secondary device (RFC 8628). |
| `OnDeviceCodeExpired: TsgcOnAuth2DeviceCodeExpired` | [TsgcOnAuth2DeviceCodeExpired](../types/TsgcOnAuth2DeviceCodeExpired.md) | `__property TsgcOnAuth2DeviceCodeExpired OnDeviceCodeExpired;` | Fires when the device code expires before the user completes authorization. |
| `OnDPoPSign: TsgcOnDPoPSignEvent` | [TsgcOnDPoPSignEvent](../types/TsgcOnDPoPSignEvent.md) | `__property TsgcOnDPoPSignEvent OnDPoPSign;` | Fires when a DPoP proof needs to be signed, allowing the application to override the default signing implementation. |
| `OnBeforeTokenExchange: TsgcOnAuth2BeforeTokenExchange` | [TsgcOnAuth2BeforeTokenExchange](../types/TsgcOnAuth2BeforeTokenExchange.md) | `__property TsgcOnAuth2BeforeTokenExchange OnBeforeTokenExchange;` |  |
| `OnAfterTokenExchange: TsgcOnAuth2AfterTokenExchange` | [TsgcOnAuth2AfterTokenExchange](../types/TsgcOnAuth2AfterTokenExchange.md) | `__property TsgcOnAuth2AfterTokenExchange OnAfterTokenExchange;` |  |
| `OnErrorTokenExchange: TsgcOnAuth2ErrorTokenExchange` | [TsgcOnAuth2ErrorTokenExchange](../types/TsgcOnAuth2ErrorTokenExchange.md) | `__property TsgcOnAuth2ErrorTokenExchange OnErrorTokenExchange;` |  |
| `OnAuthToken: TsgcOnAuthToken` | [TsgcOnAuthToken](../types/TsgcOnAuthToken.md) | `__property TsgcOnAuthToken OnAuthToken;` |  |
| `OnAuthTokenError: TsgcOnAuthTokenError` | [TsgcOnAuthTokenError](../types/TsgcOnAuthTokenError.md) | `__property TsgcOnAuthTokenError OnAuthTokenError;` |  |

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

## Method details

### Start

Starts the configured OAuth2 flow to obtain an access token.

```pascal
procedure Start;
```

```cpp
void __fastcall Start();
```

**Remarks**

Kicks off the grant type selected in `AuthenticationType`. For **auth2Code** it spins up the internal redirect server and opens the user's default browser to the authorization URL; for **auth2DeviceCode** it requests a device/user code pair and starts polling the token endpoint; for **auth2Password** and **auth2ClientCredentials** it posts credentials directly to the token endpoint. Make sure `AuthorizationServerOptions` (AuthorizationURL, AccessTokenURL, ClientId, ClientSecret, Scope) are configured before calling.

**Example**

```pascal
oAuth2.AuthenticationType := auth2Code;
oAuth2.AuthorizationServerOptions.AuthorizationURL := 'https://accounts.google.com/o/oauth2/auth';
oAuth2.AuthorizationServerOptions.AccessTokenURL := 'https://accounts.google.com/o/oauth2/token';
oAuth2.AuthorizationServerOptions.ClientId := 'your-client-id';
oAuth2.AuthorizationServerOptions.ClientSecret := 'your-client-secret';
oAuth2.AuthorizationServerOptions.Scope := 'https://www.googleapis.com/auth/gmail.readonly';
oAuth2.Start;
```

```cpp
oAuth2->AuthenticationType = auth2Code;
oAuth2->AuthorizationServerOptions->ClientId = "your-client-id";
oAuth2->AuthorizationServerOptions->ClientSecret = "your-client-secret";
oAuth2->Start();
```

### Refresh

Requests a new access token using a refresh token.

```pascal
procedure Refresh(const aRefreshToken: String);
```

```cpp
void __fastcall Refresh(const UnicodeString aRefreshToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aRefreshToken` | `const String` | The refresh token previously obtained from the authorization server (typically from `CurrentRefreshToken` or the `OnAfterAccessToken` event). |

**Remarks**

Posts `grant_type=refresh_token` to `AuthorizationServerOptions.AccessTokenURL` to obtain a new access token without user interaction. Use this when `AccessToken` has expired (see `Expires_In`) but the refresh token is still valid. The `OnBeforeRefreshToken`, `OnAfterRefreshToken` and `OnErrorRefreshToken` events fire around the request.

**Example**

```pascal
oAuth2.Refresh(oAuth2.CurrentRefreshToken);
```

```cpp
oAuth2->Refresh(oAuth2->CurrentRefreshToken);
```

### Revoke

Revokes an access or refresh token per RFC 7009.

```pascal
procedure Revoke(const aToken: String; const aTokenTypeHint: String = '');
```

```cpp
void __fastcall Revoke(const UnicodeString aToken, const UnicodeString aTokenTypeHint = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToken` | `const String` | The access or refresh token to invalidate at the authorization server. |
| `aTokenTypeHint` | `const String` | Optional hint about the token type, typically `'access_token'` or `'refresh_token'`. Defaults to an empty string, which lets the server infer the type. |

**Remarks**

Sends a POST request to `AuthorizationServerOptions.RevocationURL` as defined in RFC 7009, asking the authorization server to invalidate the supplied token. Requires `AuthorizationServerOptions.RevocationURL` to be set. The `OnBeforeRevokeToken`, `OnAfterRevokeToken` and `OnErrorRevokeToken` events are raised during the operation.

**Example**

```pascal
// Revoke the current access token
OAuth2Client.Revoke(OAuth2Client.AccessToken, 'access_token');
// Revoke a refresh token
OAuth2Client.Revoke(OAuth2Client.CurrentRefreshToken, 'refresh_token');
// Revoke without specifying the token type hint
OAuth2Client.Revoke(OAuth2Client.AccessToken);
```

```cpp
OAuth2Client->Revoke(OAuth2Client->AccessToken, "access_token");
OAuth2Client->Revoke(OAuth2Client->CurrentRefreshToken, "refresh_token");
```

### Introspect

Queries token status and metadata per RFC 7662.

```pascal
procedure Introspect(const aToken: String; const aTokenTypeHint: String = '');
```

```cpp
void __fastcall Introspect(const UnicodeString aToken, const UnicodeString aTokenTypeHint = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToken` | `const String` | The access or refresh token whose state should be queried. |
| `aTokenTypeHint` | `const String` | Optional hint about the token type, typically `'access_token'` or `'refresh_token'`. Defaults to an empty string. |

**Remarks**

Sends a POST request to `AuthorizationServerOptions.IntrospectionURL` as defined in RFC 7662. The server responds with a JSON document indicating whether the token is `active` plus metadata such as `scope`, `client_id`, `username`, and `exp`. Requires `AuthorizationServerOptions.IntrospectionURL` to be set. Results are delivered via `OnAfterIntrospectToken`; errors via `OnErrorIntrospectToken`.

**Example**

```pascal
// Introspect the current access token
OAuth2Client.Introspect(OAuth2Client.AccessToken, 'access_token');
// Introspect without specifying the token type hint
OAuth2Client.Introspect(OAuth2Client.AccessToken);
```

```cpp
OAuth2Client->Introspect(OAuth2Client->AccessToken, "access_token");
```

### Stop

Aborts any pending OAuth2 flow and shuts the local redirect server.

```pascal
procedure Stop;
```

```cpp
void __fastcall Stop();
```

**Remarks**

Cancels any in-progress authorization flow started by Start, stops the internal HTTP server listening on the redirect URL, and cancels device-code polling timers. Safe to call even if no flow is active. Call this when the user cancels the login, when the component is shutting down, or before reconfiguring the authentication type.

**Example**

```pascal
oAuth2.Stop;
```

```cpp
oAuth2->Stop();
```

### GenerateDPoPKeyPair

Creates a DPoP-compliant key pair and populates DPoPOptions.

```pascal
procedure GenerateDPoPKeyPair;
```

```cpp
void __fastcall GenerateDPoPKeyPair();
```

**Remarks**

Generates a fresh public/private key pair according to `DPoPOptions.Algorithm` (**dpopES256** produces an EC P-256 pair; **dpopRS256** expects keys to be provided externally). On success, the method writes the private key PEM into `DPoPOptions.PrivateKey` and the public key JWK JSON into `DPoPOptions.PublicKeyJWK`, ready for signing DPoP proofs as described in RFC 9449. Requires OpenSSL EC support to be compiled in (`SGC_SSL_EC`); raises an exception otherwise.

**Example**

```pascal
oAuth2.DPoPOptions.Enabled := True;
oAuth2.DPoPOptions.Algorithm := dpopES256;
oAuth2.GenerateDPoPKeyPair;
// DPoPOptions.PrivateKey and DPoPOptions.PublicKeyJWK are now populated
oAuth2.Start;
```

```cpp
oAuth2->DPoPOptions->Enabled = true;
oAuth2->DPoPOptions->Algorithm = dpopES256;
oAuth2->GenerateDPoPKeyPair();
oAuth2->Start();
```

### PublicKeyToJWK

Converts a PEM-encoded public key to its JWK (JSON Web Key) representation.

```pascal
function PublicKeyToJWK(const aPEM: String): String;
```

```cpp
UnicodeString __fastcall PublicKeyToJWK(const UnicodeString aPEM);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPEM` | `const String` | A PEM-encoded public key (EC P-256 or RSA) to be converted to JWK. |

**Returns:** The public key serialized as a JWK JSON string (for example `{"kty":"EC","crv":"P-256","x":"...","y":"..."}`), suitable for assignment to `DPoPOptions.PublicKeyJWK` or for registration with the authorization server.

**Remarks**

Use this helper when you already have an externally generated key pair and need to publish the public half in JWK form (for example to register a client assertion key or to populate `DPoPOptions.PublicKeyJWK` without calling GenerateDPoPKeyPair). The input must be a single PEM block containing `-----BEGIN PUBLIC KEY-----`/`-----END PUBLIC KEY-----`.

**Example**

```pascal
var
  vJWK: String;
begin
  vJWK := oAuth2.PublicKeyToJWK(oAuth2.DPoPOptions.PrivateKey.Text);
  oAuth2.DPoPOptions.PublicKeyJWK := vJWK;
end;
```

```cpp
UnicodeString vJWK = oAuth2->PublicKeyToJWK(oAuth2->DPoPOptions->PrivateKey->Text);
oAuth2->DPoPOptions->PublicKeyJWK = vJWK;
```

