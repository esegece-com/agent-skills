# TsgcWSPClient_Presence

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This is the Client Presence Protocol Component.

This is the Client Presence Protocol Component. You need to drop this component in the form and select a TsgcWebSocketClient Component using Client Property.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSAckClient_Options Acknowledgment { get; set; }` | [TsgcWSAckClient_Options](../types/TsgcWSAckClient_Options.md) | Enables per-message acknowledgments for Presence traffic and configures retry behavior. |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | WebSocket client component used as transport for the Presence subprotocol. |
| `bool EncodeBase64 { get; set; }` | `bool` | Base64-encodes the message payload before sending to keep binary-safe transport. |
| `string Guid { get; set; }` | `string` | Unique identifier used to route messages to a specific Presence protocol instance. |
| `string LastError { get; }` | `string` | |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `TsgcWSPresenceMember_Options Presence { get; set; }` | [TsgcWSPresenceMember_Options](../types/TsgcWSPresenceMember_Options.md) | Local member identity (name and arbitrary info) published to the server on join. |
| `string Protocol { get; }` | `string` | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only Presence subprotocol version string. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnChannelInvitation` | [TsgcWSPresenceChannelInvitationEvent](../types/TsgcWSPresenceChannelInvitationEvent.md) | Fires when this member is invited to a channel; set Accept to join. |
| `OnChannelInvitationResponse` | [TsgcWSPresenceChannelResultEvent](../types/TsgcWSPresenceChannelResultEvent.md) | Fires on the inviter with the response returned by the invited member. |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fires when the underlying WebSocket transport has connected to the server. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fires after the WebSocket transport has been disconnected. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fires when the transport reports a protocol-level error string. |
| `OnErrorMemberChannel` | [TsgcWSPresenceMemberChannelErrorEvent](../types/TsgcWSPresenceMemberChannelErrorEvent.md) | Fires when a subscription or member-related operation fails on the server. |
| `OnErrorPublishMsg` | [TsgcWSPresencePublishMsgErrorEvent](../types/TsgcWSPresencePublishMsgErrorEvent.md) | Fires when the server rejects a publication with an error. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fires when an unhandled exception is raised while processing a Presence message. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnGetMembers` | [TsgcWSPresenceGetMembersEvent](../types/TsgcWSPresenceGetMembersEvent.md) | Fires with the list of members returned by a GetMembers request. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnNewChannelMember` | [TsgcWSPresenceNewMemberChannelEvent](../types/TsgcWSPresenceNewMemberChannelEvent.md) | Fires when a member subscribes to a channel. |
| `OnNewMember` | [TsgcWSPresenceNewMemberEvent](../types/TsgcWSPresenceNewMemberEvent.md) | Fires when a new member joins the server. |
| `OnPublishMsg` | [TsgcWSPresencePublishMsgEvent](../types/TsgcWSPresencePublishMsgEvent.md) | Fires when a Publish message is received on a channel. |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnRawMessage` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | Fires for every incoming frame before Presence parsing; set Handled to skip default handling. |
| `OnRemoveChannelMember` | [TsgcWSPresenceRemoveMemberChannelEvent](../types/TsgcWSPresenceRemoveMemberChannelEvent.md) | Fires when a member unsubscribes from a channel. |
| `OnRemoveMember` | [TsgcWSPresenceRemoveMemberEvent](../types/TsgcWSPresenceRemoveMemberEvent.md) | Fires when an existing member disconnects from the server. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnSession` | [TsgcWSPresenceSessionEvent](../types/TsgcWSPresenceSessionEvent.md) | Fires when the server returns the session id assigned to this member. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void GetMembers()` | `void` | |
| `void GetMembers(string aChannel)` | `void` | |
| `void Invite(string aChannel, string aMemberID)` | `void` | Invites another member by id to join a channel. |
| `void LeaveCS()` | `void` | |
| `void Publish(string aText, string aChannel)` | `void` | Publishes a text message to every member of a channel. |
| `void QueueClear()` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Subscribe(string aChannel)` | `void` | Joins the local member to the given channel. |
| `void UnSubscribe(string aChannel)` | `void` | Removes the local member from the given channel. |
| `void WriteData(string aText)` | `void` | Low-level raw write hook; disabled on the Presence client and kept only for API compatibility. |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` | Low-level raw write hook; disabled on the Presence client and kept only for API compatibility. |

## Method details

### Invite

Invites another member by id to join a channel.

```csharp
void Invite(string aChannel, string aMemberID);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the channel the invited member is asked to join. |
| `aMemberID` | `string` | Session id of the target member (typically the Session value received through OnSession by the invitee). |

**Remarks**

Sends a channel invitation to the member identified by aMemberID. The remote client receives OnChannelInvitation; if it sets Accept to True it is automatically subscribed to the channel, otherwise an error is returned to the inviter. Either way the inviter is notified through OnChannelInvitationResponse.

### Publish

Publishes a text message to every member of a channel.

```csharp
void Publish(string aText, string aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Payload delivered to every subscriber of the channel. |
| `aChannel` | `string` | Channel on which the message is published. Leave empty to address the default channel. |

**Remarks**

Sends a Presence publish message tagged with the caller's session id and member info. Every client currently subscribed to the channel receives it through OnPublishMsg. If the server cannot deliver it (for example because the channel does not exist or the sender is not allowed to publish), OnErrorPublishMsg fires on this client instead.

### Subscribe

Joins the local member to the given channel.

```csharp
void Subscribe(string aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the channel to join. |

**Remarks**

Sends a new-channel-member request for the channel. When the server accepts it, every member already subscribed to the channel receives an OnNewChannelMember event with this client's member info, and every Publish on that channel is then delivered through OnPublishMsg.

### UnSubscribe

Removes the local member from the given channel.

```csharp
void UnSubscribe(string aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the channel to leave. |

**Remarks**

Sends a remove-channel-member request. After the server processes it the client no longer receives publications on the channel, and the remaining subscribers are notified through their OnRemoveChannelMember event.

### WriteData

Low-level raw write hook; disabled on the Presence client and kept only for API compatibility.

```csharp
void WriteData(string aText);
void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Raw text that would be written on the transport. Ignored by the Presence client. |

**Remarks**

Presence messages must carry a structured envelope (member, channel, method), so the Presence client intentionally overrides WriteData with an empty implementation to prevent raw payloads from being sent. Use Subscribe, UnSubscribe, Publish or Invite instead of writing text directly. The method is kept in the public API for polymorphism with TsgcWSProtocol_Client_Base descendants.

