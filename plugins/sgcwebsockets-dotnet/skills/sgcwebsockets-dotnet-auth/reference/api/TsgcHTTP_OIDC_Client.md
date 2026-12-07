# TsgcHTTP_OIDC_Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAuth_OIDC_Client

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

OpenID Connect client: discovery, sign in with PKCE and nonce, ID token validation and userinfo.

**TsgcHTTP_OIDC_Client** signs users in with any **OpenID Connect** provider (Google, Microsoft Entra ID, Okta, Auth0, Keycloak, AWS Cognito and others) and validates the **ID token** they return. It extends the TsgcHTTP_OAuth2_Client: the authorization code flow, the loopback server, the token requests, refresh and DPoP work as in OAuth 2.0, and the component adds discovery, PKCE and nonce by default, validation of the ID token against the keys of the provider, and the userinfo endpoint.

The unit also contains TsgcOIDCJWKS, a thread safe cache of the signing keys of an issuer, and the function sgcOIDC_ValidateIDToken, which validates tokens on the server side, for example the bearer tokens received by a REST API.

### Availability

TsgcHTTP_OIDC_Client is included in **sgcWebSockets Enterprise** and in the **sgcAuth** pack. The unit is `sgcAuth_OIDC_Client`. The HTTPS requests use OpenSSL, deploy the OpenSSL 3 libraries with the application.

### TLS and certificate verification

The discovery, JWKS, userinfo and token requests verify the server certificate by default (**HTTPClientOptions.TLSOptions.VerifyCertificate** is `True`). With the OpenSSL IO handler, OpenSSL does not read the Windows certificate store, so set **HTTPClientOptions.TLSOptions.RootCertFile** to a PEM file with the trusted root CA certificates (for example a `cacert.pem` bundle from curl.se), or on Windows set **HTTPClientOptions.TLSOptions.IOHandler := iohSChannel** to use the Windows certificate store instead. Without one of the two, the requests fail with an error that names the failing URL and explains that OpenSSL has no trusted root CA certificates.

### Discovery

Set **OIDCOptions.Issuer** and call **Discover**. The component reads `<Issuer>/.well-known/openid-configuration` over https, checks that the `issuer` of the document is the configured issuer, and sets **AuthorizationServerOptions.AuthURL**, **AuthorizationServerOptions.TokenURL**, **JWKSURI**, **UserInfoEndpoint** and **EndSessionEndpoint**. You do not need to call it before a sign in: **Start** discovers the provider when the issuer has not been discovered yet.

Typical issuers: `https://accounts.google.com`, `https://login.microsoftonline.com/<tenant-id>/v2.0`, `https://<domain>.okta.com`, `https://<tenant>.auth0.com/` and `https://<host>/realms/<realm>` for Keycloak. Type the issuer exactly as the provider publishes it, including a final slash when it has one.

### Sign in with PKCE and nonce

Register the application with the provider as a desktop or native application with a loopback redirect URL, then configure the client id, the scopes and the loopback server and call **Start**:

1. **Start** discovers the provider and adds the `openid` scope when it is missing.
2. With **OIDCOptions.UsePKCE** (the default) the authorization code grant becomes authorization code with PKCE (`auth2CodePKCE`).
3. A random `nonce` is created for every sign in and added to the authorization URL, then the browser opens the sign in page of the provider.
4. The provider redirects to the loopback server with the code and the component exchanges it for the access token and the ID token.
5. With **OIDCOptions.ValidateIDToken** (the default) the ID token is validated, including the nonce, and **OnOIDCIDToken** fires. **IDToken**, **IDTokenClaims** and **IDTokenValid** keep the result.

### OnOIDCIDToken

The event receives the claims of the ID token as a JSON string, whether the token is valid and the reason when it is not. Sign the user in only when `aValid` is True, and identify the user by the `sub` claim (together with the issuer), not by the email address.

The event runs in the thread of the loopback server, synchronize with the main thread before you update the user interface.

