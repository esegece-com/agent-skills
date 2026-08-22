# TsgcWSAPI_Discord

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `TsgcWSDiscord_Options DiscordOptions { get; set; }` | [TsgcWSDiscord_Options](../types/TsgcWSDiscord_Options.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnDiscordDispatch` | [TsgcWSDiscordDispatchEvent](../types/TsgcWSDiscordDispatchEvent.md) |
| `OnDiscordEventChanged` | [TsgcWSDiscordEventEvent](../types/TsgcWSDiscordEventEvent.md) |
| `OnDiscordReadyChanged` | [TsgcWSDiscordReadyEvent](../types/TsgcWSDiscordReadyEvent.md) |
| `OnDiscordResumed` | [TsgcWSDiscordResumedEvent](../types/TsgcWSDiscordResumedEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHTTPException` | [TsgcWSDiscordHTTPExceptionEvent](../types/TsgcWSDiscordHTTPExceptionEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `string DELETE_Request(string Path)` | `string` |
| `string GET_Request(string Path)` | `string` |
| `string PATCH_Request(string Path, string Message)` | `string` |
| `string POST_Request(string Path, string Message)` | `string` |
| `string PUT_Request(string Path, string Message)` | `string` |
| `void Ping()` | `void` |

