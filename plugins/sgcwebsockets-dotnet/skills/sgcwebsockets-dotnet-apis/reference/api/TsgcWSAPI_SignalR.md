# TsgcWSAPI_SignalR

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string LastError { get; }` | `string` |
| `TsgcWSSignalR_Negotiation Negotiation { get; set; }` | [TsgcWSSignalR_Negotiation](../types/TsgcWSSignalR_Negotiation.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcWSSignalR_Options SignalR { get; set; }` | [TsgcWSSignalR_Options](../types/TsgcWSSignalR_Options.md) |
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `string URL { get; }` | `string` |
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
| `OnSignalRBinary` | [TsgcWSSignalRBinaryEvent](../types/TsgcWSSignalRBinaryEvent.md) |
| `OnSignalRConnect` | [TsgcWSSignalRConnectEvent](../types/TsgcWSSignalRConnectEvent.md) |
| `OnSignalRDisconnect` | [TsgcWSSignalRDisconnectEvent](../types/TsgcWSSignalRDisconnectEvent.md) |
| `OnSignalRError` | [TsgcWSSignalRErrorEvent](../types/TsgcWSSignalRErrorEvent.md) |
| `OnSignalRKeepAlive` | [TsgcWSSignalRKeepAliveEvent](../types/TsgcWSSignalRKeepAliveEvent.md) |
| `OnSignalRMessage` | [TsgcWSSignalRMessageEvent](../types/TsgcWSSignalRMessageEvent.md) |
| `OnSignalRResult` | [TsgcWSSignalRResultEvent](../types/TsgcWSSignalRResultEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

