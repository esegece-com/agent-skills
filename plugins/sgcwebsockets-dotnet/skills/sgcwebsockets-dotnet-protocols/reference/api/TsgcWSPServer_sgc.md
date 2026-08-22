# TsgcWSPServer_sgc

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string Guid { get; set; }` | `string` |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcTCPComponent_Server Server { get; set; }` | [TsgcTCPComponent_Server](../types/TsgcTCPComponent_Server.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBeforeSubscription` | [TsgcWSSGCServerBeforeSubscriptionEvent](../types/TsgcWSSGCServerBeforeSubscriptionEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnNotification` | [TsgcWSSGCServerNotificationEvent](../types/TsgcWSSGCServerNotificationEvent.md) |
| `OnRPC` | [TsgcWSSGCServerRPCEvent](../types/TsgcWSSGCServerRPCEvent.md) |
| `OnRPCAuthentication` | [TsgcWSSGCServerRPCAuthenticationEvent](../types/TsgcWSSGCServerRPCAuthenticationEvent.md) |
| `OnRawMessage` | [TsgcWSP_OnRawMessage](../types/TsgcWSP_OnRawMessage.md) |
| `OnSubscription` | [TsgcWSSGCServerSubscriptionEvent](../types/TsgcWSSGCServerSubscriptionEvent.md) |
| `OnUnSubscription` | [TsgcWSSGCServerUnSubscriptionEvent](../types/TsgcWSSGCServerUnSubscriptionEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Broadcast(string aMessage, string aChannel, string aExclude, string aInclude)` | `void` |
| `void ClearQueue(string aChannel)` | `void` |
| `void Publish(string aMessage, string aChannel, string aExclude, string aInclude)` | `void` |
| `void RPCError(string aIdMethod, int aCode, string aMessage, string aData)` | `void` |
| `void RPCResult(string aIdMethod, string aMethod)` | `void` |

