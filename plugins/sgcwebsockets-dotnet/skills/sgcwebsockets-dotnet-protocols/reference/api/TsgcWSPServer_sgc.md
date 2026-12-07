# TsgcWSPServer_sgc

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSProtocol_Broker_Server Broker { get; set; }` | [TsgcWSProtocol_Broker_Server](../types/TsgcWSProtocol_Broker_Server.md) |
| `string ClusterProtocolName { get; }` | `string` |
| `string Guid { get; set; }` | `string` |
| `TsgcWSHistoryOptions History { get; }` | `TsgcWSHistoryOptions` |
| `string LastError { get; }` | `string` |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string Protocol { get; }` | `string` |
| `TsgcWSQoS_Options QoS { get; set; }` | [TsgcWSQoS_Options](../types/TsgcWSQoS_Options.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcWSAuthentication_Methods RPCAuthentication { get; set; }` | [TsgcWSAuthentication_Methods](../types/TsgcWSAuthentication_Methods.md) |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) |
| `TsgcQueueListChannels Subscriptions { get; set; }` | [TsgcQueueListChannels](../types/TsgcQueueListChannels.md) |
| `bool UseMatchesMask { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnAcknowledgment` | [TsgcWSAcknowledgment](../types/TsgcWSAcknowledgment.md) |
| `OnBeforePublish` | [TsgcWSBeforePublish](../types/TsgcWSBeforePublish.md) |
| `OnBeforeSubscription` | [TsgcWSBeforeSubscriptionEvent](../types/TsgcWSBeforeSubscriptionEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnNotification` | [TsgcWSNotificationEvent](../types/TsgcWSNotificationEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnRPC` | [TsgcWSRPCEvent](../types/TsgcWSRPCEvent.md) |
| `OnRPCAuthentication` | [TsgcWSRPCAuthenticationEvent](../types/TsgcWSRPCAuthenticationEvent.md) |
| `OnRawMessage` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) |
| `OnUnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Broadcast(string aMessage, string aChannel, string Exclude, string Include)` | `void` |
| `void Broadcast(Stream aStream, string aChannel, string Exclude, string Include, int aSize, TwsStreaming aStreaming)` | `void` |
| `bool ClearQueue(string aChannel)` | `bool` |
| `void Dispose()` | `void` |
| `void EnterCS()` | `void` |
| `void InjectClusterMessage(TsgcWSClusterMessage aMsg)` | `void` |
| `void LeaveCS()` | `void` |
| `void Publish(string aMessage, string aChannel, string aExclude, string aInclude, TwsQueue aQueue)` | `void` |
| `void Publish(string aMessage, string aChannel, TwsQueue aQueue)` | `void` |
| `void QueueClear()` | `void` |
| `void RPCError(string aID, int aCode, string aMessage, string aData)` | `void` |
| `void RPCResult(string aID, string aResult)` | `void` |
| `void SetCluster(object aCluster)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `bool WriteData(string aGuid, string aMessage)` | `bool` |

