# TsgcWSPClient_WAMP2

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
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnRawMessage` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnWAMPAbort` | [TsgcWSAbortEvent](../types/TsgcWSAbortEvent.md) |
| `OnWAMPChallenge` | [TsgcWSChallengeEvent](../types/TsgcWSChallengeEvent.md) |
| `OnWAMPError` | [TsgcWSErrorEvent](../types/TsgcWSProtocol_WAMP2_Client.TsgcWSErrorEvent.md) |
| `OnWAMPEvent` | [TsgcWSEventEvent](../types/TsgcWSEventEvent.md) |
| `OnWAMPGoodBye` | [TsgcWSGoodByeEvent](../types/TsgcWSGoodByeEvent.md) |
| `OnWAMPPublished` | [TsgcWSPublishedEvent](../types/TsgcWSPublishedEvent.md) |
| `OnWAMPRegistered` | [TsgcWSRegisteredEvent](../types/TsgcWSRegisteredEvent.md) |
| `OnWAMPResult` | [TsgcWSResultEvent](../types/TsgcWSResultEvent.md) |
| `OnWAMPSession` | [TsgcWSSessionEvent](../types/TsgcWSProtocol_WAMP2_Client.TsgcWSSessionEvent.md) |
| `OnWAMPSubscribed` | [TsgcWSSubscribedEvent](../types/TsgcWSSubscribedEvent.md) |
| `OnWAMPUnRegistered` | [TsgcWSUnRegisteredEvent](../types/TsgcWSUnRegisteredEvent.md) |
| `OnWAMPUnsubscribed` | [TsgcWSUnsubscribedEvent](../types/TsgcWSUnsubscribedEvent.md) |
| `OnWAMPWelcome` | [TsgcWSWelcomeEvent](../types/TsgcWSProtocol_WAMP2_Client.TsgcWSWelcomeEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Abort(string aDetails, string aReason)` | `void` |
| `void Call(string aProcedure, string aArguments, string aArgumentsKw, string aOptions, long aRequestId)` | `void` |
| `void Dispose()` | `void` |
| `void EnterCS()` | `void` |
| `void GoodBye(string aDetails, string aReason)` | `void` |
| `void Invocation(long aRegistrationId, string aDetails, string aArguments, string aArgumentsKw, long aRequestId)` | `void` |
| `void InvocationError(long aRequestId, string aDetails, string aTopic, string aArguments, string aArgumentsKw)` | `void` |
| `void LeaveCS()` | `void` |
| `void Publish(string aTopic, string aArguments, string aArgumentsKw, string aOptions, long aRequestId)` | `void` |
| `void QueueClear()` | `void` |
| `void RegisterCall(string aProcedure, string aOptions, long aRequestId)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void Subscribe(string aTopic, string aOptions, long aRequestId)` | `void` |
| `void UnRegisterCall(long aRegistrationId, long aRequestId)` | `void` |
| `void UnSubscribe(long aSubscriptionId, long aRequestId)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |
| `void Yield(string aOptions, string aArguments, string aArgumentsKw, long aRequestId)` | `void` |

