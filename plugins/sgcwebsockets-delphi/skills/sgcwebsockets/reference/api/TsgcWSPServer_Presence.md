# TsgcWSPServer_Presence

unit: sgcWebSocket_Protocols
Edition: Professional

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Acknowledgment` |  | `__property Acknowledgment;` |
| `EncodeBase64: Boolean` | `Boolean` | `__property bool EncodeBase64;` |
| `Server` |  | `__property Server;` |
| `Broker` |  | `__property Broker;` |
| `Guid: String` | `String` | `__property UnicodeString Guid;` |
| `Version` |  | `__property Version;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnConnect` |  | `__property OnConnect;` |
| `OnDisconnect` |  | `__property OnDisconnect;` |
| `OnError` |  | `__property OnError;` |
| `OnRawMessage` |  | `__property OnRawMessage;` |
| `OnException` |  | `__property OnException;` |
| `OnBeforeNewMember: TsgcWSPresenceBeforeNewMember` | [TsgcWSPresenceBeforeNewMember](../types/TsgcWSPresenceBeforeNewMember.md) | `__property TsgcWSPresenceBeforeNewMember * OnBeforeNewMember;` |
| `OnNewMember: TsgcWSPresenceNewMemberEvent` | [TsgcWSPresenceNewMemberEvent](../types/TsgcWSPresenceNewMemberEvent.md) | `__property TsgcWSPresenceNewMemberEvent OnNewMember;` |
| `OnRemoveMember: TsgcWSPresenceRemoveMemberEvent` | [TsgcWSPresenceRemoveMemberEvent](../types/TsgcWSPresenceRemoveMemberEvent.md) | `__property TsgcWSPresenceRemoveMemberEvent OnRemoveMember;` |
| `OnBeforeNewChannel: TsgcWSPresenceBeforeNewChannel` | [TsgcWSPresenceBeforeNewChannel](../types/TsgcWSPresenceBeforeNewChannel.md) | `__property TsgcWSPresenceBeforeNewChannel * OnBeforeNewChannel;` |
| `OnNewChannel: TsgcWSPresenceNewChannel` | [TsgcWSPresenceNewChannel](../types/TsgcWSPresenceNewChannel.md) | `__property TsgcWSPresenceNewChannel * OnNewChannel;` |
| `OnBeforeNewChannelMember: TsgcWSPresenceBeforeNewMemberChannel` | [TsgcWSPresenceBeforeNewMemberChannel](../types/TsgcWSPresenceBeforeNewMemberChannel.md) | `__property TsgcWSPresenceBeforeNewMemberChannel * OnBeforeNewChannelMember;` |
| `OnNewChannelMember: TsgcWSPresenceNewMemberChannelEvent` | [TsgcWSPresenceNewMemberChannelEvent](../types/TsgcWSPresenceNewMemberChannelEvent.md) | `__property TsgcWSPresenceNewMemberChannelEvent OnNewChannelMember;` |
| `OnRemoveChannelMember: TsgcWSPresenceRemoveMemberChannelEvent` | [TsgcWSPresenceRemoveMemberChannelEvent](../types/TsgcWSPresenceRemoveMemberChannelEvent.md) | `__property TsgcWSPresenceRemoveMemberChannelEvent OnRemoveChannelMember;` |
| `OnBeforePublishMsg: TsgcWSPresenceBeforePublishMsgEvent` | [TsgcWSPresenceBeforePublishMsgEvent](../types/TsgcWSPresenceBeforePublishMsgEvent.md) | `__property TsgcWSPresenceBeforePublishMsgEvent OnBeforePublishMsg;` |
| `OnBeforeSendMembers: TsgcWSPresenceBeforeSendMembersEvent` | [TsgcWSPresenceBeforeSendMembersEvent](../types/TsgcWSPresenceBeforeSendMembersEvent.md) | `__property TsgcWSPresenceBeforeSendMembersEvent OnBeforeSendMembers;` |
| `OnErrorMemberChannel: TsgcWSPresenceMemberChannelErrorEvent` | [TsgcWSPresenceMemberChannelErrorEvent](../types/TsgcWSPresenceMemberChannelErrorEvent.md) | `__property TsgcWSPresenceMemberChannelErrorEvent OnErrorMemberChannel;` |
| `OnErrorPublishMsg: TsgcWSPresencePublishMsgErrorEvent` | [TsgcWSPresencePublishMsgErrorEvent](../types/TsgcWSPresencePublishMsgErrorEvent.md) | `__property TsgcWSPresencePublishMsgErrorEvent OnErrorPublishMsg;` |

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

