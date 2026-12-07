# TsgcWSProtocol_Broker_Client

kind: class
unit: sgcWebSocket_Protocol_Broker_Client

## Properties

| Delphi | Type |
| --- | --- |
| `WSBrokerMessageWrite: TsgcWSBrokerMessage` | [TsgcWSBrokerMessage](./TsgcWSBrokerMessage.md) |
| `WSBrokerBinaryWrite: TsgcWSBrokerBinary` | [TsgcWSBrokerBinary](./TsgcWSBrokerBinary.md) |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](./TsgcWSComponent_WSClient.md) |
| `Protocol: string (read-only)` | `string` |
| `Guid: String` | `String` |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](./TwsProtocolMessage.md) |
| `QueueMessages: Boolean` | `Boolean` |
| `LastError: string (read-only)` | `string` |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](./TsgcWSConnectEvent.md) |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](./TsgcWSDisconnectEvent.md) |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](./TsgcWSMessageEvent.md) |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](./TsgcWSBinaryEvent.md) |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](./TsgcWSFragmentedEvent.md) |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](./TsgcWSErrorEvent.md) |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](./TsgcExceptionEvent.md) |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](./TsgcWSSendBufferFullEvent.md) |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](./TsgcWSQueueDrainedEvent.md) |

## Methods

```pascal
procedure DoRegisterProtocol(aObject: TsgcWSProtocol);
procedure DoUnRegisterProtocol(aObject: TsgcWSProtocol);
procedure RegisterProtocol(aObject: TsgcWSProtocol);
procedure UnRegisterProtocol(aObject: TsgcWSProtocol);
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
procedure QueueClear;
```

