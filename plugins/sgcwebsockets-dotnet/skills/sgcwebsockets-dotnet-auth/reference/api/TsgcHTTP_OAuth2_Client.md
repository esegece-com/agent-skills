# TsgcHTTP_OAuth2_Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

| Property | Type | Description |
| --- | --- | --- |
| `string AccessToken { get; }` | `string` | |
| `TsgcHTTPOAuth_AuthorizationServer AuthorizationServerOptions { get; set; }` | [TsgcHTTPOAuth_AuthorizationServer](../types/TsgcHTTPOAuth_AuthorizationServer.md) | Endpoints published by the external OAuth 2.0 authorization server the client talks to. |
| `int CurrentExpiresIn { get; }` | `int` | |
| `string CurrentRefreshToken { get; }` | `string` | |
| `string CurrentToken { get; }` | `string` | |
| `string CurrentTokenData { get; }` | `string` | |
| `string CurrentTokenType { get; }` | `string` | |
| `string DPoPNonce { get; }` | `string` | |
| `TsgcHTTPOAuth2_DPoP_Options DPoPOptions { get; set; }` | [TsgcHTTPOAuth2_DPoP_Options](../types/TsgcHTTPOAuth2_DPoP_Options.md) | DPoP (Demonstrating Proof-of-Possession, RFC 9449) key material and signing options attached to token requests and protected resource calls. |
| `TsgcHTTPClient_Options HTTPClientOptions { get; set; }` | [TsgcHTTPClient_Options](../types/TsgcHTTPClient_Options.md) | TLS and logging configuration of the internal HTTP client used to POST to the token, revocation and introspection endpoints. |
| `string IdentityAssertion { get; }` | `string` | |
| `TsgcHTTPOAuth2_IdentityAssertion_Options IdentityAssertionOptions { get; set; }` | [TsgcHTTPOAuth2_IdentityAssertion_Options](../types/TsgcHTTPOAuth2_IdentityAssertion_Options.md) | |
| `string LastError { get; }` | `string` | |
| `TsgcHTTPOAuth_LocalServerOptions LocalServerOptions { get; set; }` | [TsgcHTTPOAuth_LocalServerOptions](../types/TsgcHTTPOAuth_LocalServerOptions.md) | Configuration for the local HTTP listener that receives the authorization-code redirect from the browser. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `TsgcHTTPOAuth2_Options OAuth2Options { get; set; }` | [TsgcHTTPOAuth2_Options](../types/TsgcHTTPOAuth2_Options.md) | Client identity and grant-type selection driving the OAuth 2.0 flow. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `string TokenType { get; }` | `string` | |
| `string Version { get; }` | `string` | Read-only string exposing the sgcWebSockets library version. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAfterAccessToken` | [TsgcOnAuth2AfterAccessToken](../types/TsgcOnAuth2AfterAccessToken.md) | Fires when the token endpoint returns a successful access-token response. |
| `OnAfterAuthorizeCode` | [TsgcOnAuth2AfterAuthorizeCode](../types/TsgcOnAuth2AfterAuthorizeCode.md) | Fires when the authorization server redirects back with the authorization code. |
| `OnAfterIntrospectToken` | [TsgcOnAuth2AfterIntrospectToken](../types/TsgcOnAuth2AfterIntrospectToken.md) | Fires after the introspection endpoint returns the token metadata. |
| `OnAfterRefreshToken` | [TsgcOnAuth2AfterRefreshToken](../types/TsgcOnAuth2AfterRefreshToken.md) | Fires when the token endpoint returns a new access token from a refresh_token grant. |
| `OnAfterRevokeToken` | [TsgcOnAuth2AfterRevokeToken](../types/TsgcOnAuth2AfterRevokeToken.md) | Fires after the revocation endpoint successfully invalidates the token. |
| `OnAfterTokenExchange` | [TsgcOnAuth2AfterTokenExchange](../types/TsgcOnAuth2AfterTokenExchange.md) | |
| `OnAuthToken` | [TsgcOnAuthToken](../types/TsgcOnAuthToken.md) | |
| `OnAuthTokenError` | [TsgcOnAuthTokenError](../types/TsgcOnAuthTokenError.md) | |
| `OnBeforeAccessToken` | [TsgcOnAuth2BeforeAccessToken](../types/TsgcOnAuth2BeforeAccessToken.md) | Fires before the client posts to the token endpoint to exchange the code for an access token. |
| `OnBeforeAuthorizeCode` | [TsgcOnAuth2BeforeAuthorizeCode](../types/TsgcOnAuth2BeforeAuthorizeCode.md) | Fires before the client opens the browser to request user authorization. |
| `OnBeforeIntrospectToken` | [TsgcOnAuth2BeforeIntrospectToken](../types/TsgcOnAuth2BeforeIntrospectToken.md) | Fires before the client posts to the introspection endpoint (RFC 7662). |
| `OnBeforeRefreshToken` | [TsgcOnAuth2BeforeRefreshToken](../types/TsgcOnAuth2BeforeRefreshToken.md) | Fires before the client posts to the token endpoint to redeem the refresh token. |
| `OnBeforeRevokeToken` | [TsgcOnAuth2BeforeRevokeToken](../types/TsgcOnAuth2BeforeRevokeToken.md) | Fires before the client posts to the revocation endpoint (RFC 7009). |
| `OnBeforeTokenExchange` | [TsgcOnAuth2BeforeTokenExchange](../types/TsgcOnAuth2BeforeTokenExchange.md) | |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDPoPSign` | [TsgcOnDPoPSignEvent](../types/TsgcOnDPoPSignEvent.md) | Fires when a DPoP proof needs to be signed, allowing the application to override the default signing implementation. |
| `OnDeviceCode` | [TsgcOnAuth2DeviceCode](../types/TsgcOnAuth2DeviceCode.md) | Fires when the Device Code flow issues the user code that must be entered on a secondary device (RFC 8628). |
| `OnDeviceCodeExpired` | [TsgcOnAuth2DeviceCodeExpired](../types/TsgcOnAuth2DeviceCodeExpired.md) | Fires when the device code expires before the user completes authorization. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnErrorAccessToken` | [TsgcOnAuth2ErrorAccessToken](../types/TsgcOnAuth2ErrorAccessToken.md) | Fires when the token endpoint rejects the access-token request. |
| `OnErrorAuthorizeCode` | [TsgcOnAuth2ErrorAuthorizeCode](../types/TsgcOnAuth2ErrorAuthorizeCode.md) | Fires when the authorization server returns an error during the authorization code step. |
| `OnErrorIntrospectToken` | [TsgcOnAuth2ErrorIntrospectToken](../types/TsgcOnAuth2ErrorIntrospectToken.md) | Fires when the introspection endpoint returns an error. |
| `OnErrorRefreshToken` | [TsgcOnAuth2ErrorRefreshToken](../types/TsgcOnAuth2ErrorRefreshToken.md) | Fires when the token endpoint rejects the refresh_token grant. |
| `OnErrorRevokeToken` | [TsgcOnAuth2ErrorRevokeToken](../types/TsgcOnAuth2ErrorRevokeToken.md) | Fires when the revocation endpoint returns an error. |
| `OnErrorTokenExchange` | [TsgcOnAuth2ErrorTokenExchange](../types/TsgcOnAuth2ErrorTokenExchange.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnHTTPResponse` | [TsgcOnAuth2HTTPResponse](../types/TsgcOnAuth2HTTPResponse.md) | Fires just before the local HTTP server sends the browser-facing response after the authorization redirect. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `void ExchangeAuthorizationCode(string aCode)` | `void` | |
| `void GenerateDPoPKeyPair()` | `void` | Creates a DPoP-compliant key pair and populates DPoPOptions. |
| `string GetAuthorizationURL()` | `string` | |
| `string GetDPoPJWKThumbprint()` | `string` | |
| `string GetDPoPProof(string aMethod, string aURL, string aAccessToken)` | `string` | |
| `void Introspect(string aToken, string aTokenTypeHint)` | `void` | Queries token status and metadata per RFC 7662. |
| `string PublicKeyToJWK(string aPEM)` | `string` | Converts a PEM-encoded public key to its JWK (JSON Web Key) representation. |
| `void QueueClear()` | `void` | |
| `void Refresh(string aRefreshToken)` | `void` | Requests a new access token using a refresh token. |
| `void Revoke(string aToken, string aTokenTypeHint)` | `void` | Revokes an access or refresh token per RFC 7009. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Start()` | `void` | Starts the configured OAuth2 flow to obtain an access token. |
| `void Stop()` | `void` | Aborts any pending OAuth2 flow and shuts the local redirect server. |

## Method details

### GenerateDPoPKeyPair

Creates a DPoP-compliant key pair and populates DPoPOptions.

```csharp
void GenerateDPoPKeyPair();
```

**Remarks**

Generates a fresh public/private key pair according to `DPoPOptions.Algorithm` (**dpopES256** produces an EC P-256 pair; **dpopRS256** expects keys to be provided externally). On success, the method writes the private key PEM into `DPoPOptions.PrivateKey` and the public key JWK JSON into `DPoPOptions.PublicKeyJWK`, ready for signing DPoP proofs as described in RFC 9449. Requires OpenSSL EC support to be compiled in (`SGC_SSL_EC`); raises an exception otherwise.

**Example**

```csharp
oAuth2.DPoPOptions.Enabled = true;
oAuth2.DPoPOptions.Algorithm = TsgcHTTPOAuth2_DPoP_Algorithm.dpopES256;
oAuth2.GenerateDPoPKeyPair();
oAuth2.Start();
```

### Introspect

Queries token status and metadata per RFC 7662.

```csharp
void Introspect(string aToken, string aTokenTypeHint);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToken` | `string` | The access or refresh token whose state should be queried. |
| `aTokenTypeHint` | `string` | Optional hint about the token type, typically `'access_token'` or `'refresh_token'`. Defaults to an empty string. |

**Remarks**

Sends a POST request to `AuthorizationServerOptions.IntrospectionURL` as defined in RFC 7662. The server responds with a JSON document indicating whether the token is `active` plus metadata such as `scope`, `client_id`, `username`, and `exp`. Requires `AuthorizationServerOptions.IntrospectionURL` to be set. Results are delivered via `OnAfterIntrospectToken`; errors via `OnErrorIntrospectToken`.

**Example**

```csharp
OAuth2Client.Introspect(OAuth2Client.AccessToken, "access_token");
```

### PublicKeyToJWK

Converts a PEM-encoded public key to its JWK (JSON Web Key) representation.

```csharp
string PublicKeyToJWK(string aPEM);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPEM` | `string` | A PEM-encoded public key (EC P-256 or RSA) to be converted to JWK. |

**Returns:** The public key serialized as a JWK JSON string (for example `{"kty":"EC","crv":"P-256","x":"...","y":"..."}`), suitable for assignment to `DPoPOptions.PublicKeyJWK` or for registration with the authorization server. (`string`)

**Remarks**

Use this helper when you already have an externally generated key pair and need to publish the public half in JWK form (for example to register a client assertion key or to populate `DPoPOptions.PublicKeyJWK` without calling GenerateDPoPKeyPair). The input must be a single PEM block containing `-----BEGIN PUBLIC KEY-----`/`-----END PUBLIC KEY-----`.

**Example**

```csharp
string vJWK = oAuth2.PublicKeyToJWK(oAuth2.DPoPOptions.PrivateKey.Text);
oAuth2.DPoPOptions.PublicKeyJWK = vJWK;
```

### Refresh

Requests a new access token using a refresh token.

```csharp
void Refresh(string aRefreshToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aRefreshToken` | `string` | The refresh token previously obtained from the authorization server (typically from `CurrentRefreshToken` or the `OnAfterAccessToken` event). |

**Remarks**

Posts `grant_type=refresh_token` to `AuthorizationServerOptions.AccessTokenURL` to obtain a new access token without user interaction. Use this when `AccessToken` has expired (see `Expires_In`) but the refresh token is still valid. The `OnBeforeRefreshToken`, `OnAfterRefreshToken` and `OnErrorRefreshToken` events fire around the request.

**Example**

```csharp
oAuth2.Refresh(oAuth2.CurrentRefreshToken);
```

### Revoke

Revokes an access or refresh token per RFC 7009.

```csharp
void Revoke(string aToken, string aTokenTypeHint);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToken` | `string` | The access or refresh token to invalidate at the authorization server. |
| `aTokenTypeHint` | `string` | Optional hint about the token type, typically `'access_token'` or `'refresh_token'`. Defaults to an empty string, which lets the server infer the type. |

**Remarks**

Sends a POST request to `AuthorizationServerOptions.RevocationURL` as defined in RFC 7009, asking the authorization server to invalidate the supplied token. Requires `AuthorizationServerOptions.RevocationURL` to be set. The `OnBeforeRevokeToken`, `OnAfterRevokeToken` and `OnErrorRevokeToken` events are raised during the operation.

**Example**

```csharp
OAuth2Client.Revoke(OAuth2Client.AccessToken, "access_token");
OAuth2Client.Revoke(OAuth2Client.CurrentRefreshToken, "refresh_token");
```

### Start

Starts the configured OAuth2 flow to obtain an access token.

```csharp
void Start();
```

**Remarks**

Kicks off the grant type selected in `AuthenticationType`. For **auth2Code** it spins up the internal redirect server and opens the user's default browser to the authorization URL; for **auth2DeviceCode** it requests a device/user code pair and starts polling the token endpoint; for **auth2Password** and **auth2ClientCredentials** it posts credentials directly to the token endpoint. Make sure `AuthorizationServerOptions` (AuthorizationURL, AccessTokenURL, ClientId, ClientSecret, Scope) are configured before calling.

**Example**

```csharp
oAuth2.AuthenticationType = TsgcOAuth2AuthenticationType.auth2Code;
oAuth2.AuthorizationServerOptions.ClientId = "your-client-id";
oAuth2.AuthorizationServerOptions.ClientSecret = "your-client-secret";
oAuth2.Start();
```

### Stop

Aborts any pending OAuth2 flow and shuts the local redirect server.

```csharp
void Stop();
```

**Remarks**

Cancels any in-progress authorization flow started by Start, stops the internal HTTP server listening on the redirect URL, and cancels device-code polling timers. Safe to call even if no flow is active. Call this when the user cancels the login, when the component is shutting down, or before reconfiguring the authentication type.

**Example**

```csharp
oAuth2.Stop();
```