### UserInfo

After the sign in, **GetUserInfo** calls the userinfo endpoint of the provider with the access token and returns its JSON response, for example the name, the picture and the email of the user. Pass an access token to use a different one.

### Microsoft Entra ID multi-tenant applications

The issuers `https://login.microsoftonline.com/common/v2.0`, `.../organizations/v2.0` and `.../consumers/v2.0` do not identify one organization: their discovery document publishes the issuer as the template `https://login.microsoftonline.com/{tenantid}/v2.0`. The component accepts that template, and when it validates an ID token it requires a `tid` claim with a GUID value and an `iss` claim equal to the template filled with that `tid`.

Such a configuration accepts users of **any** Entra ID organization. Add the tenant ids of the organizations you accept to **OIDCOptions.AllowedTenants**: when the list is not empty, a token whose `tid` is not in the list is rejected with "Tenant ... is not an allowed tenant.". Personal Microsoft accounts use the tenant `9188040d-6c67-4c5b-b112-36a304b66dad`.

### Server-side validation: sgcOIDC_ValidateIDToken

A REST API or a WebSocket server that receives a token in the `Authorization: Bearer` header must check its signature and claims before it trusts it. The function **sgcOIDC_ValidateIDToken** does it with the keys of a TsgcOIDCJWKS cache. It is declared in the unit `sgcAuth_OIDC_Client`, and it is the same validation used by the component for the ID tokens.

| Name | Type | Description |
| --- | --- | --- |
| `aToken` | `const string` | The token in compact JWS format (header.payload.signature), at most 65536 characters. |
| `aJWKS` | `TsgcOIDCJWKS` | Key cache of the issuer. When its **JWKSURL** is set, the keys are downloaded on first use and when an unknown `kid` appears. |
| `aIssuer` | `const string` | Expected `iss` claim. It can contain `{tenantid}` for Entra ID multi-tenant issuers. |
| `aClientId` | `const string` | Expected audience: the `aud` claim must contain it. |
| `aNonce` | `const string` | Expected `nonce` claim. Pass an empty string when the token has no nonce to check, for example an access token. |
| `aClaims` | `out string` | The JSON payload of the token when it is valid, empty otherwise. |
| `aError` | `out string` | Reason of the failure, empty when the token is valid. |
| `aClockSkew` | `Integer` | Tolerance in seconds for `exp`, `nbf` and `iat`. Default 120. |
| `aAllowedTenants` | `TStrings` | Optional list of accepted `tid` values. Nil or empty accepts any tenant. |

The function returns True when the token is valid. It never raises an exception and it can be called from several threads with the same **TsgcOIDCJWKS**. Validate only tokens issued for your application: ID tokens, or access tokens that the provider issues for your own API (the audience is then the identifier of the API).

### Accepted algorithms and claim checks

- **Format.** The token must be a signed compact JWS with three Base64url parts. Headers with a `crit` parameter are rejected.
- **Algorithms.** Only `RS256`, `RS384`, `RS512`, `ES256` and `ES384` are accepted. `none` and the symmetric `HS256`, `HS384` and `HS512` are always rejected, so a token can not be forged with the public key used as an HMAC secret.
- **Key selection.** The key is chosen by the `kid` of the header and its type, algorithm and curve must match the algorithm of the token. A token without `kid` is accepted only when exactly one key matches. Keys marked for encryption (`use` other than `sig`), RSA keys shorter than 2048 bits, symmetric keys and unsupported curves are ignored.
- **Key rotation.** An unknown `kid` downloads the JWKS again, at most once every **RefetchInterval** seconds (60 by default).
- **iss.** Must be equal to the expected issuer, or match the `{tenantid}` template with the GUID of the `tid` claim.
- **tid.** Must be in the allowed tenants when the list is not empty.
- **aud and azp.** The audience must contain the client id. When it contains several values, `azp` is required and must be the client id.
- **exp.** Required, the token is rejected after `exp` plus the clock skew.
- **nbf.** Optional, the token is rejected before `nbf` minus the clock skew.
- **iat.** Required, it can not be in the future beyond the clock skew.
- **nonce.** When an expected nonce is given, the claim must be present and equal (constant time comparison).
- **Secure URLs.** The discovery document, the JWKS and the userinfo endpoint are only downloaded over https (http is only allowed for `localhost`, `127.0.0.1` and `[::1]`) and the size of the documents is limited.

