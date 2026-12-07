# TsgcWSPClient_E2EE

unit: sgcWebSocket_Protocols
Edition: Enterprise

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `E2EE_Options: TsgcE2EE_Client_Options` | [TsgcE2EE_Client_Options](../types/TsgcE2EE_Client_Options.md) | `__property TsgcE2EE_Client_Options * E2EE_Options;` | Client-side end-to-end encryption options: local UserId, key/algorithm settings and acknowledgment flags. |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | `__property TsgcWSComponent_WSClient * Client;` | WebSocket client component used as transport for the E2EE subprotocol. |
| `Broker: TsgcWSProtocol_Broker_Client` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | `__property TsgcWSProtocol_Broker_Client * Broker;` | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Unique identifier assigned to this protocol instance. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only E2EE subprotocol version string. |
| `Subscriptions: TStringList` | `TStringList` | `__property TStringList * Subscriptions;` |  |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fired when the underlying WebSocket connection is established. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fired for transport-level errors on the underlying WebSocket connection. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fired when an unhandled exception is raised while processing E2EE traffic. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fired when the underlying WebSocket connection is closed. |
| `OnE2EEError: TsgcWSE2EEOnErrorEvent` | [TsgcWSE2EEOnErrorEvent](../types/TsgcWSE2EEOnErrorEvent.md) | `__property TsgcWSE2EEOnErrorEvent OnE2EEError;` | Fired when the remote peer or the E2EE layer reports a protocol error. |
| `OnE2EEMessageText: TsgcWSE2EEOnMessageText` | [TsgcWSE2EEOnMessageText](../types/TsgcWSE2EEOnMessageText.md) | `__property TsgcWSE2EEOnMessageText OnE2EEMessageText;` | Fired when a decrypted direct text message is received from another user. |
| `OnE2EEMessageBinary: TsgcWSE2EEOnMessageBinary` | [TsgcWSE2EEOnMessageBinary](../types/TsgcWSE2EEOnMessageBinary.md) | `__property TsgcWSE2EEOnMessageBinary OnE2EEMessageBinary;` | Fired when a decrypted direct binary message is received from another user. |
| `OnE2EEMessageAck: TsgcWSE2EEOnMessageAckEvent` | [TsgcWSE2EEOnMessageAckEvent](../types/TsgcWSE2EEOnMessageAckEvent.md) | `__property TsgcWSE2EEOnMessageAckEvent OnE2EEMessageAck;` | Fired when the server or peer acknowledges a direct message. |
| `OnE2EEUserCreated: TsgcWSE2EEClientOnUserCreated` | [TsgcWSE2EEClientOnUserCreated](../types/TsgcWSE2EEClientOnUserCreated.md) | `__property TsgcWSE2EEClientOnUserCreated OnE2EEUserCreated;` | Fired when a user is registered in the E2EE user list. |
| `OnE2EEUserDeleted: TsgcWSE2EEClientOnUserDeleted` | [TsgcWSE2EEClientOnUserDeleted](../types/TsgcWSE2EEClientOnUserDeleted.md) | `__property TsgcWSE2EEClientOnUserDeleted OnE2EEUserDeleted;` | Fired when a user is removed from the E2EE user list. |
| `OnE2EEGroupMessageText: TsgcWSE2EEOnGroupMessageText` | [TsgcWSE2EEOnGroupMessageText](../types/TsgcWSE2EEOnGroupMessageText.md) | `__property TsgcWSE2EEOnGroupMessageText OnE2EEGroupMessageText;` | Fired when a decrypted group text message is received. |
| `OnE2EEGroupMessageBinary: TsgcWSE2EEOnGroupMessageBinary` | [TsgcWSE2EEOnGroupMessageBinary](../types/TsgcWSE2EEOnGroupMessageBinary.md) | `__property TsgcWSE2EEOnGroupMessageBinary OnE2EEGroupMessageBinary;` | Fired when a decrypted group binary message is received. |
| `OnE2EEGroupMessageAck: TsgcWSE2EEOnGroupMessageAckEvent` | [TsgcWSE2EEOnGroupMessageAckEvent](../types/TsgcWSE2EEOnGroupMessageAckEvent.md) | `__property TsgcWSE2EEOnGroupMessageAckEvent OnE2EEGroupMessageAck;` | Fired when the server or a peer acknowledges a group message. |
| `OnE2EEGroupCreated: TsgcWSE2EEOnGroupCreated` | [TsgcWSE2EEOnGroupCreated](../types/TsgcWSE2EEOnGroupCreated.md) | `__property TsgcWSE2EEOnGroupCreated OnE2EEGroupCreated;` | Fired when a new encrypted group is created. |
| `OnE2EEGroupDeleted: TsgcWSE2EEOnGroupDeleted` | [TsgcWSE2EEOnGroupDeleted](../types/TsgcWSE2EEOnGroupDeleted.md) | `__property TsgcWSE2EEOnGroupDeleted OnE2EEGroupDeleted;` | Fired when an encrypted group is deleted. |
| `OnE2EEGroupJoin: TsgcWSE2EEOnGroupJoin` | [TsgcWSE2EEOnGroupJoin](../types/TsgcWSE2EEOnGroupJoin.md) | `__property TsgcWSE2EEOnGroupJoin OnE2EEGroupJoin;` | Fired when the local user joins a group; reports the current member list. |
| `OnE2EEGroupLeave: TsgcWSE2EEOnGroupLeave` | [TsgcWSE2EEOnGroupLeave](../types/TsgcWSE2EEOnGroupLeave.md) | `__property TsgcWSE2EEOnGroupLeave OnE2EEGroupLeave;` | Fired when the local user leaves a group. |
| `OnE2EEGroupMemberJoin: TsgcWSE2EEOnGroupMemberJoin` | [TsgcWSE2EEOnGroupMemberJoin](../types/TsgcWSE2EEOnGroupMemberJoin.md) | `__property TsgcWSE2EEOnGroupMemberJoin OnE2EEGroupMemberJoin;` | Fired when another user joins a group the local user belongs to. |
| `OnE2EEGroupMemberLeave: TsgcWSE2EEOnGroupMemberLeave` | [TsgcWSE2EEOnGroupMemberLeave](../types/TsgcWSE2EEOnGroupMemberLeave.md) | `__property TsgcWSE2EEOnGroupMemberLeave OnE2EEGroupMemberLeave;` | Fired when another user leaves a group the local user belongs to. |
| `OnE2EEVerifyPeerIdentity: TsgcWSE2EEOnVerifyPeerIdentityEvent` | [TsgcWSE2EEOnVerifyPeerIdentityEvent](../types/TsgcWSE2EEOnVerifyPeerIdentityEvent.md) | `__property TsgcWSE2EEOnVerifyPeerIdentityEvent OnE2EEVerifyPeerIdentity;` |  |
| `OnE2EEKeyChange: TsgcWSE2EEOnKeyChangeEvent` | [TsgcWSE2EEOnKeyChangeEvent](../types/TsgcWSE2EEOnKeyChangeEvent.md) | `__property TsgcWSE2EEOnKeyChangeEvent OnE2EEKeyChange;` |  |
| `OnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | `__property TsgcWSSubscriptionEvent OnSubscription;` |  |
| `OnUnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | `__property TsgcWSSubscriptionEvent OnUnSubscription;` |  |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` |  |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` |  |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` |  |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
function SendDirectMessage(const aTo, aText: string): string;
function SendDirectMessage(const aTo: string; const aStream: TStream): string;
function SendDirectMessage(const aTo: string; const aBytes: TBytes): string;
function SendGroupMessage(const aGroup, aText: string): string;
function SendGroupMessage(const aGroup: string; const aStream: TStream): string;
function SendGroupMessage(const aGroup: string; const aBytes: TBytes): string;
function CreateGroup(const aGroup: string; aTimeout: Integer = 10000): TsgcE2EE_Group;
function DeleteGroup(const aGroup: string; aTimeout: Integer = 10000): Boolean;
function JoinGroup(const aGroup: string; aTimeout: Integer = 10000): Boolean;
function LeaveGroup(const aGroup: string; aTimeout: Integer = 10000): Boolean;
procedure Subscribe(const aChannel: String; const aGuid: String = '');
procedure UnSubscribe(const aChannel: String; const aGuid: String = '');
procedure WriteData(const aText: String);
procedure WriteData(aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
procedure QueueClear;
```

