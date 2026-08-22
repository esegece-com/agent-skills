# TsgcHTTP_JWT_Server

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string ID { get; set; }` | `string` |
| `TsgcHTTP_JWT_Server_Options JWTOptions { get; set; }` | [TsgcHTTP_JWT_Server_Options](../types/TsgcHTTP_JWT_Server_Options.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnJWTAfterValidateToken` | [TsgcHTTPJWTAfterValidateTokenEvent](../types/TsgcHTTPJWTAfterValidateTokenEvent.md) |
| `OnJWTBeforeRequest` | [TsgcHTTPJWTBeforeRequestEvent](../types/TsgcHTTPJWTBeforeRequestEvent.md) |
| `OnJWTBeforeValidateSignature` | [TsgcHTTPJWTBeforeValidateSignatureEvent](../types/TsgcHTTPJWTBeforeValidateSignatureEvent.md) |
| `OnJWTBeforeValidateToken` | [TsgcHTTPJWTBeforeValidateTokenEvent](../types/TsgcHTTPJWTBeforeValidateTokenEvent.md) |
| `OnJWTException` | [TsgcHTTPJWTExceptionEvent](../types/TsgcHTTPJWTExceptionEvent.md) |
| `OnJWTUnauthorized` | [TsgcHTTPJWTUnauthorizedEvent](../types/TsgcHTTPJWTUnauthorizedEvent.md) |

