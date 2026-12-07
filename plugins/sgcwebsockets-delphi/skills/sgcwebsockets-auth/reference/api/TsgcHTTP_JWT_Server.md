# TsgcHTTP_JWT_Server

unit: sgcHTTP
Edition: Enterprise

Add `sgcHTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcHTTP_JWT_Server component.

The TsgcHTTP_JWT_Server component allows you to **decode** and **validate** JWT tokens received in **WebSocket Handshake** when using WebSocket protocol or as **HTTP Header** when using HTTP protocol.

### Configuration

You can configure the following properties in the **JWTOptions** property of the component:

If the Signature is validated using a Public Key (RS and ES algorithms), set the value in the **PublicKey** property of the Algorithm.

If the Signature is validated using a Secret (HS algorithms), set the value in the **Secret** property of the Algorithm.

To validate JWT tokens, just **attach a TsgcHTTP_JWT_Server** instance to **Authentication.JWT.JWT** property of the WebSocket/HTTP Server.

```pascal
    oServer := TsgcWebSocketHTTPServer.Create(nil);
    oServer.Port := 80;
    oJWT := TsgcHTTP_JWT_Server.Create(nil);
    oJWT.JWTOptions.Algorithms.RS.PublicKey.Text := 'public key here';
    oServer.Authorization.Enabled := True;
    oServer.Authorization.JWT.JWT := oJWT;
    oServer.Active := True;
```

```cpp
    TsgcWebSocketHTTPServer oServer = new TsgcWebSocketHTTPServer();
    oServer->Port = 80;
    TsgcHTTP_JWT_Server oJWT = new TsgcHTTP_JWT_Server();
    oJWT->JWTOptions->Algorithms->RS->PublicKey->Text = "public key here";
    oServer->Authorization->Enabled = true;
    oServer->Authorization->JWT->JWT = oJWT;
    oServer->Active = true;
