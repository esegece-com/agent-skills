# TsgcWSPClient_E2EE

unit: sgcWebSocket_Protocols
Edition: Enterprise

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
function SendGroupMessage(const aGroup, aText: string): string;
function CreateGroup(const aGroup: string; aTimeout: Integer = 10000) : TsgcE2EE_Group;
function DeleteGroup(const aGroup: string; aTimeout: Integer = 10000): Boolean;
function JoinGroup(const aGroup: string; aTimeout: Integer = 10000) : Boolean;
function LeaveGroup(const aGroup: string; aTimeout: Integer = 10000): Boolean;
procedure Subscribe(const aChannel: String; const aGuid: String = '');
procedure UnSubscribe(const aChannel: String; const aGuid: String = '');
procedure WriteData(const aText: String);
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
procedure QueueClear;
```

C++Builder

```cpp
UnicodeString __fastcall SendDirectMessage(const UnicodeString aTo, const UnicodeString aText);
UnicodeString __fastcall SendGroupMessage(const UnicodeString aGroup, const UnicodeString aText);
TsgcE2EE_Group * __fastcall CreateGroup(const UnicodeString aGroup, int aTimeout = 10000);
bool __fastcall DeleteGroup(const UnicodeString aGroup, int aTimeout = 10000);
bool __fastcall JoinGroup(const UnicodeString aGroup, int aTimeout = 10000);
bool __fastcall LeaveGroup(const UnicodeString aGroup, int aTimeout = 10000);
void __fastcall Subscribe(const UnicodeString aChannel, const UnicodeString aGuid = '');
void __fastcall UnSubscribe(const UnicodeString aChannel, const UnicodeString aGuid = '');
void __fastcall WriteData(const UnicodeString aText);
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

