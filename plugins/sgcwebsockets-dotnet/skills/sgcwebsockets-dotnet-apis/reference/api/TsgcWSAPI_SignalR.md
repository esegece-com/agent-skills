# TsgcWSAPI_SignalR

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcWSSignalR_Options SignalR { get; set; }` | [TsgcWSSignalR_Options](../types/TsgcWSSignalR_Options.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSSignalRConnectEvent](../types/TsgcWSSignalRConnectEvent.md) |
| `OnDisconnect` | [TsgcWSSignalRDisconnectEvent](../types/TsgcWSSignalRDisconnectEvent.md) |
| `OnError` | [TsgcWSSignalRErrorEvent](../types/TsgcWSSignalRErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnKeepAlive` | [TsgcWSSignalRKeepAliveEvent](../types/TsgcWSSignalRKeepAliveEvent.md) |
| `OnMessage` | [TsgcWSSignalRMessageEvent](../types/TsgcWSSignalRMessageEvent.md) |
| `OnResult` | [TsgcWSSignalRResultEvent](../types/TsgcWSSignalRResultEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void WriteData(string Text)` | `void` |