### Inherited members

The OAuth 2.0 members are documented in the TsgcHTTP_OAuth2_Client reference: the properties AuthorizationServerOptions, OAuth2Options, LocalServerOptions, HTTPClientOptions and DPoPOptions, the methods Start, Stop, Refresh, Revoke and Introspect, and the events OnBeforeAuthorizeCode, OnAfterAccessToken, OnErrorAccessToken and the others. A refreshed ID token is validated too, without nonce, when the token response contains one.

### Demo

The demo **Demos\Delphi\Auth\07.OpenID_Connect** discovers Google or Microsoft Entra ID, signs in with PKCE and nonce, shows the validated claims and the userinfo response, and validates a pasted token with **sgcOIDC_ValidateIDToken**.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AccessToken { get; }` | `string` | |
| `TsgcHTTPOAuth_AuthorizationServer AuthorizationServerOptions { get; set; }` | [TsgcHTTPOAuth_AuthorizationServer](../types/TsgcHTTPOAuth_AuthorizationServer.md) | |
| `int CurrentExpiresIn { get; }` | `int` | |
| `string CurrentRefreshToken { get; }` | `string` | |
| `string CurrentToken { get; }` | `string` | |
| `string CurrentTokenData { get; }` | `string` | |
| `string CurrentTokenType { get; }` | `string` | |
| `string DPoPNonce { get; }` | `string` | |
| `TsgcHTTPOAuth2_DPoP_Options DPoPOptions { get; set; }` | [TsgcHTTPOAuth2_DPoP_Options](../types/TsgcHTTPOAuth2_DPoP_Options.md) | |
| `string DiscoveryDocument { get; }` | `string` | JSON of the last discovery document read by Discover. |
| `string EndSessionEndpoint { get; }` | `string` | URL of the end session (logout) endpoint, from the discovery document. |
| `TsgcHTTPClient_Options HTTPClientOptions { get; set; }` | [TsgcHTTPClient_Options](../types/TsgcHTTPClient_Options.md) | |
| `string IDToken { get; }` | `string` | The raw ID token of the last token response. |
| `string IDTokenClaims { get; }` | `string` | JSON claims of the last validated ID token. |
| `bool IDTokenValid { get; }` | `bool` | True when the last ID token passed the validation. |
| `string IdentityAssertion { get; }` | `string` | |
| `TsgcHTTPOAuth2_IdentityAssertion_Options IdentityAssertionOptions { get; set; }` | [TsgcHTTPOAuth2_IdentityAssertion_Options](../types/TsgcHTTPOAuth2_IdentityAssertion_Options.md) | |
| `TsgcOIDCJWKS JWKS { get; }` | [TsgcOIDCJWKS](../types/TsgcOIDCJWKS.md) | Cache of the signing keys of the provider used to validate the ID tokens. |
| `string JWKSURI { get; }` | `string` | URL of the JSON Web Key Set of the provider, from the discovery document. |
| `string LastError { get; }` | `string` | |
| `TsgcHTTPOAuth_LocalServerOptions LocalServerOptions { get; set; }` | [TsgcHTTPOAuth_LocalServerOptions](../types/TsgcHTTPOAuth_LocalServerOptions.md) | |
| `string Nonce { get; }` | `string` | Nonce sent in the authorization request of the current sign in. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `TsgcHTTPOAuth2_Options OAuth2Options { get; set; }` | [TsgcHTTPOAuth2_Options](../types/TsgcHTTPOAuth2_Options.md) | |
| `TsgcOIDC_Options OIDCOptions { get; set; }` | [TsgcOIDC_Options](../types/TsgcOIDC_Options.md) | OpenID Connect settings: issuer, PKCE, ID token validation, clock skew and allowed tenants. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `string TokenType { get; }` | `string` | |
| `string UserInfoEndpoint { get; }` | `string` | URL of the userinfo endpoint, from the discovery document. |
| `string Version { get; }` | `string` | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAfterAccessToken` | [TsgcOnAuth2AfterAccessToken](../types/TsgcOnAuth2AfterAccessToken.md) | |
| `OnAfterAuthorizeCode` | [TsgcOnAuth2AfterAuthorizeCode](../types/TsgcOnAuth2AfterAuthorizeCode.md) | |
| `OnAfterIntrospectToken` | [TsgcOnAuth2AfterIntrospectToken](../types/TsgcOnAuth2AfterIntrospectToken.md) | |
| `OnAfterRefreshToken` | [TsgcOnAuth2AfterRefreshToken](../types/TsgcOnAuth2AfterRefreshToken.md) | |
| `OnAfterRevokeToken` | [TsgcOnAuth2AfterRevokeToken](../types/TsgcOnAuth2AfterRevokeToken.md) | |
| `OnAfterTokenExchange` | [TsgcOnAuth2AfterTokenExchange](../types/TsgcOnAuth2AfterTokenExchange.md) | |
| `OnAuthToken` | [TsgcOnAuthToken](../types/TsgcOnAuthToken.md) | |
| `OnAuthTokenError` | [TsgcOnAuthTokenError](../types/TsgcOnAuthTokenError.md) | |
| `OnBeforeAccessToken` | [TsgcOnAuth2BeforeAccessToken](../types/TsgcOnAuth2BeforeAccessToken.md) | |
| `OnBeforeAuthorizeCode` | [TsgcOnAuth2BeforeAuthorizeCode](../types/TsgcOnAuth2BeforeAuthorizeCode.md) | |
| `OnBeforeIntrospectToken` | [TsgcOnAuth2BeforeIntrospectToken](../types/TsgcOnAuth2BeforeIntrospectToken.md) | |
| `OnBeforeRefreshToken` | [TsgcOnAuth2BeforeRefreshToken](../types/TsgcOnAuth2BeforeRefreshToken.md) | |
| `OnBeforeRevokeToken` | [TsgcOnAuth2BeforeRevokeToken](../types/TsgcOnAuth2BeforeRevokeToken.md) | |
| `OnBeforeTokenExchange` | [TsgcOnAuth2BeforeTokenExchange](../types/TsgcOnAuth2BeforeTokenExchange.md) | |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDPoPSign` | [TsgcOnDPoPSignEvent](../types/TsgcOnDPoPSignEvent.md) | |
| `OnDeviceCode` | [TsgcOnAuth2DeviceCode](../types/TsgcOnAuth2DeviceCode.md) | |
| `OnDeviceCodeExpired` | [TsgcOnAuth2DeviceCodeExpired](../types/TsgcOnAuth2DeviceCodeExpired.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnErrorAccessToken` | [TsgcOnAuth2ErrorAccessToken](../types/TsgcOnAuth2ErrorAccessToken.md) | |
| `OnErrorAuthorizeCode` | [TsgcOnAuth2ErrorAuthorizeCode](../types/TsgcOnAuth2ErrorAuthorizeCode.md) | |
| `OnErrorIntrospectToken` | [TsgcOnAuth2ErrorIntrospectToken](../types/TsgcOnAuth2ErrorIntrospectToken.md) | |
| `OnErrorRefreshToken` | [TsgcOnAuth2ErrorRefreshToken](../types/TsgcOnAuth2ErrorRefreshToken.md) | |
| `OnErrorRevokeToken` | [TsgcOnAuth2ErrorRevokeToken](../types/TsgcOnAuth2ErrorRevokeToken.md) | |
| `OnErrorTokenExchange` | [TsgcOnAuth2ErrorTokenExchange](../types/TsgcOnAuth2ErrorTokenExchange.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnHTTPResponse` | [TsgcOnAuth2HTTPResponse](../types/TsgcOnAuth2HTTPResponse.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnOIDCIDToken` | [TsgcOIDCIDTokenEvent](../types/TsgcOIDCIDTokenEvent.md) | Fires after the ID token of a token response has been validated. |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Discover()` | `void` | Reads the OpenID Connect discovery document of the issuer and configures the endpoints. |
| `void Dispose()` | `void` | |
| `void ExchangeAuthorizationCode(string aCode)` | `void` | |
| `void GenerateDPoPKeyPair()` | `void` | |
| `string GetAuthorizationURL()` | `string` | |
| `string GetDPoPJWKThumbprint()` | `string` | |
| `string GetDPoPProof(string aMethod, string aURL, string aAccessToken)` | `string` | |
| `string GetUserInfo(string aAccessToken)` | `string` | Calls the userinfo endpoint with an access token and returns the JSON response. |
| `void Introspect(string aToken, string aTokenTypeHint)` | `void` | |
| `string PublicKeyToJWK(string aPEM)` | `string` | |
| `void QueueClear()` | `void` | |
| `void Refresh(string aRefreshToken)` | `void` | |
| `void Revoke(string aToken, string aTokenTypeHint)` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Start()` | `void` | |
| `void Stop()` | `void` | |
| `bool ValidateIDToken(string aIDToken, out string aClaims, out string aError, string aNonce)` | `bool` | Validates an ID token with the configuration of the component. |

## Method details

### Discover

Reads the OpenID Connect discovery document of the issuer and configures the endpoints.

```csharp
void Discover();
```

**Remarks**

Sends a GET to `<OIDCOptions.Issuer>/.well-known/openid-configuration`. The document must use https (or a loopback address), its `issuer` must be the configured issuer (or the Entra ID `{tenantid}` template of the `common`, `organizations` and `consumers` issuers), and it must contain `authorization_endpoint`, `token_endpoint` and an https `jwks_uri`. Otherwise an exception is raised.

The request verifies the server certificate by default, see TLS and certificate verification. When the document has no `issuer` field the exception message is `OIDC discovery document has no "issuer".`

On success it sets **AuthorizationServerOptions.AuthURL** and **TokenURL**, **JWKSURI**, **UserInfoEndpoint**, **EndSessionEndpoint** and **DiscoveryDocument**, and resets **JWKS**. **Start** calls it automatically when the issuer has not been discovered yet.

### GetUserInfo

Calls the userinfo endpoint with an access token and returns the JSON response.

```csharp
string GetUserInfo(string aAccessToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aAccessToken` | `string` | Access token sent as bearer. When empty, the access token of the last sign in is used. |

**Returns:** The JSON returned by the userinfo endpoint (`string`). (`string`)

**Remarks**

Raises an exception when **UserInfoEndpoint** is unknown (call **Discover** first) or when there is no access token. The response is not signed: use the claims of the validated ID token to identify the user and the userinfo response for profile data.

### ValidateIDToken

Validates an ID token with the configuration of the component.

```csharp
bool ValidateIDToken(string aIDToken, out string aClaims, out string aError, string aNonce);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIDToken` | `string` | Token to validate. |
| `aClaims` | `out string` | JSON payload when the token is valid. |
| `aError` | `out string` | Reason of the failure. |
| `aNonce` | `string` | Expected nonce. Optional. |

**Returns:** True when the token is valid (`Boolean`). (`bool`)

**Remarks**

Calls sgcOIDC_ValidateIDToken with **JWKS**, the discovered issuer, **OAuth2Options.ClientId** as audience, **OIDCOptions.ClockSkew** and **OIDCOptions.AllowedTenants**. The component calls it for every token response; call it yourself to check a token you stored earlier.

