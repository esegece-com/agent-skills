# TsgcWSPServer_Presence

unit: sgcWebSocket_Protocols
Edition: Professional

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

This is the Server Presence Protocol Component.

This is the Server Presence Protocol Component. You need to drop this component in the form and select a TsgcWebSocketServer Component using Server Property.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Acknowledgment: TsgcWSAckServer_Options` | [TsgcWSAckServer_Options](../types/TsgcWSAckServer_Options.md) | `__property TsgcWSAckServer_Options * Acknowledgment;` | Configures server-side message acknowledgement and retry behavior. |
| `EncodeBase64: Boolean` | `Boolean` | `__property bool EncodeBase64;` | If True, string values are base64-encoded before being placed into JSON frames. |
| `Server: TsgcWSComponent_Server` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | `__property TsgcWSComponent_Server * Server;` | WebSocket server component hosting the Presence subprotocol. |
| `Broker: TsgcWSProtocol_Broker_Server` | [TsgcWSProtocol_Broker_Server](../types/TsgcWSProtocol_Broker_Server.md) | `__property TsgcWSProtocol_Broker_Server * Broker;` | Optional TsgcWSPServer_Broker that lets several server-side subprotocols share a single WebSocket server instead of each subprotocol owning its own Server. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Unique identifier assigned to this Presence protocol instance. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only version of the sgcWebSockets library. |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fired when a client completes the WebSocket handshake for the Presence protocol. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fired when a client disconnects from the Presence protocol. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fired when a transport-level error is reported for a connection. |
| `OnRawMessage: TsgcWSRawMessageEvent` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | `__property TsgcWSRawMessageEvent OnRawMessage;` | Fired for every raw frame received before the Presence protocol parses it. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fired when an unhandled exception is caught while processing a Presence message. |
| `OnBeforeNewMember: TsgcWSPresenceBeforeNewMember` | [TsgcWSPresenceBeforeNewMember](../types/TsgcWSPresenceBeforeNewMember.md) | `__property TsgcWSPresenceBeforeNewMember OnBeforeNewMember;` | Fired before a client joins as a Presence member; set Accept to False to reject. |
| `OnNewMember: TsgcWSPresenceNewMemberEvent` | [TsgcWSPresenceNewMemberEvent](../types/TsgcWSPresenceNewMemberEvent.md) | `__property TsgcWSPresenceNewMemberEvent OnNewMember;` | Fired after a new member has been accepted and added to the member list. |
| `OnRemoveMember: TsgcWSPresenceRemoveMemberEvent` | [TsgcWSPresenceRemoveMemberEvent](../types/TsgcWSPresenceRemoveMemberEvent.md) | `__property TsgcWSPresenceRemoveMemberEvent OnRemoveMember;` | Fired when a member disconnects or is removed from the Presence protocol. |
| `OnBeforeNewChannel: TsgcWSPresenceBeforeNewChannel` | [TsgcWSPresenceBeforeNewChannel](../types/TsgcWSPresenceBeforeNewChannel.md) | `__property TsgcWSPresenceBeforeNewChannel OnBeforeNewChannel;` | Fired before a new channel is created; set Accept to False to reject it. |
| `OnNewChannel: TsgcWSPresenceNewChannel` | [TsgcWSPresenceNewChannel](../types/TsgcWSPresenceNewChannel.md) | `__property TsgcWSPresenceNewChannel OnNewChannel;` | Fired after a new channel has been accepted and registered. |
| `OnBeforeNewChannelMember: TsgcWSPresenceBeforeNewMemberChannel` | [TsgcWSPresenceBeforeNewMemberChannel](../types/TsgcWSPresenceBeforeNewMemberChannel.md) | `__property TsgcWSPresenceBeforeNewMemberChannel OnBeforeNewChannelMember;` | Fired before a member is added to an existing channel; set Accept to False to refuse. |
| `OnNewChannelMember: TsgcWSPresenceNewMemberChannelEvent` | [TsgcWSPresenceNewMemberChannelEvent](../types/TsgcWSPresenceNewMemberChannelEvent.md) | `__property TsgcWSPresenceNewMemberChannelEvent OnNewChannelMember;` | Fired after a member has successfully joined a channel. |
| `OnRemoveChannelMember: TsgcWSPresenceRemoveMemberChannelEvent` | [TsgcWSPresenceRemoveMemberChannelEvent](../types/TsgcWSPresenceRemoveMemberChannelEvent.md) | `__property TsgcWSPresenceRemoveMemberChannelEvent OnRemoveChannelMember;` | Fired when a member leaves a channel, whether by unsubscribing or disconnecting. |
| `OnBeforePublishMsg: TsgcWSPresenceBeforePublishMsgEvent` | [TsgcWSPresenceBeforePublishMsgEvent](../types/TsgcWSPresenceBeforePublishMsgEvent.md) | `__property TsgcWSPresenceBeforePublishMsgEvent OnBeforePublishMsg;` | Fired before a client-published message is relayed; set Accept to False to drop it. |
| `OnBeforeSendMembers: TsgcWSPresenceBeforeSendMembersEvent` | [TsgcWSPresenceBeforeSendMembersEvent](../types/TsgcWSPresenceBeforeSendMembersEvent.md) | `__property TsgcWSPresenceBeforeSendMembersEvent OnBeforeSendMembers;` | Fired before the channel member list is sent to a subscriber; set Accept to False to suppress it. |
| `OnErrorMemberChannel: TsgcWSPresenceMemberChannelErrorEvent` | [TsgcWSPresenceMemberChannelErrorEvent](../types/TsgcWSPresenceMemberChannelErrorEvent.md) | `__property TsgcWSPresenceMemberChannelErrorEvent OnErrorMemberChannel;` | Fired when a member- or channel-related operation is rejected. |
| `OnErrorPublishMsg: TsgcWSPresencePublishMsgErrorEvent` | [TsgcWSPresencePublishMsgErrorEvent](../types/TsgcWSPresencePublishMsgErrorEvent.md) | `__property TsgcWSPresencePublishMsgErrorEvent OnErrorPublishMsg;` | Fired when a publish request from a client is rejected. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` |  |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` |  |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` |  |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure Broadcast(const aText: string; const aChannel: string = '');
function ClusterProtocolName: string;
procedure InjectClusterMessage(const aMsg: TsgcWSClusterMessage);
procedure SetCluster(const aCluster: TObject);
procedure EnterCS;
procedure LeaveCS;
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall Broadcast(const UnicodeString aText, const UnicodeString aChannel = '');
UnicodeString __fastcall ClusterProtocolName();
void __fastcall InjectClusterMessage(TsgcWSClusterMessage * const aMsg);
void __fastcall SetCluster(TObject * const aCluster);
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall BeforeDestruction();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `Broadcast` | Sends a message to all connected clients, or only to members of a given channel. |

## Method details

### Broadcast

Sends a message to all connected clients, or only to members of a given channel.

```pascal
procedure Broadcast(const aText: string; const aChannel: string = '');
```

```cpp
void __fastcall Broadcast(const UnicodeString aText, const UnicodeString aChannel = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const string` | The message text to broadcast. |
| `aChannel` | `const string` | Optional channel name. When empty (the default) the message is delivered to every client connected to the Presence protocol; when set, only members subscribed to that channel receive it. |

**Remarks**

Broadcast lets the server push a text message without going through any client Publish call. With an empty channel name the message is relayed to every client using the Presence protocol; passing a channel name restricts delivery to the members currently subscribed to that channel.

**Example**

```pascal
// send to every client connected to the Presence protocol
oPresenceServer.Broadcast('Server maintenance in 5 minutes');

// send only to members subscribed to the 'news' channel
oPresenceServer.Broadcast('Breaking news', 'news');
```

