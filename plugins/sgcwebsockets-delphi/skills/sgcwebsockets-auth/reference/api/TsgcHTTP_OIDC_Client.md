# TsgcHTTP_OIDC_Client

unit: sgcAuth_OIDC_Client
Edition: Enterprise

Add `sgcAuth_OIDC_Client` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

```pascal
oOIDC := TsgcHTTP_OIDC_Client.Create(nil);
oOIDC.OIDCOptions.Issuer := 'https://accounts.google.com';
oOIDC.OAuth2Options.ClientId := 'your-client-id';
oOIDC.OAuth2Options.ClientSecret := 'your-client-secret';
oOIDC.AuthorizationServerOptions.Scope.Add('email');
oOIDC.AuthorizationServerOptions.Scope.Add('profile');
// ... loopback server that receives the authorization code
oOIDC.LocalServerOptions.IP := '127.0.0.1';
oOIDC.LocalServerOptions.Port := 8080;
oOIDC.LocalServerOptions.RedirectURL := 'http://127.0.0.1:8080';
// ... OpenSSL 3 for the discovery, token, JWKS and userinfo requests
oOIDC.HTTPClientOptions.TLSOptions.OpenSSL_Options.APIVersion := oslAPI_3_0;
// ... trusted root CA certificates, verification is on by default
oOIDC.HTTPClientOptions.TLSOptions.RootCertFile := 'cacert.pem';
oOIDC.OnOIDCIDToken := OnOIDCIDTokenEvent;
// ... discovers the endpoints, opens the browser and waits for the code
oOIDC.Start;
```

1. **Start** discovers the provider and adds the `openid` scope when it is missing.
2. With **OIDCOptions.UsePKCE** (the default) the authorization code grant becomes authorization code with PKCE (`auth2CodePKCE`).
3. A random `nonce` is created for every sign in and added to the authorization URL, then the browser opens the sign in page of the provider.
4. The provider redirects to the loopback server with the code and the component exchanges it for the access token and the ID token.
5. With **OIDCOptions.ValidateIDToken** (the default) the ID token is validated, including the nonce, and **OnOIDCIDToken** fires. **IDToken**, **IDTokenClaims** and **IDTokenValid** keep the result.

### OnOIDCIDToken

The event receives the claims of the ID token as a JSON string, whether the token is valid and the reason when it is not. Sign the user in only when `aValid` is True, and identify the user by the `sub` claim (together with the issuer), not by the email address.

```pascal
procedure TForm1.OnOIDCIDTokenEvent(Sender: TObject; const aClaims: string;
  aValid: Boolean; const aError: string);
var
  oJSON: TsgcJSON;
begin
  if not aValid then
  begin
    WriteToLog('ID token rejected: ' + aError);
    Exit;
  end;
  // ... signature, iss, aud, azp, exp, iat and nonce already checked
  oJSON := TsgcJSON.Create(nil);
  try
    oJSON.Read(aClaims);
    SignInUser(oJSON.Node['sub'].Value, oJSON.Node['email'].Value);
  finally
    oJSON.Free;
  end;
end;
```

The event runs in the thread of the loopback server, synchronize with the main thread before you update the user interface.

### UserInfo

After the sign in, **GetUserInfo** calls the userinfo endpoint of the provider with the access token and returns its JSON response, for example the name, the picture and the email of the user. Pass an access token to use a different one.

```pascal
Memo1.Lines.Text := oOIDC.GetUserInfo;
```

### Microsoft Entra ID multi-tenant applications

The issuers `https://login.microsoftonline.com/common/v2.0`, `.../organizations/v2.0` and `.../consumers/v2.0` do not identify one organization: their discovery document publishes the issuer as the template `https://login.microsoftonline.com/{tenantid}/v2.0`. The component accepts that template, and when it validates an ID token it requires a `tid` claim with a GUID value and an `iss` claim equal to the template filled with that `tid`.

Such a configuration accepts users of **any** Entra ID organization. Add the tenant ids of the organizations you accept to **OIDCOptions.AllowedTenants**: when the list is not empty, a token whose `tid` is not in the list is rejected with "Tenant ... is not an allowed tenant.". Personal Microsoft accounts use the tenant `9188040d-6c67-4c5b-b112-36a304b66dad`.

