# TsgcHTTP_JWT_Server

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcHTTP_JWT_Server component.

The TsgcHTTP_JWT_Server component allows you to **decode** and **validate** JWT tokens received in **WebSocket Handshake** when using WebSocket protocol or as **HTTP Header** when using HTTP protocol.

### Configuration

You can configure the following properties in the **JWTOptions** property of the component:

If the Signature is validated using a Public Key (RS and ES algorithms), set the value in the **PublicKey** property of the Algorithm.

If the Signature is validated using a Secret (HS algorithms), set the value in the **Secret** property of the Algorithm.

To validate JWT tokens, just **attach a TsgcHTTP_JWT_Server** instance to **Authentication.JWT.JWT** property of the WebSocket/HTTP Server.

```csharp
    TsgcWebSocketHTTPServer oServer = new TsgcWebSocketHTTPServer();
    oServer.Port = 80;
    TsgcHTTP_JWT_Server oJWT = new TsgcHTTP_JWT_Server();
    oJWT.JWTOptions.Algorithms.RS.PublicKey = "public key here";
    oServer.Authorization.Enabled = true;
    oServer.Authorization.JWT.JWT = oJWT;
    oServer.Active = true;
```

### Claim Validations

Once the signature has been verified, the server validates the registered claims of the Payload. The **exp**, **nbf** and **iat** claims are checked, earlier versions only verified the signature, so an expired token was accepted. A claim which is not present in the Payload is not asserted by the issuer and is not validated.

The checks are configured in the **JWTOptions.Validations** property:

**Expiration:** rejects the token when the **exp** claim is in the past. Enabled by default, set **Validations.Expiration := False** to disable the expiry check.

**NotBefore:** rejects the token when the **nbf** claim is in the future. Enabled by default.

**Issued:** rejects the token when the **iat** claim is in the future. Enabled by default.