C++Builder

```cpp
UnicodeString __fastcall SendDirectMessage(const UnicodeString aTo, const UnicodeString aText);
UnicodeString __fastcall SendDirectMessage(const UnicodeString aTo, TStream * const aStream);
UnicodeString __fastcall SendDirectMessage(const UnicodeString aTo, const System::DynamicArray<System::Byte> aBytes);
UnicodeString __fastcall SendGroupMessage(const UnicodeString aGroup, const UnicodeString aText);
UnicodeString __fastcall SendGroupMessage(const UnicodeString aGroup, TStream * const aStream);
UnicodeString __fastcall SendGroupMessage(const UnicodeString aGroup, const System::DynamicArray<System::Byte> aBytes);
TsgcE2EE_Group * __fastcall CreateGroup(const UnicodeString aGroup, int aTimeout = 10000);
bool __fastcall DeleteGroup(const UnicodeString aGroup, int aTimeout = 10000);
bool __fastcall JoinGroup(const UnicodeString aGroup, int aTimeout = 10000);
bool __fastcall LeaveGroup(const UnicodeString aGroup, int aTimeout = 10000);
void __fastcall Subscribe(const UnicodeString aChannel, const UnicodeString aGuid = '');
void __fastcall UnSubscribe(const UnicodeString aChannel, const UnicodeString aGuid = '');
void __fastcall WriteData(const UnicodeString aText);
void __fastcall WriteData(TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `SendDirectMessage` | Sends an encrypted direct message (text, stream or bytes) to a remote user. |
| `SendGroupMessage` | Sends an encrypted message (text, stream or bytes) to all online members of a group. |
| `CreateGroup` | Creates a new encrypted group on the server. |
| `DeleteGroup` | Deletes an existing encrypted group. |
| `JoinGroup` | Joins an existing encrypted group to receive membership and key context. |
| `LeaveGroup` | Leaves a group the local user is currently a member of. |
| `Subscribe` | Subscribes the client to a channel on the in-memory Broker. |
| `UnSubscribe` | Unsubscribes the client from a channel on the in-memory Broker. |
| `WriteData` | Sends raw text or a stream through the underlying WebSocket connection. |

## Method details

### SendDirectMessage

Sends an encrypted direct message (text, stream or bytes) to a remote user.

```pascal
function SendDirectMessage(const aTo, aText: string): string;
function SendDirectMessage(const aTo: string; const aStream: TStream): string;
function SendDirectMessage(const aTo: string; const aBytes: TBytes): string;
```

```cpp
UnicodeString __fastcall SendDirectMessage(const UnicodeString aTo, const UnicodeString aText);
UnicodeString __fastcall SendDirectMessage(const UnicodeString aTo, TStream * const aStream);
UnicodeString __fastcall SendDirectMessage(const UnicodeString aTo, const System::DynamicArray<System::Byte> aBytes);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTo` | `const string` | UserId of the destination peer as registered on the server. |
| `aText` | `const string` | Plain text payload. Content is encrypted on this client before being sent. |
| `aStream` | `const TStream` | Stream containing the binary payload. The entire stream content is read and encrypted; position is not preserved. |

**Returns:** Message identifier used to correlate the send with **OnE2EEMessageAck**. Empty when the message could not be queued (`string`).

**Remarks**

Encrypts `aText` with the session key agreed with `aTo` and sends it over the underlying WebSocket. The remote peer receives the decrypted payload through **OnE2EEMessageText**. If **E2EE_Options.Ack.RcvDirectMessage** is enabled on the recipient, this side receives **OnE2EEMessageAck** with the returned identifier.

Same as the text overload, but sends binary content from a stream. The recipient receives the decrypted bytes through **OnE2EEMessageBinary**. Use this form when the payload is already available as a TStream (for example a file or a memory buffer).

**Example**

```pascal
oE2EE.SendDirectMessage('CLIENT02', 'Hello direct');
```

```pascal
oStream := TFileStream.Create('photo.jpg', fmOpenRead);
try
  oE2EE.SendDirectMessage('CLIENT02', oStream);
