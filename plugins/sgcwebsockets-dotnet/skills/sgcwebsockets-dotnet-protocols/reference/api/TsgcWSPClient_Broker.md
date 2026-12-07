# TsgcWSPClient_Broker

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string Guid { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string Protocol { get; }` | `string` |
| `bool QueueMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |
| `TsgcWSBrokerBinary WSBrokerBinaryWrite { get; set; }` | [TsgcWSBrokerBinary](../types/TsgcWSBrokerBinary.md) |
| `TsgcWSBrokerMessage WSBrokerMessageWrite { get; set; }` | [TsgcWSBrokerMessage](../types/TsgcWSBrokerMessage.md) |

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
| `void DoRegisterProtocol(TsgcWSProtocol aObject)` | `void` |
| `void DoUnRegisterProtocol(TsgcWSProtocol aObject)` | `void` |
| `void EnterCS()` | `void` |
| `void LeaveCS()` | `void` |
| `void QueueClear()` | `void` |
| `void RegisterProtocol(TsgcWSProtocol aObject)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void UnRegisterProtocol(TsgcWSProtocol aObject)` | `void` |

