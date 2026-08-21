# TsgcWSPClient_Presence

unit: sgcWebSocket_Protocols
Edition: Professional

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Presence: TsgcWSPresenceMember_Options` | [TsgcWSPresenceMember_Options](../types/TsgcWSPresenceMember_Options.md) | `__property TsgcWSPresenceMember_Options * Presence;` |
| `Acknowledgment` |  | `__property Acknowledgment;` |
| `EncodeBase64: Boolean` | `Boolean` | `__property bool EncodeBase64;` |
| `Client` |  | `__property Client;` |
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
| `OnSession: TsgcWSPresenceSessionEvent` | [TsgcWSPresenceSessionEvent](../types/TsgcWSPresenceSessionEvent.md) | `__property TsgcWSPresenceSessionEvent OnSession;` |
| `OnNewMember: TsgcWSPresenceNewMemberEvent` | [TsgcWSPresenceNewMemberEvent](../types/TsgcWSPresenceNewMemberEvent.md) | `__property TsgcWSPresenceNewMemberEvent OnNewMember;` |
| `OnRemoveMember: TsgcWSPresenceRemoveMemberEvent` | [TsgcWSPresenceRemoveMemberEvent](../types/TsgcWSPresenceRemoveMemberEvent.md) | `__property TsgcWSPresenceRemoveMemberEvent OnRemoveMember;` |
| `OnNewChannelMember: TsgcWSPresenceNewMemberChannelEvent` | [TsgcWSPresenceNewMemberChannelEvent](../types/TsgcWSPresenceNewMemberChannelEvent.md) | `__property TsgcWSPresenceNewMemberChannelEvent OnNewChannelMember;` |
| `OnRemoveChannelMember: TsgcWSPresenceRemoveMemberChannelEvent` | [TsgcWSPresenceRemoveMemberChannelEvent](../types/TsgcWSPresenceRemoveMemberChannelEvent.md) | `__property TsgcWSPresenceRemoveMemberChannelEvent OnRemoveChannelMember;` |
| `OnPublishMsg: TsgcWSPresencePublishMsgEvent` | [TsgcWSPresencePublishMsgEvent](../types/TsgcWSPresencePublishMsgEvent.md) | `__property TsgcWSPresencePublishMsgEvent OnPublishMsg;` |
| `OnGetMembers: TsgcWSPresenceGetMembersEvent` | [TsgcWSPresenceGetMembersEvent](../types/TsgcWSPresenceGetMembersEvent.md) | `__property TsgcWSPresenceGetMembersEvent OnGetMembers;` |
| `OnErrorMemberChannel: TsgcWSPresenceMemberChannelErrorEvent` | [TsgcWSPresenceMemberChannelErrorEvent](../types/TsgcWSPresenceMemberChannelErrorEvent.md) | `__property TsgcWSPresenceMemberChannelErrorEvent OnErrorMemberChannel;` |
| `OnErrorPublishMsg: TsgcWSPresencePublishMsgErrorEvent` | [TsgcWSPresencePublishMsgErrorEvent](../types/TsgcWSPresencePublishMsgErrorEvent.md) | `__property TsgcWSPresencePublishMsgErrorEvent OnErrorPublishMsg;` |
| `OnChannelInvitation: TsgcWSPresenceChannelInvitationEvent` | [TsgcWSPresenceChannelInvitationEvent](../types/TsgcWSPresenceChannelInvitationEvent.md) | `__property TsgcWSPresenceChannelInvitationEvent OnChannelInvitation;` |
| `OnChannelInvitationResponse: TsgcWSPresenceChannelResultEvent` | [TsgcWSPresenceChannelResultEvent](../types/TsgcWSPresenceChannelResultEvent.md) | `__property TsgcWSPresenceChannelResultEvent OnChannelInvitationResponse;` |

## Methods

Delphi

```pascal
procedure WriteData(const aText: String);
procedure Subscribe(const aChannel: String);
procedure UnSubscribe(const aChannel: String);
procedure Invite(const aChannel, aMemberID: String);
procedure GetMembers;
procedure Publish(const aText: String; const aChannel: String = '');
```

C++Builder

```cpp
void __fastcall WriteData(const UnicodeString aText);
void __fastcall Subscribe(const UnicodeString aChannel);
void __fastcall UnSubscribe(const UnicodeString aChannel);
void __fastcall Invite(const UnicodeString aChannel, const UnicodeString aMemberID);
void __fastcall GetMembers();
void __fastcall Publish(const UnicodeString aText, const UnicodeString aChannel = '');
```