finally
  oStream.Free;
end;
```

### SendGroupMessage

Sends an encrypted message (text, stream or bytes) to all online members of a group.

```pascal
function SendGroupMessage(const aGroup, aText: string): string;
function SendGroupMessage(const aGroup: string; const aStream: TStream): string;
function SendGroupMessage(const aGroup: string; const aBytes: TBytes): string;
```

```cpp
UnicodeString __fastcall SendGroupMessage(const UnicodeString aGroup, const UnicodeString aText);
UnicodeString __fastcall SendGroupMessage(const UnicodeString aGroup, TStream * const aStream);
UnicodeString __fastcall SendGroupMessage(const UnicodeString aGroup, const System::DynamicArray<System::Byte> aBytes);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGroup` | `const string` | Name of the destination group. The local user must already be a member. |
| `aText` | `const string` | Plain text payload. Content is encrypted before being sent. |
| `aStream` | `const TStream` | Stream containing the binary payload. The entire stream content is read and encrypted. |

**Returns:** Message identifier used to correlate the send with **OnE2EEGroupMessageAck**. Empty when the message could not be queued (`string`).

**Remarks**

Encrypts `aText` with the group key and asks the server to relay the encrypted payload to every online member of `aGroup`. Each recipient receives the decrypted text through **OnE2EEGroupMessageText**. When acknowledgments are enabled, the sender receives **OnE2EEGroupMessageAck** per recipient.

Same as the text overload, but the payload is taken from a TStream and delivered to members as binary data through **OnE2EEGroupMessageBinary**. Suitable for files or arbitrary binary buffers.

**Example**

```pascal
oE2EE.SendGroupMessage('TEAM01', 'Build finished');
```

```pascal
oStream := TFileStream.Create('report.pdf', fmOpenRead);
try
  oE2EE.SendGroupMessage('TEAM01', oStream);
