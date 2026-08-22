# TsgcWSPClient_E2EE

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `TsgcWSE2EEClient_Options E2EEOptions { get; set; }` | [TsgcWSE2EEClient_Options](../types/TsgcWSE2EEClient_Options.md) |
| `TsgcWSE2EEClient_Options E2EE_Options { get; set; }` | [TsgcWSE2EEClient_Options](../types/TsgcWSE2EEClient_Options.md) |
| `string Guid { get; set; }` | `string` |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnE2EEError` | [TsgcWSE2EEErrorEvent](../types/TsgcWSE2EEErrorEvent.md) |
| `OnE2EEGroupCreated` | [TsgcWSE2EEGroupCreatedEvent](../types/TsgcWSE2EEGroupCreatedEvent.md) |
| `OnE2EEGroupDeleted` | [TsgcWSE2EEGroupDeletedEvent](../types/TsgcWSE2EEGroupDeletedEvent.md) |
| `OnE2EEGroupJoin` | [TsgcWSE2EEGroupJoinEvent](../types/TsgcWSE2EEGroupJoinEvent.md) |
| `OnE2EEGroupLeave` | [TsgcWSE2EEGroupLeaveEvent](../types/TsgcWSE2EEGroupLeaveEvent.md) |
| `OnE2EEGroupMemberJoin` | [TsgcWSE2EEGroupMemberEvent](../types/TsgcWSE2EEGroupMemberEvent.md) |
| `OnE2EEGroupMemberLeave` | [TsgcWSE2EEGroupMemberEvent](../types/TsgcWSE2EEGroupMemberEvent.md) |
| `OnE2EEGroupMessageAck` | [TsgcWSE2EEGroupMessageAckEvent](../types/TsgcWSE2EEGroupMessageAckEvent.md) |
| `OnE2EEGroupMessageBinary` | [TsgcWSE2EEGroupMessageBinaryEvent](../types/TsgcWSE2EEGroupMessageBinaryEvent.md) |
| `OnE2EEGroupMessageText` | [TsgcWSE2EEGroupMessageTextEvent](../types/TsgcWSE2EEGroupMessageTextEvent.md) |
| `OnE2EEKeyChange` | [TsgcWSE2EEKeyChangeEvent](../types/TsgcWSE2EEKeyChangeEvent.md) |
| `OnE2EEMessageAck` | [TsgcWSE2EEMessageAckEvent](../types/TsgcWSE2EEMessageAckEvent.md) |
| `OnE2EEMessageBinary` | [TsgcWSE2EEMessageBinaryEvent](../types/TsgcWSE2EEMessageBinaryEvent.md) |
| `OnE2EEMessageText` | [TsgcWSE2EEMessageTextEvent](../types/TsgcWSE2EEMessageTextEvent.md) |
| `OnE2EEUserCreated` | [TsgcWSE2EEUserCreatedEvent](../types/TsgcWSE2EEUserCreatedEvent.md) |
| `OnE2EEUserDeleted` | [TsgcWSE2EEUserDeletedEvent](../types/TsgcWSE2EEUserDeletedEvent.md) |
| `OnE2EEVerifyPeerIdentity` | [TsgcWSE2EEVerifyPeerIdentityEvent](../types/TsgcWSE2EEVerifyPeerIdentityEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnRawMessage` | [TsgcWSP_OnRawMessage](../types/TsgcWSP_OnRawMessage.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void CreateGroup(string aGroup, int aTimeout)` | `void` |
| `void DeleteGroup(string aGroup, int aTimeout)` | `void` |
| `void GenerateIdentityKeyPair(string aPrivateKeyPEM, string aPublicKeyPEM)` | `void` |
| `void JoinGroup(string aGroup, int aTimeout)` | `void` |
| `void LeaveGroup(string aGroup, int aTimeout)` | `void` |
| `void SendDirectMessage(string aTo, string aText)` | `void` |
| `void SendDirectMessage_Bytes(string aTo, byte[] aBytes)` | `void` |
| `void SendDirectMessage_Text(string aTo, string aText)` | `void` |
| `void SendGroupMessage(string aGroup, string aText)` | `void` |
| `void SendGroupMessage_Bytes(string aGroup, byte[] aBytes)` | `void` |
| `void SendGroupMessage_Text(string aGroup, string aText)` | `void` |

