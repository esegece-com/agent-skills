# TsgcWSPClient_Dataset

unit: sgcWebSocket_Protocols
Edition: Professional

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

This is the Client Protocol Dataset Component.

This is the Client Protocol Dataset Component. You need to drop this component in the form and select a TsgcWebSocketClient Component using Client Property and select a Dataset Component using Dataset Property.

This component inherits from TsgcWSProtocol_Client_sgc all methods and properties.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | `__property TsgcWSComponent_WSClient * Client;` | WebSocket client component used as transport for the Dataset subprotocol. |
| `DataSet: TDataSet` | `TDataSet` | `__property TDataSet * DataSet;` | TDataSet instance that the component keeps in sync with the server. |
| `Broker: TsgcWSProtocol_Broker_Client` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | `__property TsgcWSProtocol_Broker_Client * Broker;` | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `AutoEscapeText: Boolean` | `Boolean` | `__property bool AutoEscapeText;` | Automatically escape/unescape reserved characters inside string field values. |
| `EncodeBase64: Boolean` | `Boolean` | `__property bool EncodeBase64;` | Encode string field values in Base64 before sending them over the wire. |
| `AutoSubscribe: Boolean` | `Boolean` | `__property bool AutoSubscribe;` | Subscribe automatically to the internal Dataset channels after connecting. |
| `NotifyUpdates: Boolean` | `Boolean` | `__property bool NotifyUpdates;` | Send a message to the server each time the local Dataset changes. |
| `ApplyUpdates: Boolean` | `Boolean` | `__property bool ApplyUpdates;` | Apply Dataset changes received from the server to the local Dataset. |
| `UpdateMode: TwsDatasetUpdateMode` | [TwsDatasetUpdateMode](../types/TwsDatasetUpdateMode.md) | `__property TwsDatasetUpdateMode UpdateMode;` | Selects which fields are sent on update: all, changed, or full refresh. |
| `QoS: TsgcWSQoS_Options` | [TsgcWSQoS_Options](../types/TsgcWSQoS_Options.md) | `__property TsgcWSQoS_Options * QoS;` | Quality of Service options (Level, Interval, Timeout) for acknowledged delivery. |
| `FormatSettings: TsgcWSDatasetFormatSettings` | [TsgcWSDatasetFormatSettings](../types/TsgcWSDatasetFormatSettings.md) | `__property TsgcWSDatasetFormatSettings * FormatSettings;` | Shared format settings used to serialize numeric and date/time fields. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Unique identifier used to route messages to a specific protocol instance. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only subprotocol version string. |
| `WSMessage: TsgcWSMessage` | [TsgcWSMessage](../types/TsgcWSMessage.md) | `__property TsgcWSMessage * WSMessage;` |  |
| `Subscriptions: TStringList` | `TStringList` | `__property TStringList * Subscriptions;` |  |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires after the WebSocket handshake completes and the Dataset subprotocol is initialized. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires when the connection is closed, reporting the close code. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` | Fires when a plain text message arrives on the sgc channel. |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` | Fires when a binary frame arrives; payload is delivered as a TMemoryStream. |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` | Fires for fragmented WebSocket frames, exposing OpCode and continuation flag. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires when the server or transport reports an error string. |
| `OnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | `__property TsgcWSSubscriptionEvent OnSubscription;` | Fires when the client has been subscribed to a channel. |
| `OnUnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | `__property TsgcWSSubscriptionEvent OnUnSubscription;` | Fires when the client has been unsubscribed from a channel. |
| `OnRawMessage: TsgcWSRawMessageEvent` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | `__property TsgcWSRawMessageEvent OnRawMessage;` | Fires before the component parses a message; set Handled to True to suppress default processing. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fires when an unhandled exception occurs on the connection. |
| `OnBeforeNewRecord: TsgcWSBeforeRecordEvent` | [TsgcWSBeforeRecordEvent](../types/TsgcWSBeforeRecordEvent.md) | `__property TsgcWSBeforeRecordEvent OnBeforeNewRecord;` | Fires before a new record received from the server is inserted in the local Dataset. |
| `OnBeforeUpdateRecord: TsgcWSBeforeRecordEvent` | [TsgcWSBeforeRecordEvent](../types/TsgcWSBeforeRecordEvent.md) | `__property TsgcWSBeforeRecordEvent OnBeforeUpdateRecord;` | Fires before an update received from the server is applied to the local Dataset. |
| `OnBeforeDeleteRecord: TsgcWSBeforeRecordEvent` | [TsgcWSBeforeRecordEvent](../types/TsgcWSBeforeRecordEvent.md) | `__property TsgcWSBeforeRecordEvent OnBeforeDeleteRecord;` | Fires before a delete received from the server is applied to the local Dataset. |
| `OnAfterNewRecord: TsgcWSAfterRecordEvent` | [TsgcWSAfterRecordEvent](../types/TsgcWSAfterRecordEvent.md) | `__property TsgcWSAfterRecordEvent OnAfterNewRecord;` | Fires after a new record received from the server has been inserted in the local Dataset. |
| `OnAfterUpdateRecord: TsgcWSAfterRecordEvent` | [TsgcWSAfterRecordEvent](../types/TsgcWSAfterRecordEvent.md) | `__property TsgcWSAfterRecordEvent OnAfterUpdateRecord;` | Fires after an update received from the server has been applied to the local Dataset. |
| `OnAfterDeleteRecord: TsgcWSAfterRecordEvent` | [TsgcWSAfterRecordEvent](../types/TsgcWSAfterRecordEvent.md) | `__property TsgcWSAfterRecordEvent OnAfterDeleteRecord;` | Fires after a delete received from the server has been applied to the local Dataset. |
| `OnBeforeDatasetUpdate: TsgcWSBeforeDatasetUpdateEvent` | [TsgcWSBeforeDatasetUpdateEvent](../types/TsgcWSBeforeDatasetUpdateEvent.md) | `__property TsgcWSBeforeDatasetUpdateEvent OnBeforeDatasetUpdate;` | Fires before any Dataset message from the server is applied locally; set Handled to skip it. |
| `OnBeforeSynchronize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeSynchronize;` | Fires when the server announces the start of a Synchronize batch. |
| `OnAfterSynchronize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterSynchronize;` | Fires when the server signals that the Synchronize batch has ended. |
| `OnMetaData: TsgcWSMetaDataEvent` | [TsgcWSMetaDataEvent](../types/TsgcWSMetaDataEvent.md) | `__property TsgcWSMetaDataEvent OnMetaData;` | Fires when the server answers a GetMetaData request with the Dataset field definitions. |
| `OnRPCResult: TsgcWSRPCResultEvent` | [TsgcWSRPCResultEvent](../types/TsgcWSRPCResultEvent.md) | `__property TsgcWSRPCResultEvent OnRPCResult;` | Fires when the server returns a successful RPC response. |
| `OnRPCError: TsgcWSRPCErrorEvent` | [TsgcWSRPCErrorEvent](../types/TsgcWSRPCErrorEvent.md) | `__property TsgcWSRPCErrorEvent OnRPCError;` | Fires when the server returns an error response to an RPC request. |
| `OnEvent: TsgcWSCustomEvent` | [TsgcWSCustomEvent](../types/TsgcWSCustomEvent.md) | `__property TsgcWSCustomEvent OnEvent;` | Fires when a message is received on a subscribed channel. |
| `OnAcknowledgment: TsgcWSAcknowledgment` | [TsgcWSAcknowledgment](../types/TsgcWSAcknowledgment.md) | `__property TsgcWSAcknowledgment OnAcknowledgment;` | Fires when the server acknowledges receipt of a QoS 1 or 2 message. |
| `OnSession: TsgcWSSessionEvent` | [TsgcWSSessionEvent](../types/TsgcWSSessionEvent.md) | `__property TsgcWSSessionEvent OnSession;` | Fires after a successful connection or GetSession request with the assigned session Guid. |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure Subscribe_all;
procedure UnSubscribe_all;
procedure Synchronize;
procedure GetMetaData;
procedure WriteData(const aText: String);
procedure Subscribe(const aChannel: String; const aGuid: String = '');
procedure Subscribe(const aChannel: String; aSinceOffset: Int64; const aGuid: String = '');
procedure UnSubscribe(const aChannel: String; const aGuid: String = '');
procedure UnSubscribeAll(const aGuid: String = '');
procedure Broadcast(const aText: String; const aChannel: String = ''; const aGuid: String = '');
procedure RPC(const aId, aMethod: string; const aParams: string = ''; const aGuid: String = ''; const aQueue: TwsQueue = queueLevel0);
procedure Notify(const aMethod: string; const aParams: string = ''; const aGuid: String = ''; const aQueue: TwsQueue = queueLevel0);
procedure Publish(const aText, aChannel: String; const aGuid: String = ''; const aQueue: TwsQueue = queueLevel0);
procedure GetSession;
procedure StartTransaction(const aChannel: string = '');
procedure Commit(const aChannel: string = '');
procedure RollBack(const aChannel: string = '');
function GetRPCMethodById(const aId: String): string;
function GetRPCParamsById(const aId: String): string;
function GetLastOffset(const aChannel: String): Int64;
procedure SetLastOffset(const aChannel: String; aOffset: Int64);
procedure ResetOffsets;
procedure WriteData(aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall Subscribe_all();
void __fastcall UnSubscribe_all();
void __fastcall Synchronize();
void __fastcall GetMetaData();
void __fastcall WriteData(const UnicodeString aText);
void __fastcall Subscribe(const UnicodeString aChannel, const UnicodeString aGuid = '');
void __fastcall Subscribe(const UnicodeString aChannel, long long aSinceOffset, const UnicodeString aGuid = '');
void __fastcall UnSubscribe(const UnicodeString aChannel, const UnicodeString aGuid = '');
void __fastcall UnSubscribeAll(const UnicodeString aGuid = '');
void __fastcall Broadcast(const UnicodeString aText, const UnicodeString aChannel = '', const UnicodeString aGuid = '');
void __fastcall RPC(const UnicodeString aId, const UnicodeString aMethod, const UnicodeString aParams = '', const UnicodeString aGuid = '', const TwsQueue aQueue = queueLevel0);
void __fastcall Notify(const UnicodeString aMethod, const UnicodeString aParams = '', const UnicodeString aGuid = '', const TwsQueue aQueue = queueLevel0);
void __fastcall Publish(const UnicodeString aText, const UnicodeString aChannel, const UnicodeString aGuid = '', const TwsQueue aQueue = queueLevel0);
void __fastcall GetSession();
void __fastcall StartTransaction(const UnicodeString aChannel = '');
void __fastcall Commit(const UnicodeString aChannel = '');
void __fastcall RollBack(const UnicodeString aChannel = '');
UnicodeString __fastcall GetRPCMethodById(const UnicodeString aId);
UnicodeString __fastcall GetRPCParamsById(const UnicodeString aId);
long long __fastcall GetLastOffset(const UnicodeString aChannel);
void __fastcall SetLastOffset(const UnicodeString aChannel, long long aOffset);
void __fastcall ResetOffsets();
void __fastcall WriteData(TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `Subscribe_all` | Subscribes to the three internal Dataset channels (new, update, delete). |
| `UnSubscribe_all` | Unsubscribes from the three internal Dataset channels (new, update, delete). |
| `Synchronize` | Requests the full Dataset content from the server to refresh the local copy. |
| `WriteData` | Sends a plain text message to the server using the sgc message envelope. |
| `Subscribe` | Subscribes the client to a custom channel. |
| `UnSubscribe` | Unsubscribes the client from a custom channel. |
| `UnSubscribeAll` | Unsubscribes the client from all active channel subscriptions. |
| `Broadcast` | Broadcasts a message to all connected clients, optionally filtered by channel. |
| `RPC` | Sends a remote procedure call request and awaits a Result or Error response. |
| `Notify` | Sends a one-way notification to the server that does not expect a response. |
| `Publish` | Publishes a message to all clients subscribed to a channel. |
| `StartTransaction` | Begins a new transaction; subsequent messages are queued until Commit or RollBack. |
| `Commit` | Commits the current transaction so the server processes all queued messages. |
| `RollBack` | Rolls back the current transaction and discards all queued messages on the server. |

## Method details

### Subscribe_all

Subscribes to the three internal Dataset channels (new, update, delete).

```pascal
procedure Subscribe_all;
```

```cpp
void __fastcall Subscribe_all();
```

**Remarks**

Shortcut that subscribes the client to the three internal channels used by the Dataset protocol (new-record, update-record, delete-record) so the component receives every Dataset change from the server. This is called automatically after connection when AutoSubscribe is True; call it explicitly if you disabled AutoSubscribe.

**Example**

```pascal
oProtocol.Subscribe_all;
```

### UnSubscribe_all

Unsubscribes from the three internal Dataset channels (new, update, delete).

```pascal
procedure UnSubscribe_all;
```

```cpp
void __fastcall UnSubscribe_all();
```

**Remarks**

Reverses Subscribe_all, removing the client from the three internal Dataset channels so it no longer receives Dataset changes from the server. Subscriptions to user-defined channels (created with Subscribe) are not affected.

**Example**

```pascal
oProtocol.UnSubscribe_all;
```

### Synchronize

Requests the full Dataset content from the server to refresh the local copy.

```pascal
procedure Synchronize;
```

```cpp
void __fastcall Synchronize();
```

**Remarks**

Sends a synchronize request to the server. The server answers with the entire current Dataset content: OnBeforeSynchronize fires first, then one Dataset new/update message per row is applied to the local DataSet, and finally OnAfterSynchronize fires. Use this after connecting or after a reconnect to bring a freshly opened local DataSet up to date.

**Example**

```pascal
oProtocol.Synchronize;
```

### WriteData

Sends a plain text message to the server using the sgc message envelope.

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
| `aText` | `const String` | Text payload to send to the server. |

**Remarks**

Wraps the payload in the sgc message envelope (method=message) and sends it to the server, which re-raises it through OnMessage on the server side. Unlike Publish and Broadcast, WriteData targets the server itself and does not involve subscribers.

**Example**

```pascal
oProtocol.WriteData('ping');
```

### Subscribe

Subscribes the client to a custom channel.

```pascal
procedure Subscribe(const aChannel: String; const aGuid: String = '');
procedure Subscribe(const aChannel: String; aSinceOffset: Int64; const aGuid: String = '');
```

```cpp
void __fastcall Subscribe(const UnicodeString aChannel, const UnicodeString aGuid = '');
void __fastcall Subscribe(const UnicodeString aChannel, long long aSinceOffset, const UnicodeString aGuid = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const String` | Name of the channel to subscribe to. |
| `aGuid` | `const String` | Optional Guid of the target server-side Dataset protocol instance. Leave empty to use the default. |

**Remarks**

Sends a subscribe request for the given channel. When the server confirms the subscription, the OnSubscription event fires. After subscribing, messages published to the channel are delivered through OnEvent. Use Subscribe_all for the internal new/update/delete Dataset channels.

**Example**

```pascal
oProtocol.Subscribe('news');
```

### UnSubscribe

Unsubscribes the client from a custom channel.

```pascal
procedure UnSubscribe(const aChannel: String; const aGuid: String = '');
```

```cpp
void __fastcall UnSubscribe(const UnicodeString aChannel, const UnicodeString aGuid = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const String` | Name of the channel to unsubscribe from. |
| `aGuid` | `const String` | Optional Guid of the target server-side Dataset protocol instance. Leave empty to use the default. |

**Remarks**

Removes the client from the given channel. When the server confirms the removal, the OnUnSubscription event fires and no further OnEvent messages are delivered for that channel.

**Example**

```pascal
oProtocol.UnSubscribe('news');
```

### UnSubscribeAll

Unsubscribes the client from all active channel subscriptions.

```pascal
procedure UnSubscribeAll(const aGuid: String = '');
```

```cpp
void __fastcall UnSubscribeAll(const UnicodeString aGuid = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGuid` | `const String` | Optional Guid of the target server-side Dataset protocol instance. Leave empty to use the default. |

**Remarks**

Removes the client from every channel it is currently subscribed to. OnUnSubscription fires once per channel as the server processes the removals.

**Example**

```pascal
oProtocol.UnSubscribeAll;
```

### Broadcast

Broadcasts a message to all connected clients, optionally filtered by channel.

```pascal
procedure Broadcast(const aText: String; const aChannel: String = ''; const aGuid: String = '');
```

```cpp
void __fastcall Broadcast(const UnicodeString aText, const UnicodeString aChannel = '', const UnicodeString aGuid = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const String` | Payload to broadcast. |
| `aChannel` | `const String` | Optional channel filter. When supplied, only clients subscribed to that channel receive the message. |
| `aGuid` | `const String` | Optional Guid of the target server-side Dataset protocol instance. Leave empty to use the default. |

**Remarks**

Unlike Publish (which targets subscribers of a channel), Broadcast is delivered to every connected client that matches the optional channel filter. Recipients receive the payload through their OnMessage event.

**Example**

```pascal
oProtocol.Broadcast('hello everyone');
oProtocol.Broadcast('channel update', 'news');
```

### RPC

Sends a remote procedure call request and awaits a Result or Error response.

```pascal
procedure RPC(const aId, aMethod: string; const aParams: string = ''; const aGuid: String = ''; const aQueue: TwsQueue = queueLevel0);
```

```cpp
void __fastcall RPC(const UnicodeString aId, const UnicodeString aMethod, const UnicodeString aParams = '', const UnicodeString aGuid = '', const TwsQueue aQueue = queueLevel0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aId` | `const string` | Unique call identifier used to correlate the response. Leave empty to let the component generate a new Guid. |
| `aMethod` | `const string` | Name of the remote method to invoke on the server. |
| `aParams` | `const string` | Optional parameter payload (typically a JSON string). |
| `aGuid` | `const String` | Optional Guid of the target server-side Dataset protocol instance. Leave empty to use the default. |
| `aQueue` | `const TwsQueue` | Queue level used when the server applies transactional queuing to the call. |

**Remarks**

The call is tracked locally in the RPC list; when the server responds, either OnRPCResult or OnRPCError fires with the matching Id and the entry is removed. Use GetRPCMethodById or GetRPCParamsById inside those handlers to retrieve the original request.

**Example**

```pascal
oProtocol.RPC('', 'getUsers', '{"page":1}');
```

### Notify

Sends a one-way notification to the server that does not expect a response.

```pascal
procedure Notify(const aMethod: string; const aParams: string = ''; const aGuid: String = ''; const aQueue: TwsQueue = queueLevel0);
```

```cpp
void __fastcall Notify(const UnicodeString aMethod, const UnicodeString aParams = '', const UnicodeString aGuid = '', const TwsQueue aQueue = queueLevel0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMethod` | `const string` | Name of the remote method to invoke on the server. |
| `aParams` | `const string` | Optional parameter payload (typically a JSON string). |
| `aGuid` | `const String` | Optional Guid of the target server-side Dataset protocol instance. Leave empty to use the default. |
| `aQueue` | `const TwsQueue` | Queue level used when the server applies transactional queuing to the notification. |

**Remarks**

Notify is a fire-and-forget variant of RPC: no Id is generated and neither OnRPCResult nor OnRPCError is raised. Use it when the client does not need to correlate a response with the call.

**Example**

```pascal
oProtocol.Notify('log', '{"text":"client started"}');
```

### Publish

Publishes a message to all clients subscribed to a channel.

```pascal
procedure Publish(const aText, aChannel: String; const aGuid: String = ''; const aQueue: TwsQueue = queueLevel0);
```

```cpp
void __fastcall Publish(const UnicodeString aText, const UnicodeString aChannel, const UnicodeString aGuid = '', const TwsQueue aQueue = queueLevel0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const String` | Payload to publish. |
| `aChannel` | `const String` | Channel the message is published on; only clients subscribed to this channel receive it. |
| `aGuid` | `const String` | Optional Guid of the target server-side Dataset protocol instance. Leave empty to use the default. |
| `aQueue` | `const TwsQueue` | Queue level used when the server applies transactional queuing to the publication. |

**Remarks**

Delivers the payload to every connected client subscribed to the channel through their OnEvent handler. When QoS is set to Level 1 or 2, the message is assigned an Id and the server acknowledges delivery through OnAcknowledgment.

**Example**

```pascal
oProtocol.Publish('breaking news', 'news');
```

### StartTransaction

Begins a new transaction; subsequent messages are queued until Commit or RollBack.

```pascal
procedure StartTransaction(const aChannel: string = '');
```

```cpp
void __fastcall StartTransaction(const UnicodeString aChannel = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Optional channel scope of the transaction. Leave empty to start a default transaction. |

**Remarks**

Opens a transaction on the server for this client. Messages sent afterwards are held in a queue and are only dispatched to subscribers when Commit is called, or discarded when RollBack is called.

**Example**

```pascal
oProtocol.StartTransaction;
oProtocol.Publish('msg1', 'news');
oProtocol.Publish('msg2', 'news');
oProtocol.Commit;
```

### Commit

Commits the current transaction so the server processes all queued messages.

```pascal
procedure Commit(const aChannel: string = '');
```

```cpp
void __fastcall Commit(const UnicodeString aChannel = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Optional channel scope of the transaction to commit. Leave empty to commit the default transaction. |

**Remarks**

Closes the transaction opened with StartTransaction and instructs the server to dispatch every message queued during the transaction. Pair every StartTransaction with either Commit or RollBack.

**Example**

```pascal
oProtocol.StartTransaction;
oProtocol.Publish('msg1', 'news');
oProtocol.Commit;
```

### RollBack

Rolls back the current transaction and discards all queued messages on the server.

```pascal
procedure RollBack(const aChannel: string = '');
```

```cpp
void __fastcall RollBack(const UnicodeString aChannel = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Optional channel scope of the transaction to roll back. Leave empty to roll back the default transaction. |

**Remarks**

Cancels the transaction started by StartTransaction. Messages that were sent between StartTransaction and RollBack are deleted server-side and are never delivered to subscribers.

**Example**

```pascal
oProtocol.StartTransaction;
oProtocol.Publish('draft', 'news');
oProtocol.RollBack;
```

