# TsgcWSPServer_Presence

unit: sgcWebSocket_Protocols
Edition: Professional

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Acknowledgment` |  | `__property Acknowledgment;` | Configures server-side message acknowledgement and retry behavior. |
| `EncodeBase64: Boolean` | `Boolean` | `__property bool EncodeBase64;` | If True, string values are base64-encoded before being placed into JSON frames. |
| `Server` |  | `__property Server;` | WebSocket server component hosting the Presence subprotocol. |
| `Broker` |  | `__property Broker;` | Optional TsgcWSPServer_Broker that lets several server-side subprotocols share a single WebSocket server instead of each subprotocol owning its own Server. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Unique identifier assigned to this Presence protocol instance. |
| `Version` |  | `__property Version;` | Read-only version of the sgcWebSockets library. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect` |  | `__property OnConnect;` | Fired when a client completes the WebSocket handshake for the Presence protocol. |
| `OnDisconnect` |  | `__property OnDisconnect;` | Fired when a client disconnects from the Presence protocol. |
| `OnError` |  | `__property OnError;` | Fired when a transport-level error is reported for a connection. |
| `OnRawMessage` |  | `__property OnRawMessage;` | Fired for every raw frame received before the Presence protocol parses it. |
| `OnException` |  | `__property OnException;` | Fired when an unhandled exception is caught while processing a Presence message. |
| `OnBeforeNewMember: TsgcWSPresenceBeforeNewMember` | [TsgcWSPresenceBeforeNewMember](../types/TsgcWSPresenceBeforeNewMember.md) | `__property TsgcWSPresenceBeforeNewMember * OnBeforeNewMember;` | Fired before a client joins as a Presence member; set Accept to False to reject. |
| `OnNewMember: TsgcWSPresenceNewMemberEvent` | [TsgcWSPresenceNewMemberEvent](../types/TsgcWSPresenceNewMemberEvent.md) | `__property TsgcWSPresenceNewMemberEvent OnNewMember;` | Fired after a new member has been accepted and added to the member list. |
| `OnRemoveMember: TsgcWSPresenceRemoveMemberEvent` | [TsgcWSPresenceRemoveMemberEvent](../types/TsgcWSPresenceRemoveMemberEvent.md) | `__property TsgcWSPresenceRemoveMemberEvent OnRemoveMember;` | Fired when a member disconnects or is removed from the Presence protocol. |
| `OnBeforeNewChannel: TsgcWSPresenceBeforeNewChannel` | [TsgcWSPresenceBeforeNewChannel](../types/TsgcWSPresenceBeforeNewChannel.md) | `__property TsgcWSPresenceBeforeNewChannel * OnBeforeNewChannel;` | Fired before a new channel is created; set Accept to False to reject it. |
| `OnNewChannel: TsgcWSPresenceNewChannel` | [TsgcWSPresenceNewChannel](../types/TsgcWSPresenceNewChannel.md) | `__property TsgcWSPresenceNewChannel * OnNewChannel;` | Fired after a new channel has been accepted and registered. |
| `OnBeforeNewChannelMember: TsgcWSPresenceBeforeNewMemberChannel` | [TsgcWSPresenceBeforeNewMemberChannel](../types/TsgcWSPresenceBeforeNewMemberChannel.md) | `__property TsgcWSPresenceBeforeNewMemberChannel * OnBeforeNewChannelMember;` | Fired before a member is added to an existing channel; set Accept to False to refuse. |
| `OnNewChannelMember: TsgcWSPresenceNewMemberChannelEvent` | [TsgcWSPresenceNewMemberChannelEvent](../types/TsgcWSPresenceNewMemberChannelEvent.md) | `__property TsgcWSPresenceNewMemberChannelEvent OnNewChannelMember;` | Fired after a member has successfully joined a channel. |
| `OnRemoveChannelMember: TsgcWSPresenceRemoveMemberChannelEvent` | [TsgcWSPresenceRemoveMemberChannelEvent](../types/TsgcWSPresenceRemoveMemberChannelEvent.md) | `__property TsgcWSPresenceRemoveMemberChannelEvent OnRemoveChannelMember;` | Fired when a member leaves a channel, whether by unsubscribing or disconnecting. |
| `OnBeforePublishMsg: TsgcWSPresenceBeforePublishMsgEvent` | [TsgcWSPresenceBeforePublishMsgEvent](../types/TsgcWSPresenceBeforePublishMsgEvent.md) | `__property TsgcWSPresenceBeforePublishMsgEvent OnBeforePublishMsg;` | Fired before a client-published message is relayed; set Accept to False to drop it. |
| `OnBeforeSendMembers: TsgcWSPresenceBeforeSendMembersEvent` | [TsgcWSPresenceBeforeSendMembersEvent](../types/TsgcWSPresenceBeforeSendMembersEvent.md) | `__property TsgcWSPresenceBeforeSendMembersEvent OnBeforeSendMembers;` | Fired before the channel member list is sent to a subscriber; set Accept to False to suppress it. |
| `OnErrorMemberChannel: TsgcWSPresenceMemberChannelErrorEvent` | [TsgcWSPresenceMemberChannelErrorEvent](../types/TsgcWSPresenceMemberChannelErrorEvent.md) | `__property TsgcWSPresenceMemberChannelErrorEvent OnErrorMemberChannel;` | Fired when a member- or channel-related operation is rejected. |
| `OnErrorPublishMsg: TsgcWSPresencePublishMsgErrorEvent` | [TsgcWSPresencePublishMsgErrorEvent](../types/TsgcWSPresencePublishMsgErrorEvent.md) | `__property TsgcWSPresencePublishMsgErrorEvent OnErrorPublishMsg;` | Fired when a publish request from a client is rejected. |

## Methods

Delphi

```pascal
procedure Broadcast(const aText: string; const aChannel: string = '');
function ClusterProtocolName: string;
procedure InjectClusterMessage(const aMsg: TsgcWSClusterMessage);
procedure SetCluster(const aCluster: TObject);
```

C++Builder

```cpp
void __fastcall Broadcast(const UnicodeString aText, const UnicodeString aChannel = '');
UnicodeString __fastcall ClusterProtocolName();
void __fastcall InjectClusterMessage(const TsgcWSClusterMessage * aMsg);
void __fastcall SetCluster(const TObject * aCluster);
```

| Methods | Description |
| --- | --- |
| `Broadcast` | Sends a message to all connected clients, or only to members of a given channel. |