```

### Claim Validations

Once the signature has been verified, the server validates the registered claims of the Payload. The **exp**, **nbf** and **iat** claims are checked, earlier versions only verified the signature, so an expired token was accepted. A claim which is not present in the Payload is not asserted by the issuer and is not validated.

The checks are configured in the **JWTOptions.Validations** property:

**Expiration:** rejects the token when the **exp** claim is in the past. Enabled by default, set **Validations.Expiration := False** to disable the expiry check.

**NotBefore:** rejects the token when the **nbf** claim is in the future. Enabled by default.

**Issued:** rejects the token when the **iat** claim is in the future. Enabled by default.

**Leeway:** seconds of clock skew allowed when the exp, nbf and iat claims are compared with the current time. The default is 60 seconds, set it to zero to compare the claims with no allowance.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `JWTOptions: TsgcHTTP_JWT_Server_Options` | [TsgcHTTP_JWT_Server_Options](../types/TsgcHTTP_JWT_Server_Options.md) | `__property TsgcHTTP_JWT_Server_Options * JWTOptions;` | Server-side validator configuration: enabled signing algorithms (HS/RS/ES/ML-DSA) with their Secret or PublicKey, plus registered-claim validations (iat, nbf, exp) and the clock skew allowed. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string exposing the sgcWebSockets library version. |
| `Users: TsgcHTTPServer_Users` | [TsgcHTTPServer_Users](../types/TsgcHTTPServer_Users.md) | `__property TsgcHTTPServer_Users * Users;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnJWTBeforeRequest: TsgcHTTPJWTBeforeRequestEvent` | [TsgcHTTPJWTBeforeRequestEvent](../types/TsgcHTTPJWTBeforeRequestEvent.md) | `__property TsgcHTTPJWTBeforeRequestEvent OnJWTBeforeRequest;` | Fired for every incoming HTTP/WebSocket request before any JWT processing; set Cancel=True to bypass JWT validation for this connection. |
| `OnJWTAfterValidateToken: TsgcHTTPJWTAfterValidateTokenEvent` | [TsgcHTTPJWTAfterValidateTokenEvent](../types/TsgcHTTPJWTAfterValidateTokenEvent.md) | `__property TsgcHTTPJWTAfterValidateTokenEvent OnJWTAfterValidateToken;` | Fired after the signature and claim validations run; inspect Header, Payload and Error, and flip the Valid flag to accept or reject the token. |
| `OnJWTBeforeValidateToken: TsgcHTTPJWTBeforeValidateTokenEvent` | [TsgcHTTPJWTBeforeValidateTokenEvent](../types/TsgcHTTPJWTBeforeValidateTokenEvent.md) | `__property TsgcHTTPJWTBeforeValidateTokenEvent OnJWTBeforeValidateToken;` | Fired after a Bearer token is extracted and before it is validated; set Cancel=True to skip validation (the request is then treated as authorized). |
| `OnJWTBeforeValidateSignature: TsgcHTTPJWTBeforeValidateSignatureEvent` | [TsgcHTTPJWTBeforeValidateSignatureEvent](../types/TsgcHTTPJWTBeforeValidateSignatureEvent.md) | `__property TsgcHTTPJWTBeforeValidateSignatureEvent OnJWTBeforeValidateSignature;` | Fired after the JWT is decoded and before its signature is verified, exposing the decoded Header and Payload and allowing the validation Secret / PublicKey to be overridden per token. |
| `OnJWTUnauthorized: TsgcHTTPJWTUnauthorizedEvent` | [TsgcHTTPJWTUnauthorizedEvent](../types/TsgcHTTPJWTUnauthorizedEvent.md) | `__property TsgcHTTPJWTUnauthorizedEvent OnJWTUnauthorized;` | Fired when the request has no valid JWT and is about to be rejected; set Disconnect=False to still accept it (for example, CORS pre-flight requests). |
| `OnJWTException: TsgcHTTPJWTExceptionEvent` | [TsgcHTTPJWTExceptionEvent](../types/TsgcHTTPJWTExceptionEvent.md) | `__property TsgcHTTPJWTExceptionEvent OnJWTException;` | Fired when an exception is raised while decoding or validating the token so the application can log the error. |
| `OnJWTResponseError: TsgcHTTPJWTResponseErrorEvent` | [TsgcHTTPJWTResponseErrorEvent](../types/TsgcHTTPJWTResponseErrorEvent.md) | `__property TsgcHTTPJWTResponseErrorEvent OnJWTResponseError;` | Fired just before the Unauthorized HTTP response is sent, allowing the code (default 401), text (default "Unauthorized") and headers to be customized. |

## Methods

Delphi

```pascal
function ResolveUser(const aPayload: string; var aUsername, aRoles: string): Boolean;
function Validate(const aJWT: string; var aHeader, aPayload, aError: string): Boolean;
function IsJWTTokenValid(aConnection: TsgcWSConnection; aHeaders: TStringList): Boolean;
function IsJWTTokenValid(aConnection: TsgcWSConnection; const aToken: String): Boolean;
function IsJWTUnauthorized(aConnection: TsgcWSConnection): Boolean;
procedure GetJWTResponseError(const aConnection: TsgcWSConnection; var aResponseCode: Integer; var aResponseText: string; var aHeaders: TStringList);
```

C++Builder

```cpp
bool __fastcall ResolveUser(const UnicodeString aPayload, UnicodeString &aUsername, UnicodeString &aRoles);
bool __fastcall Validate(const UnicodeString aJWT, UnicodeString &aHeader, UnicodeString &aPayload, UnicodeString &aError);
bool __fastcall IsJWTTokenValid(TsgcWSConnection * aConnection, TStringList * aHeaders);
bool __fastcall IsJWTTokenValid(TsgcWSConnection * aConnection, const UnicodeString aToken);
bool __fastcall IsJWTUnauthorized(TsgcWSConnection * aConnection);
void __fastcall GetJWTResponseError(TsgcWSConnection * const aConnection, int &aResponseCode, UnicodeString &aResponseText, TStringList * &aHeaders);
```

| Methods | Description |
| --- | --- |
| `Validate` | Decodes a JWT string and validates its signature against the configured algorithm, returning the decoded Header, Payload and any error text. |
| `IsJWTTokenValid` | Validates the Bearer token carried in the request: runs the full pipeline (OnJWTBeforeRequest, signature check, claim validations, OnJWTAfterValidateToken) and returns True when the token is accepted. |
| `IsJWTUnauthorized` | Final 401 gate: fires OnJWTUnauthorized so the application can accept the connection (CORS pre-flight, whitelisted endpoints) and returns True when the request must be rejected as Unauthorized. |

## Method details

### Validate

Decodes a JWT string and validates its signature against the configured algorithm, returning the decoded Header, Payload and any error text.

```pascal
function Validate(const aJWT: string; var aHeader, aPayload, aError: string): Boolean;
```

```cpp
bool __fastcall Validate(const UnicodeString aJWT, UnicodeString &aHeader, UnicodeString &aPayload, UnicodeString &aError);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aJWT` | `const string` | Encoded JWT in compact form (`header.payload.signature`, base64url, dot-separated). |
| `aHeader` | `var string` | Receives the decoded JOSE header JSON (for example `{"alg":"HS256","typ":"JWT"}`) when the token could be split. |
| `aPayload` | `var string` | Receives the decoded payload JSON with the registered and custom claims. |
| `aError` | `var string` | Cleared on entry; populated with a human-readable reason when the algorithm is disabled or the signature is invalid. |

**Returns:** True when the JWT is well-formed and its signature verifies against the configured key material for the algorithm declared in its header; False otherwise. (`Boolean`)

**Remarks**

Low-level helper that verifies only the signature — it does *not* fire the `OnJWT*` events and does *not* run the `Validations` claim checks (`iat`, `nbf`, `exp`); use `IsJWTTokenValid` for the full request pipeline. The algorithm is read from the token header and matched against `JWTOptions.Algorithms.HS/RS/ES`; if the corresponding `Enabled` flag is False the method returns False and writes "[family] Algorithm not supported" to `aError`. Raises an exception when the token cannot be split into three parts.

**Example**

```pascal
var
  vHeader, vPayload, vError: string;