finally
  oStream.Free;
end;
```

### CreateGroup

Creates a new encrypted group on the server.

```pascal
function CreateGroup(const aGroup: string; aTimeout: Integer = 10000): TsgcE2EE_Group;
```

```cpp
TsgcE2EE_Group * __fastcall CreateGroup(const UnicodeString aGroup, int aTimeout = 10000);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGroup` | `const string` | Unique name of the group to create. Must not match an existing group. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the server acknowledgment (default 10000). |

**Returns:** The created group descriptor, or nil when the server did not acknowledge the operation within the timeout (`TsgcE2EE_Group`).

**Remarks**

Asks the server to create a new encrypted group identified by `aGroup`. The caller becomes the owner of the group and is automatically considered a member, so there is no need to call **JoinGroup** immediately after a successful **CreateGroup**. The server confirms creation by firing **OnE2EEGroupCreated**.

**Example**

```pascal
if Assigned(oE2EE.CreateGroup('TEAM01')) then
  oE2EE.SendGroupMessage('TEAM01', 'hello team');
```

### DeleteGroup

Deletes an existing encrypted group.

```pascal
function DeleteGroup(const aGroup: string; aTimeout: Integer = 10000): Boolean;
```

```cpp
bool __fastcall DeleteGroup(const UnicodeString aGroup, int aTimeout = 10000);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGroup` | `const string` | Name of the group to delete. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the server acknowledgment (default 10000). |

**Returns:** True when the server confirmed the deletion within the timeout, False otherwise (`Boolean`).

**Remarks**

Requests the server to remove the specified group. Only the group owner is allowed to delete it; other members should call **LeaveGroup** instead. After success the server fires **OnE2EEGroupDeleted** on every client that was part of the group.

**Example**

```pascal
if oE2EE.DeleteGroup('TEAM01') then
  ShowMessage('group removed');
```

### JoinGroup

Joins an existing encrypted group to receive membership and key context.

```pascal
function JoinGroup(const aGroup: string; aTimeout: Integer = 10000): Boolean;
```

```cpp
bool __fastcall JoinGroup(const UnicodeString aGroup, int aTimeout = 10000);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGroup` | `const string` | Name of the group the local user wants to join. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the server acknowledgment (default 10000). |

**Returns:** True when the server accepted the join and delivered membership and key context within the timeout, False otherwise (`Boolean`).

**Remarks**

Joins an existing group. On success the client receives the current member list through **OnE2EEGroupJoin** and the group key material needed to encrypt and decrypt subsequent messages. If this component created the group, the join is implicit and calling **JoinGroup** again is not required.

**Example**

```pascal
if oE2EE.JoinGroup('TEAM01') then
  oE2EE.SendGroupMessage('TEAM01', 'hello');
