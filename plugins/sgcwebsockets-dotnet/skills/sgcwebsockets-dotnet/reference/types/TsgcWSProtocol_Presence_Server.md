# TsgcWSProtocol_Presence_Server

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSAckServer_Options Acknowledgment { get; set; }` | [TsgcWSAckServer_Options](TsgcWSAckServer_Options.md) |
| `TsgcWSProtocol_Broker_Server Broker { get; set; }` | [TsgcWSProtocol_Broker_Server](TsgcWSProtocol_Broker_Server.md) |
| `string ClusterProtocolName { get; }` | `string` |
| `bool EncodeBase64 { get; set; }` | `bool` |
| `string Guid { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](TwsProtocolMessage.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `string Protocol { get; }` | `string` |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](TsgcWSComponent_Server.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeNewChannel` | [TsgcWSPresenceBeforeNewChannel](TsgcWSPresenceBeforeNewChannel.md) |
| `OnBeforeNewChannelMember` | [TsgcWSPresenceBeforeNewMemberChannel](TsgcWSPresenceBeforeNewMemberChannel.md) |
| `OnBeforeNewMember` | [TsgcWSPresenceBeforeNewMember](TsgcWSPresenceBeforeNewMember.md) |
| `OnBeforePublishMsg` | [TsgcWSPresenceBeforePublishMsgEvent](TsgcWSPresenceBeforePublishMsgEvent.md) |
| `OnBeforeSendMembers` | [TsgcWSPresenceBeforeSendMembersEvent](TsgcWSPresenceBeforeSendMembersEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnErrorMemberChannel` | [TsgcWSPresenceMemberChannelErrorEvent](TsgcWSPresenceMemberChannelErrorEvent.md) |
| `OnErrorPublishMsg` | [TsgcWSPresencePublishMsgErrorEvent](TsgcWSPresencePublishMsgErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](TsgcWSMessageEvent.md) |
| `OnNewChannel` | [TsgcWSPresenceNewChannel](TsgcWSPresenceNewChannel.md) |
| `OnNewChannelMember` | [TsgcWSPresenceNewMemberChannelEvent](TsgcWSPresenceNewMemberChannelEvent.md) |
| `OnNewMember` | [TsgcWSPresenceNewMemberEvent](TsgcWSPresenceNewMemberEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](TsgcWSQueueDrainedEvent.md) |
| `OnRawMessage` | [TsgcWSRawMessageEvent](TsgcWSRawMessageEvent.md) |
| `OnRemoveChannelMember` | [TsgcWSPresenceRemoveMemberChannelEvent](TsgcWSPresenceRemoveMemberChannelEvent.md) |
| `OnRemoveMember` | [TsgcWSPresenceRemoveMemberEvent](TsgcWSPresenceRemoveMemberEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Broadcast(string aText, string aChannel)` | `void` |
| `void Dispose()` | `void` |
| `void EnterCS()` | `void` |
| `void InjectClusterMessage(TsgcWSClusterMessage msg)` | `void` |
| `void LeaveCS()` | `void` |
| `void QueueClear()` | `void` |
| `void SetCluster(object aCluster)` | `void` |
| `void SetForwarder(Action<TsgcWSClusterMessage> forward)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |

