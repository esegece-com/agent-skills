# TsgcWSPClient_E2EE

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

The E2EE client protocol component adds end-to-end encryption over a WebSocket connection, including encrypted direct messages and encrypted group messages.

The E2EE client protocol component adds end-to-end encryption over a WebSocket connection, including encrypted direct messages and encrypted group messages. Drop the component on a form, assign a TsgcWebSocketClient to the **Client** property, and configure the E2EE options before connecting. The implementation lives in the unit **sgcWebSocket_Protocol_E2EE_Client**.

### Configuration

To use the component:

- Set **Client** to a configured **TsgcWebSocketClient** instance.
- Assign a unique user identifier using **E2EE_Options.UserId**.
- Enable message acknowledgments with **E2EE_Options.Ack.RcvDirectMessage** and **E2EE_Options.Ack.RcvGroupMessage** when you want delivery state callbacks.
- Set **Client.Active := True** to open the WebSocket connection.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | WebSocket client component used as transport for the E2EE subprotocol. |
| `TsgcE2EE_Client_Options E2EE_Options { get; set; }` | [TsgcE2EE_Client_Options](../types/TsgcE2EE_Client_Options.md) | Client-side end-to-end encryption options: local UserId, key/algorithm settings and acknowledgment flags. |
| `string Guid { get; set; }` | `string` | Unique identifier assigned to this protocol instance. |
| `string LastError { get; }` | `string` | |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `string Protocol { get; }` | `string` | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `List<string> Subscriptions { get; set; }` | `List<string>` | |
| `string Version { get; }` | `string` | Read-only E2EE subprotocol version string. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fired when the underlying WebSocket connection is established. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fired when the underlying WebSocket connection is closed. |
| `OnE2EEError` | [TsgcWSE2EEOnErrorEvent](../types/TsgcWSE2EEOnErrorEvent.md) | Fired when the remote peer or the E2EE layer reports a protocol error. |
| `OnE2EEGroupCreated` | [TsgcWSE2EEOnGroupCreated](../types/TsgcWSE2EEOnGroupCreated.md) | Fired when a new encrypted group is created. |
| `OnE2EEGroupDeleted` | [TsgcWSE2EEOnGroupDeleted](../types/TsgcWSE2EEOnGroupDeleted.md) | Fired when an encrypted group is deleted. |
| `OnE2EEGroupJoin` | [TsgcWSE2EEOnGroupJoin](../types/TsgcWSE2EEOnGroupJoin.md) | Fired when the local user joins a group; reports the current member list. |
| `OnE2EEGroupLeave` | [TsgcWSE2EEOnGroupLeave](../types/TsgcWSE2EEOnGroupLeave.md) | Fired when the local user leaves a group. |
| `OnE2EEGroupMemberJoin` | [TsgcWSE2EEOnGroupMemberJoin](../types/TsgcWSE2EEOnGroupMemberJoin.md) | Fired when another user joins a group the local user belongs to. |
| `OnE2EEGroupMemberLeave` | [TsgcWSE2EEOnGroupMemberLeave](../types/TsgcWSE2EEOnGroupMemberLeave.md) | Fired when another user leaves a group the local user belongs to. |
| `OnE2EEGroupMessageAck` | [TsgcWSE2EEOnGroupMessageAckEvent](../types/TsgcWSE2EEOnGroupMessageAckEvent.md) | Fired when the server or a peer acknowledges a group message. |
| `OnE2EEGroupMessageBinary` | [TsgcWSE2EEOnGroupMessageBinary](../types/TsgcWSE2EEOnGroupMessageBinary.md) | Fired when a decrypted group binary message is received. |
| `OnE2EEGroupMessageText` | [TsgcWSE2EEOnGroupMessageText](../types/TsgcWSE2EEOnGroupMessageText.md) | Fired when a decrypted group text message is received. |
| `OnE2EEKeyChange` | [TsgcWSE2EEOnKeyChangeEvent](../types/TsgcWSE2EEOnKeyChangeEvent.md) | |
| `OnE2EEMessageAck` | [TsgcWSE2EEOnMessageAckEvent](../types/TsgcWSE2EEOnMessageAckEvent.md) | Fired when the server or peer acknowledges a direct message. |
| `OnE2EEMessageBinary` | [TsgcWSE2EEOnMessageBinary](../types/TsgcWSE2EEOnMessageBinary.md) | Fired when a decrypted direct binary message is received from another user. |
| `OnE2EEMessageText` | [TsgcWSE2EEOnMessageText](../types/TsgcWSE2EEOnMessageText.md) | Fired when a decrypted direct text message is received from another user. |
| `OnE2EEUserCreated` | [TsgcWSE2EEClientOnUserCreated](../types/TsgcWSE2EEClientOnUserCreated.md) | Fired when a user is registered in the E2EE user list. |
| `OnE2EEUserDeleted` | [TsgcWSE2EEClientOnUserDeleted](../types/TsgcWSE2EEClientOnUserDeleted.md) | Fired when a user is removed from the E2EE user list. |
| `OnE2EEVerifyPeerIdentity` | [TsgcWSE2EEOnVerifyPeerIdentityEvent](../types/TsgcWSE2EEOnVerifyPeerIdentityEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fired for transport-level errors on the underlying WebSocket connection. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fired when an unhandled exception is raised while processing E2EE traffic. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | |
| `OnUnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcE2EE_Group CreateGroup(string aGroup, int aTimeout)` | [TsgcE2EE_Group](../types/TsgcE2EE_Group.md) | Creates a new encrypted group on the server. |
| `bool DeleteGroup(string aGroup, int aTimeout)` | `bool` | Deletes an existing encrypted group. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void GenerateIdentityKeyPair(out string aPrivateKeyPEM, out string aPublicKeyPEM)` | `void` | |
| `bool JoinGroup(string aGroup, int aTimeout)` | `bool` | Joins an existing encrypted group to receive membership and key context. |
| `void LeaveCS()` | `void` | |
| `bool LeaveGroup(string aGroup, int aTimeout)` | `bool` | Leaves a group the local user is currently a member of. |
| `void QueueClear()` | `void` | |
| `string SendDirectMessage(string aTo, string aText)` | `string` | Sends an encrypted direct message (text, stream or bytes) to a remote user. |
| `string SendDirectMessage(string aTo, Stream aStream)` | `string` | Sends an encrypted direct message (text, stream or bytes) to a remote user. |
| `string SendDirectMessage(string aTo, byte[] aBytes)` | `string` | Sends an encrypted direct message (text, stream or bytes) to a remote user. |
| `string SendGroupMessage(string aGroup, string aText)` | `string` | Sends an encrypted message (text, stream or bytes) to all online members of a group. |
| `string SendGroupMessage(string aGroup, Stream aStream)` | `string` | Sends an encrypted message (text, stream or bytes) to all online members of a group. |
| `string SendGroupMessage(string aGroup, byte[] aBytes)` | `string` | Sends an encrypted message (text, stream or bytes) to all online members of a group. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Subscribe(string aChannel, string aGuid)` | `void` | Subscribes the client to a channel on the in-memory Broker. |
| `void UnSubscribe(string aChannel, string aGuid)` | `void` | Unsubscribes the client from a channel on the in-memory Broker. |
| `void WriteData(string aText)` | `void` | Sends raw text or a stream through the underlying WebSocket connection. |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` | Sends raw text or a stream through the underlying WebSocket connection. |

## Method details

### CreateGroup

Creates a new encrypted group on the server.

```csharp
TsgcE2EE_Group CreateGroup(string aGroup, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGroup` | `string` | Unique name of the group to create. Must not match an existing group. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the server acknowledgment (default 10000). |

**Returns:** The created group descriptor, or nil when the server did not acknowledge the operation within the timeout (`TsgcE2EE_Group`). (`TsgcE2EE_Group`)

**Remarks**

Asks the server to create a new encrypted group identified by `aGroup`. The caller becomes the owner of the group and is automatically considered a member, so there is no need to call **JoinGroup** immediately after a successful **CreateGroup**. The server confirms creation by firing **OnE2EEGroupCreated**.

### DeleteGroup

Deletes an existing encrypted group.

```csharp
bool DeleteGroup(string aGroup, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGroup` | `string` | Name of the group to delete. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the server acknowledgment (default 10000). |

**Returns:** True when the server confirmed the deletion within the timeout, False otherwise (`Boolean`). (`bool`)

**Remarks**

Requests the server to remove the specified group. Only the group owner is allowed to delete it; other members should call **LeaveGroup** instead. After success the server fires **OnE2EEGroupDeleted** on every client that was part of the group.

### JoinGroup

Joins an existing encrypted group to receive membership and key context.

```csharp
bool JoinGroup(string aGroup, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGroup` | `string` | Name of the group the local user wants to join. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the server acknowledgment (default 10000). |

**Returns:** True when the server accepted the join and delivered membership and key context within the timeout, False otherwise (`Boolean`). (`bool`)

**Remarks**

Joins an existing group. On success the client receives the current member list through **OnE2EEGroupJoin** and the group key material needed to encrypt and decrypt subsequent messages. If this component created the group, the join is implicit and calling **JoinGroup** again is not required.

### LeaveGroup

Leaves a group the local user is currently a member of.

```csharp
bool LeaveGroup(string aGroup, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGroup` | `string` | Name of the group the local user wants to leave. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the server acknowledgment (default 10000). |

**Returns:** True when the server confirmed the membership change within the timeout, False otherwise (`Boolean`). (`bool`)

**Remarks**

Removes the local user from the specified group. After a successful leave the client no longer receives group messages and the remaining members are notified through **OnE2EEGroupMemberLeave**, while the local side fires **OnE2EEGroupLeave**. The group itself is not deleted; use **DeleteGroup** for that.

### SendDirectMessage

Sends an encrypted direct message (text, stream or bytes) to a remote user.

```csharp
string SendDirectMessage(string aTo, string aText);
string SendDirectMessage(string aTo, Stream aStream);
string SendDirectMessage(string aTo, byte[] aBytes);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTo` | `string` | UserId of the destination peer as registered on the server. |
| `aText` | `string` | Plain text payload. Content is encrypted on this client before being sent. |
| `aStream` | `Stream` | Stream containing the binary payload. The entire stream content is read and encrypted; position is not preserved. |

**Returns:** Message identifier used to correlate the send with **OnE2EEMessageAck**. Empty when the message could not be queued (`string`). (`string`)

**Remarks**

Encrypts `aText` with the session key agreed with `aTo` and sends it over the underlying WebSocket. The remote peer receives the decrypted payload through **OnE2EEMessageText**. If **E2EE_Options.Ack.RcvDirectMessage** is enabled on the recipient, this side receives **OnE2EEMessageAck** with the returned identifier.

Same as the text overload, but sends binary content from a stream. The recipient receives the decrypted bytes through **OnE2EEMessageBinary**. Use this form when the payload is already available as a TStream (for example a file or a memory buffer).

### SendGroupMessage

Sends an encrypted message (text, stream or bytes) to all online members of a group.

```csharp
string SendGroupMessage(string aGroup, string aText);
string SendGroupMessage(string aGroup, Stream aStream);
string SendGroupMessage(string aGroup, byte[] aBytes);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGroup` | `string` | Name of the destination group. The local user must already be a member. |
| `aText` | `string` | Plain text payload. Content is encrypted before being sent. |
| `aStream` | `Stream` | Stream containing the binary payload. The entire stream content is read and encrypted. |

**Returns:** Message identifier used to correlate the send with **OnE2EEGroupMessageAck**. Empty when the message could not be queued (`string`). (`string`)

**Remarks**

Encrypts `aText` with the group key and asks the server to relay the encrypted payload to every online member of `aGroup`. Each recipient receives the decrypted text through **OnE2EEGroupMessageText**. When acknowledgments are enabled, the sender receives **OnE2EEGroupMessageAck** per recipient.

Same as the text overload, but the payload is taken from a TStream and delivered to members as binary data through **OnE2EEGroupMessageBinary**. Suitable for files or arbitrary binary buffers.

### Subscribe

Subscribes the client to a channel on the in-memory Broker.

```csharp
void Subscribe(string aChannel, string aGuid);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the channel to subscribe to. |
| `aGuid` | `string` | Optional subscription identifier. Leave empty to let the broker assign one. |

**Remarks**

Registers this client with the in-memory Broker for the given channel. This is an sgc PubSub feature and is orthogonal to E2EE direct and group messaging; use it only when a Broker is assigned and you want to receive Publish/Broadcast traffic over the same connection. Messages routed through the broker are not end-to-end encrypted by this subprotocol.

### UnSubscribe

Unsubscribes the client from a channel on the in-memory Broker.

```csharp
void UnSubscribe(string aChannel, string aGuid);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the channel to unsubscribe from. |
| `aGuid` | `string` | Optional subscription identifier previously used with **Subscribe**. Leave empty to cancel the default subscription. |

**Remarks**

Cancels a previous **Subscribe** call on the in-memory Broker. Applies only to the sgc PubSub layer exposed through the Broker property; it has no effect on E2EE group membership (use **LeaveGroup** to stop receiving encrypted group messages).

### WriteData

Sends raw text or a stream through the underlying WebSocket connection.

```csharp
void WriteData(string aText);
void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Raw text payload to write to the WebSocket. |
| `aStream` | `Stream` | Stream whose contents are written to the WebSocket. |
| `aSize` | `int` | Number of bytes to send. Use 0 to send the entire stream. |
| `aStreaming` | `TwsStreaming` | Framing mode used for the transfer (`stmNone` for a single binary frame). |

**Remarks**

Low-level escape hatch that writes `aText` verbatim through the underlying WebSocket connection. The payload is **not** encrypted by the E2EE layer and is not wrapped in the direct/group message envelope. Use this method only to extend the protocol or to interact with server-side custom frames; for normal messaging call **SendDirectMessage** or **SendGroupMessage**.

Binary variant of **WriteData**. Sends the stream content as raw WebSocket frames without applying E2EE encryption or the direct/group envelope. Intended for custom extensions and interoperability with server-side handlers that consume raw frames; prefer the encrypted Send* methods for normal E2EE messaging.

