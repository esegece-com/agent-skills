# TsgcWSPClient_Presence

unit: sgcWebSocket_Protocols
Edition: Professional

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

This is the Client Presence Protocol Component.

This is the Client Presence Protocol Component. You need to drop this component in the form and select a TsgcWebSocketClient Component using Client Property.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Presence: TsgcWSPresenceMember_Options` | [TsgcWSPresenceMember_Options](../types/TsgcWSPresenceMember_Options.md) | `__property TsgcWSPresenceMember_Options * Presence;` | Local member identity (name and arbitrary info) published to the server on join. |
| `Acknowledgment: TsgcWSAckClient_Options` | [TsgcWSAckClient_Options](../types/TsgcWSAckClient_Options.md) | `__property TsgcWSAckClient_Options * Acknowledgment;` | Enables per-message acknowledgments for Presence traffic and configures retry behavior. |
| `EncodeBase64: Boolean` | `Boolean` | `__property bool EncodeBase64;` | Base64-encodes the message payload before sending to keep binary-safe transport. |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | `__property TsgcWSComponent_WSClient * Client;` | WebSocket client component used as transport for the Presence subprotocol. |
| `Broker: TsgcWSProtocol_Broker_Client` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | `__property TsgcWSProtocol_Broker_Client * Broker;` | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Unique identifier used to route messages to a specific Presence protocol instance. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only Presence subprotocol version string. |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires when the underlying WebSocket transport has connected to the server. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires after the WebSocket transport has been disconnected. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires when the transport reports a protocol-level error string. |
| `OnRawMessage: TsgcWSRawMessageEvent` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | `__property TsgcWSRawMessageEvent OnRawMessage;` | Fires for every incoming frame before Presence parsing; set Handled to skip default handling. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fires when an unhandled exception is raised while processing a Presence message. |
| `OnSession: TsgcWSPresenceSessionEvent` | [TsgcWSPresenceSessionEvent](../types/TsgcWSPresenceSessionEvent.md) | `__property TsgcWSPresenceSessionEvent OnSession;` | Fires when the server returns the session id assigned to this member. |
| `OnNewMember: TsgcWSPresenceNewMemberEvent` | [TsgcWSPresenceNewMemberEvent](../types/TsgcWSPresenceNewMemberEvent.md) | `__property TsgcWSPresenceNewMemberEvent OnNewMember;` | Fires when a new member joins the server. |
| `OnRemoveMember: TsgcWSPresenceRemoveMemberEvent` | [TsgcWSPresenceRemoveMemberEvent](../types/TsgcWSPresenceRemoveMemberEvent.md) | `__property TsgcWSPresenceRemoveMemberEvent OnRemoveMember;` | Fires when an existing member disconnects from the server. |
| `OnNewChannelMember: TsgcWSPresenceNewMemberChannelEvent` | [TsgcWSPresenceNewMemberChannelEvent](../types/TsgcWSPresenceNewMemberChannelEvent.md) | `__property TsgcWSPresenceNewMemberChannelEvent OnNewChannelMember;` | Fires when a member subscribes to a channel. |
| `OnRemoveChannelMember: TsgcWSPresenceRemoveMemberChannelEvent` | [TsgcWSPresenceRemoveMemberChannelEvent](../types/TsgcWSPresenceRemoveMemberChannelEvent.md) | `__property TsgcWSPresenceRemoveMemberChannelEvent OnRemoveChannelMember;` | Fires when a member unsubscribes from a channel. |
| `OnPublishMsg: TsgcWSPresencePublishMsgEvent` | [TsgcWSPresencePublishMsgEvent](../types/TsgcWSPresencePublishMsgEvent.md) | `__property TsgcWSPresencePublishMsgEvent OnPublishMsg;` | Fires when a Publish message is received on a channel. |
| `OnGetMembers: TsgcWSPresenceGetMembersEvent` | [TsgcWSPresenceGetMembersEvent](../types/TsgcWSPresenceGetMembersEvent.md) | `__property TsgcWSPresenceGetMembersEvent OnGetMembers;` | Fires with the list of members returned by a GetMembers request. |
| `OnErrorMemberChannel: TsgcWSPresenceMemberChannelErrorEvent` | [TsgcWSPresenceMemberChannelErrorEvent](../types/TsgcWSPresenceMemberChannelErrorEvent.md) | `__property TsgcWSPresenceMemberChannelErrorEvent OnErrorMemberChannel;` | Fires when a subscription or member-related operation fails on the server. |
| `OnErrorPublishMsg: TsgcWSPresencePublishMsgErrorEvent` | [TsgcWSPresencePublishMsgErrorEvent](../types/TsgcWSPresencePublishMsgErrorEvent.md) | `__property TsgcWSPresencePublishMsgErrorEvent OnErrorPublishMsg;` | Fires when the server rejects a publication with an error. |
| `OnChannelInvitation: TsgcWSPresenceChannelInvitationEvent` | [TsgcWSPresenceChannelInvitationEvent](../types/TsgcWSPresenceChannelInvitationEvent.md) | `__property TsgcWSPresenceChannelInvitationEvent OnChannelInvitation;` | Fires when this member is invited to a channel; set Accept to join. |
| `OnChannelInvitationResponse: TsgcWSPresenceChannelResultEvent` | [TsgcWSPresenceChannelResultEvent](../types/TsgcWSPresenceChannelResultEvent.md) | `__property TsgcWSPresenceChannelResultEvent OnChannelInvitationResponse;` | Fires on the inviter with the response returned by the invited member. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` |  |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` |  |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` |  |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure WriteData(const aText: String);
procedure Subscribe(const aChannel: String);
procedure UnSubscribe(const aChannel: String);
procedure Invite(const aChannel, aMemberID: String);
procedure GetMembers;
procedure GetMembers(const aChannel: String);
procedure Publish(const aText: String; const aChannel: String = '');
procedure WriteData(aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall WriteData(const UnicodeString aText);
void __fastcall Subscribe(const UnicodeString aChannel);
void __fastcall UnSubscribe(const UnicodeString aChannel);
void __fastcall Invite(const UnicodeString aChannel, const UnicodeString aMemberID);
void __fastcall GetMembers();
void __fastcall GetMembers(const UnicodeString aChannel);
void __fastcall Publish(const UnicodeString aText, const UnicodeString aChannel = '');
void __fastcall WriteData(TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `WriteData` | Low-level raw write hook; disabled on the Presence client and kept only for API compatibility. |
| `Subscribe` | Joins the local member to the given channel. |
| `UnSubscribe` | Removes the local member from the given channel. |
| `Invite` | Invites another member by id to join a channel. |
| `Publish` | Publishes a text message to every member of a channel. |

## Method details

### WriteData

Low-level raw write hook; disabled on the Presence client and kept only for API compatibility.

```pascal
procedure WriteData(const aText: String);
procedure WriteData(aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
```

```cpp
void __fastcall WriteData(const UnicodeString aText);
void __fastcall WriteData(TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const String` | Raw text that would be written on the transport. Ignored by the Presence client. |

**Remarks**

Presence messages must carry a structured envelope (member, channel, method), so the Presence client intentionally overrides WriteData with an empty implementation to prevent raw payloads from being sent. Use Subscribe, UnSubscribe, Publish or Invite instead of writing text directly. The method is kept in the public API for polymorphism with TsgcWSProtocol_Client_Base descendants.

**Example**

```pascal
// Do not call oPresence.WriteData directly; use Publish instead.
oPresence.Publish('hello everyone', 'chat');
```

### Subscribe

Joins the local member to the given channel.

```pascal
procedure Subscribe(const aChannel: String);
```

```cpp
void __fastcall Subscribe(const UnicodeString aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const String` | Name of the channel to join. |

**Remarks**

Sends a new-channel-member request for the channel. When the server accepts it, every member already subscribed to the channel receives an OnNewChannelMember event with this client's member info, and every Publish on that channel is then delivered through OnPublishMsg.

**Example**

```pascal
oPresence.Subscribe('chat');
```

### UnSubscribe

Removes the local member from the given channel.

```pascal
procedure UnSubscribe(const aChannel: String);
```

```cpp
void __fastcall UnSubscribe(const UnicodeString aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const String` | Name of the channel to leave. |

**Remarks**

Sends a remove-channel-member request. After the server processes it the client no longer receives publications on the channel, and the remaining subscribers are notified through their OnRemoveChannelMember event.

**Example**

```pascal
oPresence.UnSubscribe('chat');
```

### Invite

Invites another member by id to join a channel.

```pascal
procedure Invite(const aChannel, aMemberID: String);
```

```cpp
void __fastcall Invite(const UnicodeString aChannel, const UnicodeString aMemberID);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const String` | Name of the channel the invited member is asked to join. |
| `aMemberID` | `const String` | Session id of the target member (typically the Session value received through OnSession by the invitee). |

**Remarks**

Sends a channel invitation to the member identified by aMemberID. The remote client receives OnChannelInvitation; if it sets Accept to True it is automatically subscribed to the channel, otherwise an error is returned to the inviter. Either way the inviter is notified through OnChannelInvitationResponse.

**Example**

```pascal
oPresence.Invite('chat', 'remote-session-id');
```

### Publish

Publishes a text message to every member of a channel.

```pascal
procedure Publish(const aText: String; const aChannel: String = '');
```

```cpp
void __fastcall Publish(const UnicodeString aText, const UnicodeString aChannel = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const String` | Payload delivered to every subscriber of the channel. |
| `aChannel` | `const String` | Channel on which the message is published. Leave empty to address the default channel. |

**Remarks**

Sends a Presence publish message tagged with the caller's session id and member info. Every client currently subscribed to the channel receives it through OnPublishMsg. If the server cannot deliver it (for example because the channel does not exist or the sender is not allowed to publish), OnErrorPublishMsg fires on this client instead.

**Example**

```pascal
oPresence.Publish('hello everyone', 'chat');
```