**Leeway:** seconds of clock skew allowed when the exp, nbf and iat claims are compared with the current time. The default is 60 seconds, set it to zero to compare the claims with no allowance.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcHTTP_JWT_Server_Options JWTOptions { get; set; }` | [TsgcHTTP_JWT_Server_Options](../types/TsgcHTTP_JWT_Server_Options.md) | Server-side validator configuration: enabled signing algorithms (HS/RS/ES/ML-DSA) with their Secret or PublicKey, plus registered-claim validations (iat, nbf, exp) and the clock skew allowed. |
| `string LastError { get; }` | `string` | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcHTTPServer_Users Users { get; set; }` | [TsgcHTTPServer_Users](../types/TsgcHTTPServer_Users.md) | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnJWTAfterValidateToken` | [TsgcHTTPJWTAfterValidateTokenEvent](../types/TsgcHTTPJWTAfterValidateTokenEvent.md) | Fired after the signature and claim validations run; inspect Header, Payload and Error, and flip the Valid flag to accept or reject the token. |
| `OnJWTBeforeRequest` | [TsgcHTTPJWTBeforeRequestEvent](../types/TsgcHTTPJWTBeforeRequestEvent.md) | Fired for every incoming HTTP/WebSocket request before any JWT processing; set Cancel=True to bypass JWT validation for this connection. |
| `OnJWTBeforeValidateSignature` | [TsgcHTTPJWTBeforeValidateSignatureEvent](../types/TsgcHTTPJWTBeforeValidateSignatureEvent.md) | Fired after the JWT is decoded and before its signature is verified, exposing the decoded Header and Payload and allowing the validation Secret / PublicKey to be overridden per token. |
| `OnJWTBeforeValidateToken` | [TsgcHTTPJWTBeforeValidateTokenEvent](../types/TsgcHTTPJWTBeforeValidateTokenEvent.md) | Fired after a Bearer token is extracted and before it is validated; set Cancel=True to skip validation (the request is then treated as authorized). |
| `OnJWTException` | [TsgcHTTPJWTExceptionEvent](../types/TsgcHTTPJWTExceptionEvent.md) | Fired when an exception is raised while decoding or validating the token so the application can log the error. |
| `OnJWTResponseError` | [TsgcHTTPJWTResponseErrorEvent](../types/TsgcHTTPJWTResponseErrorEvent.md) | Fired just before the Unauthorized HTTP response is sent, allowing the code (default 401), text (default "Unauthorized") and headers to be customized. |
| `OnJWTUnauthorized` | [TsgcHTTPJWTUnauthorizedEvent](../types/TsgcHTTPJWTUnauthorizedEvent.md) | Fired when the request has no valid JWT and is about to be rejected; set Disconnect=False to still accept it (for example, CORS pre-flight requests). |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `void GetJWTResponseError(TsgcWSConnection aConnection, ref int aResponseCode, ref string aResponseText, ref List<string> aHeaders)` | `void` | |
| `bool IsJWTTokenValid(TsgcWSConnection aConnection, List<string> aHeaders)` | `bool` | Validates the Bearer token carried in the request: runs the full pipeline (OnJWTBeforeRequest, signature check, claim validations, OnJWTAfterValidateToken) and returns True when the token is accepted. |
| `bool IsJWTTokenValid(TsgcWSConnection aConnection, string aToken)` | `bool` | Validates the Bearer token carried in the request: runs the full pipeline (OnJWTBeforeRequest, signature check, claim validations, OnJWTAfterValidateToken) and returns True when the token is accepted. |
| `bool IsJWTUnauthorized(TsgcWSConnection aConnection)` | `bool` | Final 401 gate: fires OnJWTUnauthorized so the application can accept the connection (CORS pre-flight, whitelisted endpoints) and returns True when the request must be rejected as Unauthorized. |
| `void QueueClear()` | `void` | |
| `bool ResolveUser(string aPayload, out string aUsername, out string aRoles)` | `bool` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `bool Validate(string aJWT, out string aHeader, out string aPayload, out string aError)` | `bool` | Decodes a JWT string and validates its signature against the configured algorithm, returning the decoded Header, Payload and any error text. |

## Method details

### IsJWTTokenValid

Validates the Bearer token carried in the request: runs the full pipeline (OnJWTBeforeRequest, signature check, claim validations, OnJWTAfterValidateToken) and returns True when the token is accepted.

```csharp
bool IsJWTTokenValid(TsgcWSConnection aConnection, List<string> aHeaders);
bool IsJWTTokenValid(TsgcWSConnection aConnection, string aToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | Connection the request belongs to; passed through to every `OnJWT*` event so handlers can inspect the peer or per-connection state. |
| `aHeaders` | `List<string>` | Request headers; the Bearer token is extracted from the `Authorization` header. |
| `aToken` | `string` | Raw JWT already stripped of the `Bearer` prefix (three base64url sections separated by dots). |

**Returns:** True when `OnJWTBeforeRequest` sets Cancel=True (request bypasses JWT), or when the `Authorization: Bearer` token validates successfully; False when the header is missing, empty or the token fails validation. True when the token passes signature verification and all enabled claim validations (and `OnJWTAfterValidateToken` has not flipped Valid to False); False when `OnJWTBeforeValidateToken` sets Cancel=False and any step fails. (`bool`)

**Remarks**

Entry point used by the HTTP/WebSocket server for each incoming request. Fires `OnJWTBeforeRequest` first (so the handler can short-circuit to True for routes that do not need JWT), then extracts the Bearer token from the `Authorization` header and delegates to the second overload.

Runs the full validation pipeline for a single token:

1. Fires `OnJWTBeforeValidateToken`; if the handler sets Cancel=True the method returns False without validating.
2. Calls `DoValidateSignature` — splits the token, reads `alg` from the header, verifies the signature with `JWTOptions.Algorithms.HS/RS/ES`. `OnJWTBeforeValidateSignature` fires just before the cryptographic check so the validation secret can be overridden per token.
3. Runs `JWTOptions.Validations` claim checks (`iat`, `nbf`, `exp`).
4. Fires `OnJWTAfterValidateToken` with the decoded Header, Payload and Error; the handler can flip the Valid flag.
5. On any exception, fires `OnJWTException` and returns False.

### IsJWTUnauthorized

Final 401 gate: fires OnJWTUnauthorized so the application can accept the connection (CORS pre-flight, whitelisted endpoints) and returns True when the request must be rejected as Unauthorized.

```csharp
bool IsJWTUnauthorized(TsgcWSConnection aConnection);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | Connection about to be rejected; forwarded to `OnJWTUnauthorized` so the handler can inspect headers, origin, endpoint, etc. |

**Returns:** True when the connection must be closed with a 401 response (the default when no handler is assigned); False when `OnJWTUnauthorized` cleared the Disconnect flag to let the request continue. (`bool`)

**Remarks**

Called by the server when `IsJWTTokenValid` returned False — the request has no token or the token did not validate. The method seeds the result to True (reject) and fires `OnJWTUnauthorized` so the application can override the decision. Typical uses are accepting CORS pre-flight (OPTIONS) requests or routes that should stay public.

### Validate

Decodes a JWT string and validates its signature against the configured algorithm, returning the decoded Header, Payload and any error text.

```csharp
bool Validate(string aJWT, out string aHeader, out string aPayload, out string aError);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aJWT` | `string` | Encoded JWT in compact form (`header.payload.signature`, base64url, dot-separated). |
| `aHeader` | `out string` | Receives the decoded JOSE header JSON (for example `{"alg":"HS256","typ":"JWT"}`) when the token could be split. |
| `aPayload` | `out string` | Receives the decoded payload JSON with the registered and custom claims. |
| `aError` | `out string` | Cleared on entry; populated with a human-readable reason when the algorithm is disabled or the signature is invalid. |

**Returns:** True when the JWT is well-formed and its signature verifies against the configured key material for the algorithm declared in its header; False otherwise. (`bool`)

**Remarks**

Low-level helper that verifies only the signature — it does not fire the `OnJWT*` events and does not run the `Validations` claim checks (`iat`, `nbf`, `exp`); use `IsJWTTokenValid` for the full request pipeline. The algorithm is read from the token header and matched against `JWTOptions.Algorithms.HS/RS/ES`; if the corresponding `Enabled` flag is False the method returns False and writes "[family] Algorithm not supported" to `aError`. Raises an exception when the token cannot be split into three parts.

