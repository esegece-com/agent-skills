# TsgcWSPClient_sgc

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
| `OnAcknowledgment` | [TsgcWSSGCAcknowledgmentEvent](../types/TsgcWSSGCAcknowledgmentEvent.md) |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnEvent` | [TsgcWSSGCEventEvent](../types/TsgcWSSGCEventEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnRPCError` | [TsgcWSSGCRPCErrorEvent](../types/TsgcWSSGCRPCErrorEvent.md) |
| `OnRPCResult` | [TsgcWSSGCRPCResultEvent](../types/TsgcWSSGCRPCResultEvent.md) |
| `OnRawMessage` | [TsgcWSP_OnRawMessage](../types/TsgcWSP_OnRawMessage.md) |
| `OnSession` | [TsgcWSSGCSessionEvent](../types/TsgcWSSGCSessionEvent.md) |
| `OnSubscription` | [TsgcWSSGCSubscriptionEvent](../types/TsgcWSSGCSubscriptionEvent.md) |
| `OnUnSubscription` | [TsgcWSSGCUnSubscriptionEvent](../types/TsgcWSSGCUnSubscriptionEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Broadcast(string aText, string aChannel)` | `void` |
| `void Commit(string aChannel)` | `void` |
| `void GetSession()` | `void` |
| `void Notify(string aMethod, string aParams)` | `void` |
| `void Publish(string aText, string aChannel)` | `void` |
| `void RPC(string aIdMethod, string aMethod, string aParams)` | `void` |
| `void RollBack(string aChannel)` | `void` |
| `void StartTransaction(string aChannel)` | `void` |
| `void Subscribe(string aChannel)` | `void` |
| `void UnSubscribe(string aChannel)` | `void` |
| `void UnSubscribeAll()` | `void` |
| `void WriteData(string aText)` | `void` |

