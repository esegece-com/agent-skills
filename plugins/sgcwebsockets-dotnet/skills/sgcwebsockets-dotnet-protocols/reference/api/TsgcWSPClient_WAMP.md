# TsgcWSPClient_WAMP

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string Guid { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string Protocol { get; }` | `string` |
| `bool QueueMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnCallError` | [TsgcWSCallErrorEvent](../types/TsgcWSCallErrorEvent.md) |
| `OnCallProgressResult` | [TsgcWSCallProgresslResultEvent](../types/TsgcWSCallProgresslResultEvent.md) |
| `OnCallResult` | [TsgcWSCallResultEvent](../types/TsgcWSCallResultEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnEvent` | [TsgcWSEvent](../types/TsgcWSEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnRawMessage` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnWelcome` | [TsgcWSWelcomeEvent](../types/TsgcWSProtocol_WAMP_Client.TsgcWSWelcomeEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Call(string aCallId, string aProcURI, string aArguments)` | `void` |
| `void CancelCall(string aCallId)` | `void` |
| `void Dispose()` | `void` |
| `void EnterCS()` | `void` |
| `void LeaveCS()` | `void` |
| `void Prefix(string aPrefix, string aURI)` | `void` |
| `void Publish(string aTopicURI, string aEvent, string aExclude, string aEligible)` | `void` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void Subscribe(string aTopicURI)` | `void` |
| `void UnSubscribe(string aTopicURI)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

