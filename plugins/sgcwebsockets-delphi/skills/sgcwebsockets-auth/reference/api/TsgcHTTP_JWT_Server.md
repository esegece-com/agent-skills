# TsgcHTTP_JWT_Server

unit: sgcHTTP
Edition: Enterprise

Add `sgcHTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
function IsJWTUnauthorized(aConnection: TsgcWSConnection): Boolean;
procedure GetJWTResponseError(const aConnection: TsgcWSConnection; var aResponseCode: Integer; var aResponseText: string; var aHeaders: TStringList);
```

C++Builder

```cpp
bool __fastcall ResolveUser(const UnicodeString aPayload, UnicodeString &aUsername, UnicodeString &aRoles);
bool __fastcall Validate(const UnicodeString aJWT, UnicodeString &aHeader, UnicodeString &aPayload, UnicodeString &aError);
bool __fastcall IsJWTTokenValid(TsgcWSConnection * aConnection, TStringList * aHeaders);
bool __fastcall IsJWTUnauthorized(TsgcWSConnection * aConnection);
void __fastcall GetJWTResponseError(TsgcWSConnection * const aConnection, int &aResponseCode, UnicodeString &aResponseText, TStringList * &aHeaders);
```

| Methods | Description |
| --- | --- |
| `Validate` | Decodes a JWT string and validates its signature against the configured algorithm, returning the decoded Header, Payload and any error text. |
| `IsJWTTokenValid` | Validates the Bearer token carried in the request: runs the full pipeline (OnJWTBeforeRequest, signature check, claim validations, OnJWTAfterValidateToken) and returns True when the token is accepted. |
| `IsJWTUnauthorized` | Final 401 gate: fires OnJWTUnauthorized so the application can accept the connection (CORS pre-flight, whitelisted endpoints) and returns True when the request must be rejected as Unauthorized. |

