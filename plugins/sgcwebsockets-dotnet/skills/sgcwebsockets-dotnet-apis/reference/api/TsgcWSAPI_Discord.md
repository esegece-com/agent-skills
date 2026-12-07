# TsgcWSAPI_Discord

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `TsgcWSDiscord_Options DiscordOptions { get; set; }` | [TsgcWSDiscord_Options](../types/TsgcWSDiscord_Options.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `bool RawMessages { get; set; }` | `bool` |
| `int Sequence { get; }` | `int` |
| `string Session_Id { get; }` | `string` |
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `string URL { get; }` | `string` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnDiscordBeforeReconnect` | [TsgcWSDiscordDBeforeReconnectEvent](../types/TsgcWSDiscordDBeforeReconnectEvent.md) |
| `OnDiscordDispatch` | [TsgcWSDiscordDispatchEvent](../types/TsgcWSDiscordDispatchEvent.md) |
| `OnDiscordEvent` | [TsgcWSDiscordEvent](../types/TsgcWSDiscordEvent.md) |
| `OnDiscordReady` | [TsgcWSDiscordReadyEvent](../types/TsgcWSDiscordReadyEvent.md) |
| `OnDiscordResumed` | [TsgcWSDiscordResumedEvent](../types/TsgcWSDiscordResumedEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `string DELETE_Request(string aPath)` | `string` |
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `string GET_Request(string aPath)` | `string` |
| `string PATCH_Request(string aPath, string aMessage)` | `string` |
| `string POST_Request(string aPath, string aMessage)` | `string` |
| `string PUT_Request(string aPath, string aMessage)` | `string` |
| `void Ping()` | `void` |
| `void QueueClear()` | `void` |
| `bool Resume()` | `bool` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

