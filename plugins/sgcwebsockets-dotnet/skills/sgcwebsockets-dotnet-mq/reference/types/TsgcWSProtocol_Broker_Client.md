# TsgcWSProtocol_Broker_Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](TsgcWSComponent_WSClient.md) |
| `string Guid { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](TwsProtocolMessage.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `string Protocol { get; }` | `string` |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcWSBrokerBinary WSBrokerBinaryWrite { get; set; }` | [TsgcWSBrokerBinary](TsgcWSBrokerBinary.md) |
| `TsgcWSBrokerMessage WSBrokerMessageWrite { get; set; }` | [TsgcWSBrokerMessage](TsgcWSBrokerMessage.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](TsgcWSSendBufferFullEvent.md) |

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

