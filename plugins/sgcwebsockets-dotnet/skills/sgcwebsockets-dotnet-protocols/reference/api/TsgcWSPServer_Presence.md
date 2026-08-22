# TsgcWSPServer_Presence

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool EncodeBase64 { get; set; }` | `bool` |
| `string Guid { get; set; }` | `string` |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcTCPComponent_Server Server { get; set; }` | [TsgcTCPComponent_Server](../types/TsgcTCPComponent_Server.md) |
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
| `OnNewChannel` | [TsgcWSPresenceServerNewChannelEvent](../types/TsgcWSPresenceServerNewChannelEvent.md) |
| `OnNewChannelMember` | [TsgcWSPresenceServerNewChannelMemberEvent](../types/TsgcWSPresenceServerNewChannelMemberEvent.md) |
| `OnNewMember` | [TsgcWSPresenceServerNewMemberEvent](../types/TsgcWSPresenceServerNewMemberEvent.md) |
| `OnPresenceError` | [TsgcWSPresenceServerPresenceErrorEvent](../types/TsgcWSPresenceServerPresenceErrorEvent.md) |
| `OnRawMessage` | [TsgcWSP_OnRawMessage](../types/TsgcWSP_OnRawMessage.md) |
| `OnRemoveChannelMember` | [TsgcWSPresenceServerRemoveChannelMemberEvent](../types/TsgcWSPresenceServerRemoveChannelMemberEvent.md) |
| `OnRemoveMember` | [TsgcWSPresenceServerRemoveMemberEvent](../types/TsgcWSPresenceServerRemoveMemberEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Broadcast(string aText, string aChannel)` | `void` |

