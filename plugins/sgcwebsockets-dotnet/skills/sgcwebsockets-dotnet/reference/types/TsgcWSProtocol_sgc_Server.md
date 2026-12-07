# TsgcWSProtocol_sgc_Server

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSProtocol_Broker_Server Broker { get; set; }` | [TsgcWSProtocol_Broker_Server](TsgcWSProtocol_Broker_Server.md) |
| `string ClusterProtocolName { get; }` | `string` |
| `string Guid { get; set; }` | `string` |
| `TsgcWSHistoryOptions History { get; }` | `TsgcWSHistoryOptions` |
| `string LastError { get; }` | `string` |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](TwsProtocolMessage.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `string Protocol { get; }` | `string` |
| `TsgcWSQoS_Options QoS { get; set; }` | [TsgcWSQoS_Options](TsgcWSQoS_Options.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcWSAuthentication_Methods RPCAuthentication { get; set; }` | [TsgcWSAuthentication_Methods](TsgcWSAuthentication_Methods.md) |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](TsgcWSComponent_Server.md) |
| `TsgcQueueListChannels Subscriptions { get; set; }` | [TsgcQueueListChannels](TsgcQueueListChannels.md) |
| `bool UseMatchesMask { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnAcknowledgment` | [TsgcWSAcknowledgment](TsgcWSAcknowledgment.md) |
| `OnBeforePublish` | [TsgcWSBeforePublish](TsgcWSBeforePublish.md) |
| `OnBeforeSubscription` | [TsgcWSBeforeSubscriptionEvent](TsgcWSBeforeSubscriptionEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](TsgcWSMessageEvent.md) |
| `OnNotification` | [TsgcWSNotificationEvent](TsgcWSNotificationEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](TsgcWSQueueDrainedEvent.md) |
| `OnRPC` | [TsgcWSRPCEvent](TsgcWSRPCEvent.md) |
| `OnRPCAuthentication` | [TsgcWSRPCAuthenticationEvent](TsgcWSRPCAuthenticationEvent.md) |
| `OnRawMessage` | [TsgcWSRawMessageEvent](TsgcWSRawMessageEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](TsgcWSSendBufferFullEvent.md) |
| `OnSubscription` | [TsgcWSSubscriptionEvent](TsgcWSSubscriptionEvent.md) |
| `OnUnSubscription` | [TsgcWSSubscriptionEvent](TsgcWSSubscriptionEvent.md) |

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