```pascal
// ... any Entra ID organization: the issuer is a {tenantid} template
oOIDC.OIDCOptions.Issuer := 'https://login.microsoftonline.com/organizations/v2.0';
oOIDC.OAuth2Options.ClientId := '11111111-2222-3333-4444-555555555555';
// ... accept only the tenants of your customers
oOIDC.OIDCOptions.AllowedTenants.Add('aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee');
oOIDC.OIDCOptions.AllowedTenants.Add('ffffffff-0000-1111-2222-333333333333');
oOIDC.Start;
```

### Server-side validation: sgcOIDC_ValidateIDToken

A REST API or a WebSocket server that receives a token in the `Authorization: Bearer` header must check its signature and claims before it trusts it. The function **sgcOIDC_ValidateIDToken** does it with the keys of a TsgcOIDCJWKS cache. It is declared in the unit `sgcAuth_OIDC_Client`, and it is the same validation used by the component for the ID tokens.

```pascal
function sgcOIDC_ValidateIDToken(const aToken: string;
  const aJWKS: TsgcOIDCJWKS; const aIssuer, aClientId, aNonce: string;
  out aClaims: string; out aError: string; aClockSkew: Integer = 120;
  const aAllowedTenants: TStrings = nil): Boolean;
```

```cpp
bool __fastcall sgcOIDC_ValidateIDToken(const UnicodeString aToken,
  TsgcOIDCJWKS* const aJWKS, const UnicodeString aIssuer,
  const UnicodeString aClientId, const UnicodeString aNonce,
  UnicodeString &aClaims, UnicodeString &aError, int aClockSkew = 120,
  System::Classes::TStrings* const aAllowedTenants = NULL);
```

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