```

### LeaveGroup

Leaves a group the local user is currently a member of.

```pascal
function LeaveGroup(const aGroup: string; aTimeout: Integer = 10000): Boolean;
```

```cpp
bool __fastcall LeaveGroup(const UnicodeString aGroup, int aTimeout = 10000);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGroup` | `const string` | Name of the group the local user wants to leave. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the server acknowledgment (default 10000). |

**Returns:** True when the server confirmed the membership change within the timeout, False otherwise (`Boolean`).

**Remarks**

Removes the local user from the specified group. After a successful leave the client no longer receives group messages and the remaining members are notified through **OnE2EEGroupMemberLeave**, while the local side fires **OnE2EEGroupLeave**. The group itself is not deleted; use **DeleteGroup** for that.

**Example**

```pascal
oE2EE.LeaveGroup('TEAM01');
```

### Subscribe

Subscribes the client to a channel on the in-memory Broker.

```pascal
procedure Subscribe(const aChannel: String; const aGuid: String = '');
```

```cpp
void __fastcall Subscribe(const UnicodeString aChannel, const UnicodeString aGuid = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const String` | Name of the channel to subscribe to. |
| `aGuid` | `const String` | Optional subscription identifier. Leave empty to let the broker assign one. |

**Remarks**

Registers this client with the in-memory Broker for the given channel. This is an sgc PubSub feature and is orthogonal to E2EE direct and group messaging; use it only when a Broker is assigned and you want to receive Publish/Broadcast traffic over the same connection. Messages routed through the broker are not end-to-end encrypted by this subprotocol.

**Example**

```pascal
oE2EE.Subscribe('channel_news');
```

### UnSubscribe

Unsubscribes the client from a channel on the in-memory Broker.

```pascal
procedure UnSubscribe(const aChannel: String; const aGuid: String = '');
```

```cpp
void __fastcall UnSubscribe(const UnicodeString aChannel, const UnicodeString aGuid = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const String` | Name of the channel to unsubscribe from. |
| `aGuid` | `const String` | Optional subscription identifier previously used with **Subscribe**. Leave empty to cancel the default subscription. |

**Remarks**

Cancels a previous **Subscribe** call on the in-memory Broker. Applies only to the sgc PubSub layer exposed through the Broker property; it has no effect on E2EE group membership (use **LeaveGroup** to stop receiving encrypted group messages).

**Example**

```pascal
oE2EE.UnSubscribe('channel_news');
```

### WriteData

Sends raw text or a stream through the underlying WebSocket connection.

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
| `aText` | `const String` | Raw text payload to write to the WebSocket. |
| `aStream` | `TStream` | Stream whose contents are written to the WebSocket. |
| `aSize` | `Integer` | Number of bytes to send. Use 0 to send the entire stream. |
| `aStreaming` | `const TwsStreaming` | Framing mode used for the transfer (`stmNone` for a single binary frame). |

**Remarks**

Low-level escape hatch that writes `aText` verbatim through the underlying WebSocket connection. The payload is **not** encrypted by the E2EE layer and is not wrapped in the direct/group message envelope. Use this method only to extend the protocol or to interact with server-side custom frames; for normal messaging call **SendDirectMessage** or **SendGroupMessage**.

Binary variant of **WriteData**. Sends the stream content as raw WebSocket frames without applying E2EE encryption or the direct/group envelope. Intended for custom extensions and interoperability with server-side handlers that consume raw frames; prefer the encrypted Send* methods for normal E2EE messaging.

**Example**

```pascal
oE2EE.WriteData('custom-frame');
```

```pascal
oStream := TFileStream.Create('blob.bin', fmOpenRead);
try
  oE2EE.WriteData(oStream);
finally
  oStream.Free;
end;
```

