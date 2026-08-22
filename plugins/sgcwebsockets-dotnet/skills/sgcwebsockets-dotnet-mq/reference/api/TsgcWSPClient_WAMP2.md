# TsgcWSPClient_WAMP2

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `string Guid { get; set; }` | `string` |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnRawMessage` | [TsgcWSP_OnRawMessage](../types/TsgcWSP_OnRawMessage.md) |
| `OnWAMP2Abort` | [TsgcWSWAMP2AbortEvent](../types/TsgcWSWAMP2AbortEvent.md) |
| `OnWAMP2Challenge` | [TsgcWSWAMP2ChallengeEvent](../types/TsgcWSWAMP2ChallengeEvent.md) |
| `OnWAMP2Error` | [TsgcWSWAMP2ErrorEvent](../types/TsgcWSWAMP2ErrorEvent.md) |
| `OnWAMP2Event` | [TsgcWSWAMP2EventEvent](../types/TsgcWSWAMP2EventEvent.md) |
| `OnWAMP2GoodBye` | [TsgcWSWAMP2GoodByeEvent](../types/TsgcWSWAMP2GoodByeEvent.md) |
| `OnWAMP2Published` | [TsgcWSWAMP2PublishedEvent](../types/TsgcWSWAMP2PublishedEvent.md) |
| `OnWAMP2Registered` | [TsgcWSWAMP2RegisteredEvent](../types/TsgcWSWAMP2RegisteredEvent.md) |
| `OnWAMP2Result` | [TsgcWSWAMP2ResultEvent](../types/TsgcWSWAMP2ResultEvent.md) |
| `OnWAMP2Session` | [TsgcWSWAMP2SessionEvent](../types/TsgcWSWAMP2SessionEvent.md) |
| `OnWAMP2Subscribed` | [TsgcWSWAMP2SubscribedEvent](../types/TsgcWSWAMP2SubscribedEvent.md) |
| `OnWAMP2UnRegistered` | [TsgcWSWAMP2UnRegisteredEvent](../types/TsgcWSWAMP2UnRegisteredEvent.md) |
| `OnWAMP2UnSubscribed` | [TsgcWSWAMP2UnSubscribedEvent](../types/TsgcWSWAMP2UnSubscribedEvent.md) |
| `OnWAMP2Welcome` | [TsgcWSWAMP2WelcomeEvent](../types/TsgcWSWAMP2WelcomeEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Abort(string aDetails, string aReason)` | `void` |
| `void Call(string aProcedure, string aArguments, string aArgumentsKw, string aOptions, long aRequestId)` | `void` |
| `void GoodBye(string aDetails, string aReason)` | `void` |
| `void Invocation(long aRegistrationId, string aDetails, string aArguments, string aArgumentsKw, long aRequestId)` | `void` |
| `void InvocationError(long aRequestId, string aDetails, string aTopic, string aArguments, string aArgumentsKw)` | `void` |
| `void Publish(string aTopic, string aArguments, string aArgumentsKw, string aOptions, long aRequestId)` | `void` |
| `void RegisterCall(string aProcedure, string aOptions, long aRequestId)` | `void` |
| `void Subscribe(string aTopic, string aOptions, long aRequestId)` | `void` |
| `void UnRegisterCall(long aRegistrationId, long aRequestId)` | `void` |
| `void UnSubscribe(long aSubscriptionId, long aRequestId)` | `void` |
| `void Yield(string aOptions, string aArguments, string aArgumentsKw, long aRequestId)` | `void` |