begin
  if oJWT.Validate(vToken, vHeader, vPayload, vError) then
    ShowMessage('Payload: ' + vPayload)
  else
    ShowMessage('Invalid JWT: ' + vError);
end;
```

### IsJWTTokenValid

Validates the Bearer token carried in the request: runs the full pipeline (OnJWTBeforeRequest, signature check, claim validations, OnJWTAfterValidateToken) and returns True when the token is accepted.

```pascal
function IsJWTTokenValid(aConnection: TsgcWSConnection; aHeaders: TStringList): Boolean;
function IsJWTTokenValid(aConnection: TsgcWSConnection; const aToken: String): Boolean;
```

```cpp
bool __fastcall IsJWTTokenValid(TsgcWSConnection * aConnection, TStringList * aHeaders);
bool __fastcall IsJWTTokenValid(TsgcWSConnection * aConnection, const UnicodeString aToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | Connection the request belongs to; passed through to every `OnJWT*` event so handlers can inspect the peer or per-connection state. |
| `aHeaders` | `TStringList` | Request headers; the Bearer token is extracted from the `Authorization` header. |
| `aToken` | `const String` | Raw JWT already stripped of the `Bearer` prefix (three base64url sections separated by dots). |

**Returns:** True when `OnJWTBeforeRequest` sets Cancel=True (request bypasses JWT), or when the `Authorization: Bearer` token validates successfully; False when the header is missing, empty or the token fails validation. (`Boolean`)

**Remarks**

Entry point used by the HTTP/WebSocket server for each incoming request. Fires `OnJWTBeforeRequest` first (so the handler can short-circuit to True for routes that do not need JWT), then extracts the Bearer token from the `Authorization` header and delegates to the second overload.

Runs the full validation pipeline for a single token:

1. Fires `OnJWTBeforeValidateToken`; if the handler sets Cancel=True the method returns False without validating.
2. Calls `DoValidateSignature` — splits the token, reads `alg` from the header, verifies the signature with `JWTOptions.Algorithms.HS/RS/ES`. `OnJWTBeforeValidateSignature` fires just before the cryptographic check so the validation secret can be overridden per token.
3. Runs `JWTOptions.Validations` claim checks (`iat`, `nbf`, `exp`).
4. Fires `OnJWTAfterValidateToken` with the decoded Header, Payload and Error; the handler can flip the Valid flag.
5. On any exception, fires `OnJWTException` and returns False.

**Example**

```pascal
if oJWT.IsJWTTokenValid(aConnection, aRequest.RawHeaders) then
  // token accepted, continue processing request
else
  aResponse.ResponseNo := 401;
```

```pascal
if oJWT.IsJWTTokenValid(aConnection, vBearerToken) then
  // token accepted
else
  // token rejected – send 401
```

### IsJWTUnauthorized

Final 401 gate: fires OnJWTUnauthorized so the application can accept the connection (CORS pre-flight, whitelisted endpoints) and returns True when the request must be rejected as Unauthorized.

```pascal
function IsJWTUnauthorized(aConnection: TsgcWSConnection): Boolean;
```

```cpp
bool __fastcall IsJWTUnauthorized(TsgcWSConnection * aConnection);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | Connection about to be rejected; forwarded to `OnJWTUnauthorized` so the handler can inspect headers, origin, endpoint, etc. |

**Returns:** True when the connection must be closed with a 401 response (the default when no handler is assigned); False when `OnJWTUnauthorized` cleared the Disconnect flag to let the request continue. (`Boolean`)

**Remarks**

Called by the server when `IsJWTTokenValid` returned False — the request has no token or the token did not validate. The method seeds the result to True (reject) and fires `OnJWTUnauthorized` so the application can override the decision. Typical uses are accepting CORS pre-flight (OPTIONS) requests or routes that should stay public.

**Example**

```pascal
procedure TMyForm.sgcJWTUnauthorized(Sender: TObject;
  aConnection: TsgcWSConnection; var Disconnect: Boolean);
begin
  // let CORS pre-flight pass without a token
  if IsCorsHeader(TsgcWSConnectionServer(aConnection).HeadersRequest) then
    Disconnect := False;
end;

if oJWT.IsJWTUnauthorized(aConnection) then
  // send 401
  ;
```

