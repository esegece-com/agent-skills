# TsgcWSPClient_E2EE

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `TsgcE2EE_Client_Options E2EE_Options { get; set; }` | [TsgcE2EE_Client_Options](../types/TsgcE2EE_Client_Options.md) |
| `string Guid { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string Protocol { get; }` | `string` |
| `bool QueueMessages { get; set; }` | `bool` |
| `List<string> Subscriptions { get; set; }` | `List<string>` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnE2EEError` | [TsgcWSE2EEOnErrorEvent](../types/TsgcWSE2EEOnErrorEvent.md) |
| `OnE2EEGroupCreated` | [TsgcWSE2EEOnGroupCreated](../types/TsgcWSE2EEOnGroupCreated.md) |
| `OnE2EEGroupDeleted` | [TsgcWSE2EEOnGroupDeleted](../types/TsgcWSE2EEOnGroupDeleted.md) |
| `OnE2EEGroupJoin` | [TsgcWSE2EEOnGroupJoin](../types/TsgcWSE2EEOnGroupJoin.md) |
| `OnE2EEGroupLeave` | [TsgcWSE2EEOnGroupLeave](../types/TsgcWSE2EEOnGroupLeave.md) |
| `OnE2EEGroupMemberJoin` | [TsgcWSE2EEOnGroupMemberJoin](../types/TsgcWSE2EEOnGroupMemberJoin.md) |
| `OnE2EEGroupMemberLeave` | [TsgcWSE2EEOnGroupMemberLeave](../types/TsgcWSE2EEOnGroupMemberLeave.md) |
| `OnE2EEGroupMessageAck` | [TsgcWSE2EEOnGroupMessageAckEvent](../types/TsgcWSE2EEOnGroupMessageAckEvent.md) |
| `OnE2EEGroupMessageBinary` | [TsgcWSE2EEOnGroupMessageBinary](../types/TsgcWSE2EEOnGroupMessageBinary.md) |
| `OnE2EEGroupMessageText` | [TsgcWSE2EEOnGroupMessageText](../types/TsgcWSE2EEOnGroupMessageText.md) |
| `OnE2EEKeyChange` | [TsgcWSE2EEOnKeyChangeEvent](../types/TsgcWSE2EEOnKeyChangeEvent.md) |
| `OnE2EEMessageAck` | [TsgcWSE2EEOnMessageAckEvent](../types/TsgcWSE2EEOnMessageAckEvent.md) |
| `OnE2EEMessageBinary` | [TsgcWSE2EEOnMessageBinary](../types/TsgcWSE2EEOnMessageBinary.md) |
| `OnE2EEMessageText` | [TsgcWSE2EEOnMessageText](../types/TsgcWSE2EEOnMessageText.md) |
| `OnE2EEUserCreated` | [TsgcWSE2EEClientOnUserCreated](../types/TsgcWSE2EEClientOnUserCreated.md) |
| `OnE2EEUserDeleted` | [TsgcWSE2EEClientOnUserDeleted](../types/TsgcWSE2EEClientOnUserDeleted.md) |
| `OnE2EEVerifyPeerIdentity` | [TsgcWSE2EEOnVerifyPeerIdentityEvent](../types/TsgcWSE2EEOnVerifyPeerIdentityEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) |
| `OnUnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcE2EE_Group CreateGroup(string aGroup, int aTimeout)` | [TsgcE2EE_Group](../types/TsgcE2EE_Group.md) |
| `bool DeleteGroup(string aGroup, int aTimeout)` | `bool` |
| `void Dispose()` | `void` |
| `void EnterCS()` | `void` |
| `void GenerateIdentityKeyPair(out string aPrivateKeyPEM, out string aPublicKeyPEM)` | `void` |
| `bool JoinGroup(string aGroup, int aTimeout)` | `bool` |
| `void LeaveCS()` | `void` |
| `bool LeaveGroup(string aGroup, int aTimeout)` | `bool` |
| `void QueueClear()` | `void` |
| `string SendDirectMessage(string aTo, string aText)` | `string` |
| `string SendDirectMessage(string aTo, Stream aStream)` | `string` |
| `string SendDirectMessage(string aTo, byte[] aBytes)` | `string` |
| `string SendGroupMessage(string aGroup, string aText)` | `string` |
| `string SendGroupMessage(string aGroup, Stream aStream)` | `string` |
| `string SendGroupMessage(string aGroup, byte[] aBytes)` | `string` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void Subscribe(string aChannel, string aGuid)` | `void` |
| `void UnSubscribe(string aChannel, string aGuid)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