```pascal
// ... once, at startup: discovery gives the JWKS URL of the issuer
FOIDC := TsgcHTTP_OIDC_Client.Create(nil);
FOIDC.OIDCOptions.Issuer := 'https://accounts.google.com';
FOIDC.HTTPClientOptions.TLSOptions.OpenSSL_Options.APIVersion := oslAPI_3_0;
FOIDC.HTTPClientOptions.TLSOptions.RootCertFile := 'cacert.pem';
FOIDC.Discover;
FOIDC.JWKS.TLSOptions := FOIDC.HTTPClientOptions.TLSOptions;

// ... in the request handler of your API (any thread)
procedure TMyAPI.OnCommandGet(AContext: TIdContext;
  ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo);
var
  vToken, vClaims, vError: string;
begin
  vToken := ARequestInfo.RawHeaders.Values['Authorization'];
  if not SameText(Copy(vToken, 1, 7), 'Bearer ') then
  begin
    AResponseInfo.ResponseNo := 401;
    Exit;
  end;
  vToken := Trim(Copy(vToken, 8, Length(vToken)));
  // ... signature (JWKS), iss, aud, exp, nbf and iat
  if sgcOIDC_ValidateIDToken(vToken, FOIDC.JWKS, 'https://accounts.google.com',
    'your-client-id', '', vClaims, vError) then
  begin
    AResponseInfo.ContentType := 'application/json';
    AResponseInfo.ContentText := ProcessRequest(ARequestInfo, vClaims);
  end
  else
  begin
    AResponseInfo.ResponseNo := 401;
    WriteToLog('token rejected: ' + vError);
  end;
end;
```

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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `LocalServerOptions: TsgcHTTPOAuth_LocalServerOptions` | [TsgcHTTPOAuth_LocalServerOptions](../types/TsgcHTTPOAuth_LocalServerOptions.md) | `__property TsgcHTTPOAuth_LocalServerOptions * LocalServerOptions;` |  |
| `AuthorizationServerOptions: TsgcHTTPOAuth_AuthorizationServer` | [TsgcHTTPOAuth_AuthorizationServer](../types/TsgcHTTPOAuth_AuthorizationServer.md) | `__property TsgcHTTPOAuth_AuthorizationServer * AuthorizationServerOptions;` |  |
| `OAuth2Options: TsgcHTTPOAuth2_Options` | [TsgcHTTPOAuth2_Options](../types/TsgcHTTPOAuth2_Options.md) | `__property TsgcHTTPOAuth2_Options * OAuth2Options;` |  |
| `HTTPClientOptions: TsgcHTTPClient_Options` | [TsgcHTTPClient_Options](../types/TsgcHTTPClient_Options.md) | `__property TsgcHTTPClient_Options * HTTPClientOptions;` |  |
| `DPoPOptions: TsgcHTTPOAuth2_DPoP_Options` | [TsgcHTTPOAuth2_DPoP_Options](../types/TsgcHTTPOAuth2_DPoP_Options.md) | `__property TsgcHTTPOAuth2_DPoP_Options * DPoPOptions;` |  |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |
| `DiscoveryDocument: string (read-only)` | `string` | `__property UnicodeString DiscoveryDocument /* read-only */;` | JSON of the last discovery document read by Discover. |
| `EndSessionEndpoint: string (read-only)` | `string` | `__property UnicodeString EndSessionEndpoint /* read-only */;` | URL of the end session (logout) endpoint, from the discovery document. |
| `JWKSURI: string (read-only)` | `string` | `__property UnicodeString JWKSURI /* read-only */;` | URL of the JSON Web Key Set of the provider, from the discovery document. |
| `UserInfoEndpoint: string (read-only)` | `string` | `__property UnicodeString UserInfoEndpoint /* read-only */;` | URL of the userinfo endpoint, from the discovery document. |
| `IDToken: string (read-only)` | `string` | `__property UnicodeString IDToken /* read-only */;` | The raw ID token of the last token response. |
| `IDTokenClaims: string (read-only)` | `string` | `__property UnicodeString IDTokenClaims /* read-only */;` | JSON claims of the last validated ID token. |
| `IDTokenValid: Boolean (read-only)` | `Boolean` | `__property bool IDTokenValid /* read-only */;` | True when the last ID token passed the validation. |
| `JWKS: TsgcOIDCJWKS (read-only)` | [TsgcOIDCJWKS](../types/TsgcOIDCJWKS.md) | `__property TsgcOIDCJWKS * JWKS /* read-only */;` | Cache of the signing keys of the provider used to validate the ID tokens. |
| `Nonce: string (read-only)` | `string` | `__property UnicodeString Nonce /* read-only */;` | Nonce sent in the authorization request of the current sign in. |
| `OIDCOptions: TsgcOIDC_Options` | [TsgcOIDC_Options](../types/TsgcOIDC_Options.md) | `__property TsgcOIDC_Options * OIDCOptions;` | OpenID Connect settings: issuer, PKCE, ID token validation, clock skew and allowed tenants. |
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
| `OnBeforeAuthorizeCode: TsgcOnAuth2BeforeAuthorizeCode` | [TsgcOnAuth2BeforeAuthorizeCode](../types/TsgcOnAuth2BeforeAuthorizeCode.md) | `__property TsgcOnAuth2BeforeAuthorizeCode OnBeforeAuthorizeCode;` |  |
| `OnAfterAuthorizeCode: TsgcOnAuth2AfterAuthorizeCode` | [TsgcOnAuth2AfterAuthorizeCode](../types/TsgcOnAuth2AfterAuthorizeCode.md) | `__property TsgcOnAuth2AfterAuthorizeCode OnAfterAuthorizeCode;` |  |
| `OnErrorAuthorizeCode: TsgcOnAuth2ErrorAuthorizeCode` | [TsgcOnAuth2ErrorAuthorizeCode](../types/TsgcOnAuth2ErrorAuthorizeCode.md) | `__property TsgcOnAuth2ErrorAuthorizeCode OnErrorAuthorizeCode;` |  |
| `OnBeforeAccessToken: TsgcOnAuth2BeforeAccessToken` | [TsgcOnAuth2BeforeAccessToken](../types/TsgcOnAuth2BeforeAccessToken.md) | `__property TsgcOnAuth2BeforeAccessToken OnBeforeAccessToken;` |  |
| `OnAfterAccessToken: TsgcOnAuth2AfterAccessToken` | [TsgcOnAuth2AfterAccessToken](../types/TsgcOnAuth2AfterAccessToken.md) | `__property TsgcOnAuth2AfterAccessToken OnAfterAccessToken;` |  |
| `OnErrorAccessToken: TsgcOnAuth2ErrorAccessToken` | [TsgcOnAuth2ErrorAccessToken](../types/TsgcOnAuth2ErrorAccessToken.md) | `__property TsgcOnAuth2ErrorAccessToken OnErrorAccessToken;` |  |
| `OnBeforeRefreshToken: TsgcOnAuth2BeforeRefreshToken` | [TsgcOnAuth2BeforeRefreshToken](../types/TsgcOnAuth2BeforeRefreshToken.md) | `__property TsgcOnAuth2BeforeRefreshToken OnBeforeRefreshToken;` |  |
| `OnAfterRefreshToken: TsgcOnAuth2AfterRefreshToken` | [TsgcOnAuth2AfterRefreshToken](../types/TsgcOnAuth2AfterRefreshToken.md) | `__property TsgcOnAuth2AfterRefreshToken OnAfterRefreshToken;` |  |
| `OnErrorRefreshToken: TsgcOnAuth2ErrorRefreshToken` | [TsgcOnAuth2ErrorRefreshToken](../types/TsgcOnAuth2ErrorRefreshToken.md) | `__property TsgcOnAuth2ErrorRefreshToken OnErrorRefreshToken;` |  |
| `OnHTTPResponse: TsgcOnAuth2HTTPResponse` | [TsgcOnAuth2HTTPResponse](../types/TsgcOnAuth2HTTPResponse.md) | `__property TsgcOnAuth2HTTPResponse OnHTTPResponse;` |  |
| `OnBeforeRevokeToken: TsgcOnAuth2BeforeRevokeToken` | [TsgcOnAuth2BeforeRevokeToken](../types/TsgcOnAuth2BeforeRevokeToken.md) | `__property TsgcOnAuth2BeforeRevokeToken OnBeforeRevokeToken;` |  |
| `OnAfterRevokeToken: TsgcOnAuth2AfterRevokeToken` | [TsgcOnAuth2AfterRevokeToken](../types/TsgcOnAuth2AfterRevokeToken.md) | `__property TsgcOnAuth2AfterRevokeToken OnAfterRevokeToken;` |  |
| `OnErrorRevokeToken: TsgcOnAuth2ErrorRevokeToken` | [TsgcOnAuth2ErrorRevokeToken](../types/TsgcOnAuth2ErrorRevokeToken.md) | `__property TsgcOnAuth2ErrorRevokeToken OnErrorRevokeToken;` |  |
| `OnBeforeIntrospectToken: TsgcOnAuth2BeforeIntrospectToken` | [TsgcOnAuth2BeforeIntrospectToken](../types/TsgcOnAuth2BeforeIntrospectToken.md) | `__property TsgcOnAuth2BeforeIntrospectToken OnBeforeIntrospectToken;` |  |
| `OnAfterIntrospectToken: TsgcOnAuth2AfterIntrospectToken` | [TsgcOnAuth2AfterIntrospectToken](../types/TsgcOnAuth2AfterIntrospectToken.md) | `__property TsgcOnAuth2AfterIntrospectToken OnAfterIntrospectToken;` |  |
| `OnErrorIntrospectToken: TsgcOnAuth2ErrorIntrospectToken` | [TsgcOnAuth2ErrorIntrospectToken](../types/TsgcOnAuth2ErrorIntrospectToken.md) | `__property TsgcOnAuth2ErrorIntrospectToken OnErrorIntrospectToken;` |  |
| `OnDeviceCode: TsgcOnAuth2DeviceCode` | [TsgcOnAuth2DeviceCode](../types/TsgcOnAuth2DeviceCode.md) | `__property TsgcOnAuth2DeviceCode OnDeviceCode;` |  |
| `OnDeviceCodeExpired: TsgcOnAuth2DeviceCodeExpired` | [TsgcOnAuth2DeviceCodeExpired](../types/TsgcOnAuth2DeviceCodeExpired.md) | `__property TsgcOnAuth2DeviceCodeExpired OnDeviceCodeExpired;` |  |
| `OnDPoPSign: TsgcOnDPoPSignEvent` | [TsgcOnDPoPSignEvent](../types/TsgcOnDPoPSignEvent.md) | `__property TsgcOnDPoPSignEvent OnDPoPSign;` |  |
| `OnOIDCIDToken: TsgcOIDCIDTokenEvent` | [TsgcOIDCIDTokenEvent](../types/TsgcOIDCIDTokenEvent.md) | `__property TsgcOIDCIDTokenEvent OnOIDCIDToken;` | Fires after the ID token of a token response has been validated. |
| `OnBeforeTokenExchange: TsgcOnAuth2BeforeTokenExchange` | [TsgcOnAuth2BeforeTokenExchange](../types/TsgcOnAuth2BeforeTokenExchange.md) | `__property TsgcOnAuth2BeforeTokenExchange OnBeforeTokenExchange;` |  |
| `OnAfterTokenExchange: TsgcOnAuth2AfterTokenExchange` | [TsgcOnAuth2AfterTokenExchange](../types/TsgcOnAuth2AfterTokenExchange.md) | `__property TsgcOnAuth2AfterTokenExchange OnAfterTokenExchange;` |  |
| `OnErrorTokenExchange: TsgcOnAuth2ErrorTokenExchange` | [TsgcOnAuth2ErrorTokenExchange](../types/TsgcOnAuth2ErrorTokenExchange.md) | `__property TsgcOnAuth2ErrorTokenExchange OnErrorTokenExchange;` |  |
| `OnAuthToken: TsgcOnAuthToken` | [TsgcOnAuthToken](../types/TsgcOnAuthToken.md) | `__property TsgcOnAuthToken OnAuthToken;` |  |
| `OnAuthTokenError: TsgcOnAuthTokenError` | [TsgcOnAuthTokenError](../types/TsgcOnAuthTokenError.md) | `__property TsgcOnAuthTokenError OnAuthTokenError;` |  |

## Methods

Delphi

```pascal
procedure Discover;
function ValidateIDToken(const aIDToken: string; out aClaims: string; out aError: string; const aNonce: string = ''): Boolean;
function GetUserInfo(const aAccessToken: string = ''): string;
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
void __fastcall Discover();
bool __fastcall ValidateIDToken(const UnicodeString aIDToken, UnicodeString &aClaims, UnicodeString &aError, const UnicodeString aNonce = '');
UnicodeString __fastcall GetUserInfo(const UnicodeString aAccessToken = '');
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
| `Discover` | Reads the OpenID Connect discovery document of the issuer and configures the endpoints. |
| `ValidateIDToken` | Validates an ID token with the configuration of the component. |
| `GetUserInfo` | Calls the userinfo endpoint with an access token and returns the JSON response. |

## Method details

### Discover

Reads the OpenID Connect discovery document of the issuer and configures the endpoints.

```pascal
procedure Discover;
```

```cpp
void __fastcall Discover();
```

**Remarks**

Sends a GET to `<OIDCOptions.Issuer>/.well-known/openid-configuration`. The document must use https (or a loopback address), its `issuer` must be the configured issuer (or the Entra ID `{tenantid}` template of the `common`, `organizations` and `consumers` issuers), and it must contain `authorization_endpoint`, `token_endpoint` and an https `jwks_uri`. Otherwise an exception is raised.

The request verifies the server certificate by default, see TLS and certificate verification. When the document has no `issuer` field the exception message is `OIDC discovery document has no "issuer".`

On success it sets **AuthorizationServerOptions.AuthURL** and **TokenURL**, **JWKSURI**, **UserInfoEndpoint**, **EndSessionEndpoint** and **DiscoveryDocument**, and resets **JWKS**. **Start** calls it automatically when the issuer has not been discovered yet.

**Example**

```pascal
oOIDC.OIDCOptions.Issuer := 'https://accounts.google.com';
oOIDC.Discover;
WriteToLog('Token endpoint: ' + oOIDC.AuthorizationServerOptions.TokenURL);
```

### ValidateIDToken

Validates an ID token with the configuration of the component.

```pascal
function ValidateIDToken(const aIDToken: string; out aClaims: string; out aError: string; const aNonce: string = ''): Boolean;
```

```cpp
bool __fastcall ValidateIDToken(const UnicodeString aIDToken, UnicodeString &aClaims, UnicodeString &aError, const UnicodeString aNonce = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIDToken` | `const string` | Token to validate. |
| `aClaims` | `out string` | JSON payload when the token is valid. |
| `aError` | `out string` | Reason of the failure. |
| `aNonce` | `const string` | Expected nonce. Optional. |

**Returns:** True when the token is valid (`Boolean`).

**Remarks**

Calls sgcOIDC_ValidateIDToken with **JWKS**, the discovered issuer, **OAuth2Options.ClientId** as audience, **OIDCOptions.ClockSkew** and **OIDCOptions.AllowedTenants**. The component calls it for every token response; call it yourself to check a token you stored earlier.

**Example**

```pascal
if oOIDC.ValidateIDToken(vStoredToken, vClaims, vError) then
  WriteToLog(vClaims)
else
  WriteToLog(vError);
```

### GetUserInfo

Calls the userinfo endpoint with an access token and returns the JSON response.

```pascal
function GetUserInfo(const aAccessToken: string = ''): string;
```

```cpp
UnicodeString __fastcall GetUserInfo(const UnicodeString aAccessToken = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aAccessToken` | `const string` | Access token sent as bearer. When empty, the access token of the last sign in is used. |

**Returns:** The JSON returned by the userinfo endpoint (`string`).

**Remarks**

Raises an exception when **UserInfoEndpoint** is unknown (call **Discover** first) or when there is no access token. The response is not signed: use the claims of the validated ID token to identify the user and the userinfo response for profile data.

**Example**

```pascal
Memo1.Lines.Text := oOIDC.GetUserInfo;
```

