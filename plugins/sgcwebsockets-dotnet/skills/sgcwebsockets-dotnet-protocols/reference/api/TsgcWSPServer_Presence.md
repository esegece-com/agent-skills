# TsgcWSPServer_Presence

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSAckServer_Options Acknowledgment { get; set; }` | [TsgcWSAckServer_Options](../types/TsgcWSAckServer_Options.md) |
| `TsgcWSProtocol_Broker_Server Broker { get; set; }` | [TsgcWSProtocol_Broker_Server](../types/TsgcWSProtocol_Broker_Server.md) |
| `string ClusterProtocolName { get; }` | `string` |
| `bool EncodeBase64 { get; set; }` | `bool` |
| `string Guid { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string Protocol { get; }` | `string` |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeNewChannel` | [TsgcWSPresenceBeforeNewChannel](../types/TsgcWSPresenceBeforeNewChannel.md) |
| `OnBeforeNewChannelMember` | [TsgcWSPresenceBeforeNewMemberChannel](../types/TsgcWSPresenceBeforeNewMemberChannel.md) |
| `OnBeforeNewMember` | [TsgcWSPresenceBeforeNewMember](../types/TsgcWSPresenceBeforeNewMember.md) |
| `OnBeforePublishMsg` | [TsgcWSPresenceBeforePublishMsgEvent](../types/TsgcWSPresenceBeforePublishMsgEvent.md) |
| `OnBeforeSendMembers` | [TsgcWSPresenceBeforeSendMembersEvent](../types/TsgcWSPresenceBeforeSendMembersEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnErrorMemberChannel` | [TsgcWSPresenceMemberChannelErrorEvent](../types/TsgcWSPresenceMemberChannelErrorEvent.md) |
| `OnErrorPublishMsg` | [TsgcWSPresencePublishMsgErrorEvent](../types/TsgcWSPresencePublishMsgErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnNewChannel` | [TsgcWSPresenceNewChannel](../types/TsgcWSPresenceNewChannel.md) |
| `OnNewChannelMember` | [TsgcWSPresenceNewMemberChannelEvent](../types/TsgcWSPresenceNewMemberChannelEvent.md) |
| `OnNewMember` | [TsgcWSPresenceNewMemberEvent](../types/TsgcWSPresenceNewMemberEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnRawMessage` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) |
| `OnRemoveChannelMember` | [TsgcWSPresenceRemoveMemberChannelEvent](../types/TsgcWSPresenceRemoveMemberChannelEvent.md) |
| `OnRemoveMember` | [TsgcWSPresenceRemoveMemberEvent](../types/TsgcWSPresenceRemoveMemberEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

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

