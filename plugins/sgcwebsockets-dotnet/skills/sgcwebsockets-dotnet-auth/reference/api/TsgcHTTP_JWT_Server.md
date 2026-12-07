# TsgcHTTP_JWT_Server

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcHTTP_JWT_Server_Options JWTOptions { get; set; }` | [TsgcHTTP_JWT_Server_Options](../types/TsgcHTTP_JWT_Server_Options.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTPServer_Users Users { get; set; }` | [TsgcHTTPServer_Users](../types/TsgcHTTPServer_Users.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnJWTAfterValidateToken` | [TsgcHTTPJWTAfterValidateTokenEvent](../types/TsgcHTTPJWTAfterValidateTokenEvent.md) |
| `OnJWTBeforeRequest` | [TsgcHTTPJWTBeforeRequestEvent](../types/TsgcHTTPJWTBeforeRequestEvent.md) |
| `OnJWTBeforeValidateSignature` | [TsgcHTTPJWTBeforeValidateSignatureEvent](../types/TsgcHTTPJWTBeforeValidateSignatureEvent.md) |
| `OnJWTBeforeValidateToken` | [TsgcHTTPJWTBeforeValidateTokenEvent](../types/TsgcHTTPJWTBeforeValidateTokenEvent.md) |
| `OnJWTException` | [TsgcHTTPJWTExceptionEvent](../types/TsgcHTTPJWTExceptionEvent.md) |
| `OnJWTResponseError` | [TsgcHTTPJWTResponseErrorEvent](../types/TsgcHTTPJWTResponseErrorEvent.md) |
| `OnJWTUnauthorized` | [TsgcHTTPJWTUnauthorizedEvent](../types/TsgcHTTPJWTUnauthorizedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `void GetJWTResponseError(TsgcWSConnection aConnection, ref int aResponseCode, ref string aResponseText, ref List<string> aHeaders)` | `void` |
| `bool IsJWTTokenValid(TsgcWSConnection aConnection, List<string> aHeaders)` | `bool` |
| `bool IsJWTTokenValid(TsgcWSConnection aConnection, string aToken)` | `bool` |
| `bool IsJWTUnauthorized(TsgcWSConnection aConnection)` | `bool` |
| `void QueueClear()` | `void` |
| `bool ResolveUser(string aPayload, out string aUsername, out string aRoles)` | `bool` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `bool Validate(string aJWT, out string aHeader, out string aPayload, out string aError)` | `bool` |

