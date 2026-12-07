# TsgcWSAPIServer_OpenAPI

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Server_API_OpenAPI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `IsgcOpenAPIDispatcher Dispatcher { get; set; }` | [IsgcOpenAPIDispatcher](../types/IsgcOpenAPIDispatcher.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcOpenAPIAfterRequestEvent OnAfterRequest { get; set; }` | [TsgcOpenAPIAfterRequestEvent](../types/TsgcOpenAPIAfterRequestEvent.md) |
| `TsgcOpenAPIAuthenticateEvent OnAuthenticate { get; set; }` | [TsgcOpenAPIAuthenticateEvent](../types/TsgcOpenAPIAuthenticateEvent.md) |
| `TsgcOpenAPIBeforeRequestEvent OnBeforeRequest { get; set; }` | [TsgcOpenAPIBeforeRequestEvent](../types/TsgcOpenAPIBeforeRequestEvent.md) |
| `TsgcOpenAPIExceptionEvent OnException { get; set; }` | [TsgcOpenAPIExceptionEvent](../types/TsgcOpenAPIExceptionEvent.md) |
| `TsgcOpenAPIRequestEvent OnRequest { get; set; }` | [TsgcOpenAPIRequestEvent](../types/TsgcOpenAPIRequestEvent.md) |
| `TsgcOpenAPIValidateAPIKeyEvent OnValidateAPIKey { get; set; }` | [TsgcOpenAPIValidateAPIKeyEvent](../types/TsgcOpenAPIValidateAPIKeyEvent.md) |
| `TsgcOpenAPIValidateBasicEvent OnValidateBasic { get; set; }` | [TsgcOpenAPIValidateBasicEvent](../types/TsgcOpenAPIValidateBasicEvent.md) |
| `TsgcOpenAPIValidateBearerEvent OnValidateBearer { get; set; }` | [TsgcOpenAPIValidateBearerEvent](../types/TsgcOpenAPIValidateBearerEvent.md) |
| `TsgcOpenAPIValidationErrorEvent OnValidationError { get; set; }` | [TsgcOpenAPIValidationErrorEvent](../types/TsgcOpenAPIValidationErrorEvent.md) |
| `TsgcOpenAPIServer_Options OpenAPIOptions { get; set; }` | [TsgcOpenAPIServer_Options](../types/TsgcOpenAPIServer_Options.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `void LoadFromFile(string aFileName)` | `void` |
| `void LoadFromString(string aSpec)` | `void` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |

