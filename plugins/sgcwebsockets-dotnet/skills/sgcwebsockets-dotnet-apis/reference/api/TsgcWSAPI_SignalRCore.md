# TsgcWSAPI_SignalRCore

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
| `TsgcWSSignalRCore_Options SignalRCore { get; set; }` | [TsgcWSSignalRCore_Options](../types/TsgcWSSignalRCore_Options.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnCancelInvocation` | [TsgcWSSignalRCoreCancelInvocationEvent](../types/TsgcWSSignalRCoreCancelInvocationEvent.md) |
| `OnClose` | [TsgcWSSignalRCoreCloseEvent](../types/TsgcWSSignalRCoreCloseEvent.md) |
| `OnCompletion` | [TsgcWSSignalRCoreCompletionEvent](../types/TsgcWSSignalRCoreCompletionEvent.md) |
| `OnConnect` | [TsgcWSSignalRCoreConnectEvent](../types/TsgcWSSignalRCoreConnectEvent.md) |
| `OnDisconnect` | [TsgcWSSignalRCoreDisconnectEvent](../types/TsgcWSSignalRCoreDisconnectEvent.md) |
| `OnError` | [TsgcWSSignalRCoreErrorEvent](../types/TsgcWSSignalRCoreErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnInvocation` | [TsgcWSSignalRCoreInvocationEvent](../types/TsgcWSSignalRCoreInvocationEvent.md) |
| `OnKeepAlive` | [TsgcWSSignalRCoreKeepAliveEvent](../types/TsgcWSSignalRCoreKeepAliveEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnStreamInvocation` | [TsgcWSSignalRCoreStreamInvocationEvent](../types/TsgcWSSignalRCoreStreamInvocationEvent.md) |
| `OnStreamItem` | [TsgcWSSignalRCoreStreamItemEvent](../types/TsgcWSSignalRCoreStreamItemEvent.md) |

