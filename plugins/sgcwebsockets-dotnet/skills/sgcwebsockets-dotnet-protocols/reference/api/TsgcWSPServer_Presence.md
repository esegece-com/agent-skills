# TsgcWSPServer_Presence

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This is the Server Presence Protocol Component.

This is the Server Presence Protocol Component. You need to drop this component in the form and select a TsgcWebSocketServer Component using Server Property.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSAckServer_Options Acknowledgment { get; set; }` | [TsgcWSAckServer_Options](../types/TsgcWSAckServer_Options.md) | Configures server-side message acknowledgement and retry behavior. |
| `TsgcWSProtocol_Broker_Server Broker { get; set; }` | [TsgcWSProtocol_Broker_Server](../types/TsgcWSProtocol_Broker_Server.md) | Optional TsgcWSPServer_Broker that lets several server-side subprotocols share a single WebSocket server instead of each subprotocol owning its own Server. |
| `string ClusterProtocolName { get; }` | `string` | |
| `bool EncodeBase64 { get; set; }` | `bool` | If True, string values are base64-encoded before being placed into JSON frames. |
| `string Guid { get; set; }` | `string` | Unique identifier assigned to this Presence protocol instance. |
| `string LastError { get; }` | `string` | |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `string Protocol { get; }` | `string` | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | WebSocket server component hosting the Presence subprotocol. |
| `string Version { get; }` | `string` | Read-only version of the sgcWebSockets library. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBeforeNewChannel` | [TsgcWSPresenceBeforeNewChannel](../types/TsgcWSPresenceBeforeNewChannel.md) | Fired before a new channel is created; set Accept to False to reject it. |
| `OnBeforeNewChannelMember` | [TsgcWSPresenceBeforeNewMemberChannel](../types/TsgcWSPresenceBeforeNewMemberChannel.md) | Fired before a member is added to an existing channel; set Accept to False to refuse. |
| `OnBeforeNewMember` | [TsgcWSPresenceBeforeNewMember](../types/TsgcWSPresenceBeforeNewMember.md) | Fired before a client joins as a Presence member; set Accept to False to reject. |
| `OnBeforePublishMsg` | [TsgcWSPresenceBeforePublishMsgEvent](../types/TsgcWSPresenceBeforePublishMsgEvent.md) | Fired before a client-published message is relayed; set Accept to False to drop it. |
| `OnBeforeSendMembers` | [TsgcWSPresenceBeforeSendMembersEvent](../types/TsgcWSPresenceBeforeSendMembersEvent.md) | Fired before the channel member list is sent to a subscriber; set Accept to False to suppress it. |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fired when a client completes the WebSocket handshake for the Presence protocol. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fired when a client disconnects from the Presence protocol. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fired when a transport-level error is reported for a connection. |
| `OnErrorMemberChannel` | [TsgcWSPresenceMemberChannelErrorEvent](../types/TsgcWSPresenceMemberChannelErrorEvent.md) | Fired when a member- or channel-related operation is rejected. |
| `OnErrorPublishMsg` | [TsgcWSPresencePublishMsgErrorEvent](../types/TsgcWSPresencePublishMsgErrorEvent.md) | Fired when a publish request from a client is rejected. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fired when an unhandled exception is caught while processing a Presence message. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnNewChannel` | [TsgcWSPresenceNewChannel](../types/TsgcWSPresenceNewChannel.md) | Fired after a new channel has been accepted and registered. |
| `OnNewChannelMember` | [TsgcWSPresenceNewMemberChannelEvent](../types/TsgcWSPresenceNewMemberChannelEvent.md) | Fired after a member has successfully joined a channel. |
| `OnNewMember` | [TsgcWSPresenceNewMemberEvent](../types/TsgcWSPresenceNewMemberEvent.md) | Fired after a new member has been accepted and added to the member list. |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnRawMessage` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | Fired for every raw frame received before the Presence protocol parses it. |
| `OnRemoveChannelMember` | [TsgcWSPresenceRemoveMemberChannelEvent](../types/TsgcWSPresenceRemoveMemberChannelEvent.md) | Fired when a member leaves a channel, whether by unsubscribing or disconnecting. |
| `OnRemoveMember` | [TsgcWSPresenceRemoveMemberEvent](../types/TsgcWSPresenceRemoveMemberEvent.md) | Fired when a member disconnects or is removed from the Presence protocol. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Broadcast(string aText, string aChannel)` | `void` | Sends a message to all connected clients, or only to members of a given channel. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void InjectClusterMessage(TsgcWSClusterMessage msg)` | `void` | |
| `void LeaveCS()` | `void` | |
| `void QueueClear()` | `void` | |
| `void SetCluster(object aCluster)` | `void` | |
| `void SetForwarder(Action<TsgcWSClusterMessage> forward)` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |

## Method details

### Broadcast

Sends a message to all connected clients, or only to members of a given channel.

```csharp
void Broadcast(string aText, string aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | The message text to broadcast. |
| `aChannel` | `string` | Optional channel name. When empty (the default) the message is delivered to every client connected to the Presence protocol; when set, only members subscribed to that channel receive it. |

**Remarks**

Broadcast lets the server push a text message without going through any client Publish call. With an empty channel name the message is relayed to every client using the Presence protocol; passing a channel name restricts delivery to the members currently subscribed to that channel.

