# TsgcWSPClient_Presence

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSPresenceAcknowledgment_Options Acknowledgment { get; set; }` | [TsgcWSPresenceAcknowledgment_Options](../types/TsgcWSPresenceAcknowledgment_Options.md) |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `bool EncodeBase64 { get; set; }` | `bool` |
| `string Guid { get; set; }` | `string` |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcWSPresence_Options Presence { get; set; }` | [TsgcWSPresence_Options](../types/TsgcWSPresence_Options.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnPresenceChannelInvitation` | [TsgcWSPresenceChannelInvitationEvent](../types/TsgcWSPresenceChannelInvitationEvent.md) |
| `OnPresenceChannelInvitationResponse` | [TsgcWSPresenceChannelInvitationResponseEvent](../types/TsgcWSPresenceChannelInvitationResponseEvent.md) |
| `OnPresenceError` | [TsgcWSPresenceErrorEvent](../types/TsgcWSPresenceErrorEvent.md) |
| `OnPresenceGetMembers` | [TsgcWSPresenceGetMembersEvent](../types/TsgcWSPresenceGetMembersEvent.md) |
| `OnPresenceNewChannelMember` | [TsgcWSPresenceChannelMemberEvent](../types/TsgcWSPresenceChannelMemberEvent.md) |
| `OnPresenceNewMember` | [TsgcWSPresenceMemberEvent](../types/TsgcWSPresenceMemberEvent.md) |
| `OnPresencePublishMsg` | [TsgcWSPresencePublishMsgEvent](../types/TsgcWSPresencePublishMsgEvent.md) |
| `OnPresenceRemoveChannelMember` | [TsgcWSPresenceChannelMemberEvent](../types/TsgcWSPresenceChannelMemberEvent.md) |
| `OnPresenceRemoveMember` | [TsgcWSPresenceMemberEvent](../types/TsgcWSPresenceMemberEvent.md) |
| `OnPresenceSession` | [TsgcWSPresenceSessionEvent](../types/TsgcWSPresenceSessionEvent.md) |
| `OnRawMessage` | [TsgcWSP_OnRawMessage](../types/TsgcWSP_OnRawMessage.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void GetMembers(string aChannel)` | `void` |
| `void Invite(string aChannel, string aMemberID)` | `void` |
| `void Publish(string aText, string aChannel)` | `void` |
| `void Subscribe(string aChannel)` | `void` |
| `void UnSubscribe(string aChannel)` | `void` |

