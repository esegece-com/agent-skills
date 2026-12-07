# TsgcWSPServer_Dataset

unit: sgcWebSocket_Protocols
Edition: Professional

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

This is the Server Protocol Dataset Component.

This is the Server Protocol Dataset Component. You need to drop this component in the form and select a TsgcWebSocketServer Component using Server Property and select a Dataset Component using Dataset Property.

This component inherits from TsgcWSProtocol_Server_sgc all methods and properties.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Server: TsgcWSComponent_Server` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | `__property TsgcWSComponent_Server * Server;` | WebSocket server component used as transport for the Dataset subprotocol. |
| `DataSet: TDataSet` | `TDataSet` | `__property TDataSet * DataSet;` | TDataSet instance whose rows the server publishes to connected clients. |
| `Broker: TsgcWSProtocol_Broker_Server` | [TsgcWSProtocol_Broker_Server](../types/TsgcWSProtocol_Broker_Server.md) | `__property TsgcWSProtocol_Broker_Server * Broker;` | Optional TsgcWSPServer_Broker that lets several server-side subprotocols share a single WebSocket server instead of each subprotocol owning its own Server. |
| `RPCAuthentication: TsgcWSAuthentication_Methods` | [TsgcWSAuthentication_Methods](../types/TsgcWSAuthentication_Methods.md) | `__property TsgcWSAuthentication_Methods * RPCAuthentication;` | Optional allow-list of RPC methods and matching users required to execute them. |
| `AutoEscapeText: Boolean` | `Boolean` | `__property bool AutoEscapeText;` | Escape special JSON characters in text fields before they are placed in the envelope. |
| `EncodeBase64: Boolean` | `Boolean` | `__property bool EncodeBase64;` | Encode string and blob field values as Base64 to protect non-ASCII or binary payloads. |
| `AutoSynchronize: Boolean` | `Boolean` | `__property bool AutoSynchronize;` | Send metadata and a full dataset snapshot automatically as soon as a client connects. |
| `NotifyUpdates: Boolean` | `Boolean` | `__property bool NotifyUpdates;` | Broadcast inserts and updates to connected clients whenever the server dataset posts a record. |
| `ApplyUpdates: Boolean` | `Boolean` | `__property bool ApplyUpdates;` | Apply client-originated insert, update and delete messages to the server dataset. |
| `UpdateMode: TwsDatasetUpdateMode` | [TwsDatasetUpdateMode](../types/TwsDatasetUpdateMode.md) | `__property TwsDatasetUpdateMode UpdateMode;` | Strategy used to match an incoming update against a row in the server dataset. |
| `FormatSettings: TsgcWSDatasetFormatSettings` | [TsgcWSDatasetFormatSettings](../types/TsgcWSDatasetFormatSettings.md) | `__property TsgcWSDatasetFormatSettings * FormatSettings;` | Date, time and numeric format settings used when serialising field values. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Unique identifier used to route messages to a specific server-side protocol instance. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only subprotocol version string. |
| `NotifyDeletes: Boolean` | `Boolean` | `__property bool NotifyDeletes;` |  |
| `History: TsgcWSHistoryOptions` | [TsgcWSHistoryOptions](../types/TsgcWSHistoryOptions.md) | `__property TsgcWSHistoryOptions * History;` |  |
| `QoS: TsgcWSQoS_Options` | [TsgcWSQoS_Options](../types/TsgcWSQoS_Options.md) | `__property TsgcWSQoS_Options * QoS;` |  |
| `Subscriptions: TsgcQueueListChannels` | [TsgcQueueListChannels](../types/TsgcQueueListChannels.md) | `__property TsgcQueueListChannels * Subscriptions;` |  |
| `UseMatchesMask: Boolean` | `Boolean` | `__property bool UseMatchesMask;` |  |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires after a client completes the WebSocket handshake for this subprotocol. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires when a client disconnects from the server. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` | Fires when a client sends a plain text message wrapped in the sgc envelope. |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` | Fires when a client sends a binary frame to the server. |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` | Fires for each fragment of a fragmented WebSocket message received from a client. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires when the subprotocol reports a protocol-level error string for a connection. |
| `OnBeforeSubscription: TsgcWSBeforeSubscriptionEvent` | [TsgcWSBeforeSubscriptionEvent](../types/TsgcWSBeforeSubscriptionEvent.md) | `__property TsgcWSBeforeSubscriptionEvent OnBeforeSubscription;` | Fires before a subscription is accepted; the handler can deny or authorise it. |
| `OnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | `__property TsgcWSSubscriptionEvent OnSubscription;` | Fires after a client successfully subscribes to a channel. |
| `OnUnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | `__property TsgcWSSubscriptionEvent OnUnSubscription;` | Fires after a client unsubscribes from a channel. |
| `OnRawMessage: TsgcWSRawMessageEvent` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | `__property TsgcWSRawMessageEvent OnRawMessage;` | Fires before a text message is decoded, allowing the handler to consume it. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fires when an unhandled exception is raised while processing a connection. |
| `OnBeforeNewRecord: TsgcWSBeforeRecordEvent` | [TsgcWSBeforeRecordEvent](../types/TsgcWSBeforeRecordEvent.md) | `__property TsgcWSBeforeRecordEvent OnBeforeNewRecord;` | Fires before the server applies a client-originated insert to the dataset. |
| `OnBeforeUpdateRecord: TsgcWSBeforeRecordEvent` | [TsgcWSBeforeRecordEvent](../types/TsgcWSBeforeRecordEvent.md) | `__property TsgcWSBeforeRecordEvent OnBeforeUpdateRecord;` | Fires before the server applies a client-originated update to the dataset. |
| `OnBeforeDeleteRecord: TsgcWSBeforeRecordEvent` | [TsgcWSBeforeRecordEvent](../types/TsgcWSBeforeRecordEvent.md) | `__property TsgcWSBeforeRecordEvent OnBeforeDeleteRecord;` | Fires before the server applies a client-originated delete to the dataset. |
| `OnAfterNewRecord: TsgcWSAfterRecordEvent` | [TsgcWSAfterRecordEvent](../types/TsgcWSAfterRecordEvent.md) | `__property TsgcWSAfterRecordEvent OnAfterNewRecord;` | Fires after the server successfully inserts a client-originated record. |
| `OnAfterUpdateRecord: TsgcWSAfterRecordEvent` | [TsgcWSAfterRecordEvent](../types/TsgcWSAfterRecordEvent.md) | `__property TsgcWSAfterRecordEvent OnAfterUpdateRecord;` | Fires after the server successfully updates a client-originated record. |
| `OnAfterDeleteRecord: TsgcWSAfterRecordEvent` | [TsgcWSAfterRecordEvent](../types/TsgcWSAfterRecordEvent.md) | `__property TsgcWSAfterRecordEvent OnAfterDeleteRecord;` | Fires after the server successfully deletes a client-originated record. |
| `OnBeforeDatasetUpdate: TsgcWSBeforeDatasetUpdateEvent` | [TsgcWSBeforeDatasetUpdateEvent](../types/TsgcWSBeforeDatasetUpdateEvent.md) | `__property TsgcWSBeforeDatasetUpdateEvent OnBeforeDatasetUpdate;` | Fires before any client-originated dataset change is applied, for global inspection. |
| `OnNotification: TsgcWSNotificationEvent` | [TsgcWSNotificationEvent](../types/TsgcWSNotificationEvent.md) | `__property TsgcWSNotificationEvent OnNotification;` | Fires when a client sends a JSON-RPC Notification (no Id, no reply expected). |
| `OnRPC: TsgcWSRPCEvent` | [TsgcWSRPCEvent](../types/TsgcWSRPCEvent.md) | `__property TsgcWSRPCEvent OnRPC;` | Fires when a client invokes a JSON-RPC method on this server. |
| `OnRPCAuthentication: TsgcWSRPCAuthenticationEvent` | [TsgcWSRPCAuthenticationEvent](../types/TsgcWSRPCAuthenticationEvent.md) | `__property TsgcWSRPCAuthenticationEvent OnRPCAuthentication;` | Fires when an RPC method is not on the allow-list, letting the handler authorise it. |
| `OnBeforePublish: TsgcWSBeforePublish` | [TsgcWSBeforePublish](../types/TsgcWSBeforePublish.md) | `__property TsgcWSBeforePublish OnBeforePublish;` | Fires before a client publication is broadcast; the handler can rewrite or deny it. |
| `OnAcknowledgment: TsgcWSAcknowledgment` | [TsgcWSAcknowledgment](../types/TsgcWSAcknowledgment.md) | `__property TsgcWSAcknowledgment OnAcknowledgment;` |  |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure MetaData(aConnection: TsgcWSConnection);
procedure Synchronize(aConnection: TsgcWSConnection);
procedure BroadcastRecord;
function WriteData(aGuid, aMessage: string): Boolean;
procedure Broadcast(aMessage: string; aChannel: string = ''; Exclude: String = ''; Include: String = '');
procedure Broadcast(aStream: TStream; aChannel: string = ''; Exclude: String = ''; Include: String = ''; aSize: Integer = 0; aStreaming: TwsStreaming = stmNone);
function ClearQueue(const aChannel: String): Boolean;
procedure Publish(const aMessage, aChannel: String; const aExclude: String = ''; const aInclude: String = ''; const aQueue: TwsQueue = queueLevel0);
procedure Publish(const aMessage, aChannel: String; const aQueue: TwsQueue);
procedure RPCResult(aID, aResult: String);
procedure RPCError(aID: String; aCode: Integer; aMessage: String; aData: String = '');
function ClusterProtocolName: string;
procedure InjectClusterMessage(const aMsg: TsgcWSClusterMessage);
procedure SetCluster(const aCluster: TObject);
procedure EnterCS;
procedure LeaveCS;
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall MetaData(TsgcWSConnection * aConnection);
void __fastcall Synchronize(TsgcWSConnection * aConnection);
void __fastcall BroadcastRecord();
bool __fastcall WriteData(UnicodeString aGuid, UnicodeString aMessage);
void __fastcall Broadcast(UnicodeString aMessage, UnicodeString aChannel = '', UnicodeString Exclude = '', UnicodeString Include = '');
void __fastcall Broadcast(TStream * aStream, UnicodeString aChannel = '', UnicodeString Exclude = '', UnicodeString Include = '', int aSize = 0, TwsStreaming aStreaming = stmNone);
bool __fastcall ClearQueue(const UnicodeString aChannel);
void __fastcall Publish(const UnicodeString aMessage, const UnicodeString aChannel, const UnicodeString aExclude = '', const UnicodeString aInclude = '', const TwsQueue aQueue = queueLevel0);
void __fastcall Publish(const UnicodeString aMessage, const UnicodeString aChannel, const TwsQueue aQueue);
void __fastcall RPCResult(UnicodeString aID, UnicodeString aResult);
void __fastcall RPCError(UnicodeString aID, int aCode, UnicodeString aMessage, UnicodeString aData = '');
UnicodeString __fastcall ClusterProtocolName();
void __fastcall InjectClusterMessage(TsgcWSClusterMessage * const aMsg);
void __fastcall SetCluster(TObject * const aCluster);
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall BeforeDestruction();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `MetaData` | Sends the current dataset field structure to the given client connection. |
| `Synchronize` | Sends every row of the server dataset to the given client connection. |
| `BroadcastRecord` | Broadcasts the current record of the server dataset to every connected client. |
| `WriteData` | Sends a message to the connection identified by its Guid using the sgc envelope. |
| `Broadcast` | Broadcasts a text or stream payload to all connected clients, optionally filtered by channel. |
| `ClearQueue` | Discards queued retained publications pending on a channel. |
| `Publish` | Publishes a message to every client subscribed to a channel. |
| `RPCResult` | Replies to a pending RPC request with a successful result. |
| `RPCError` | Replies to a pending RPC request with a JSON-RPC error object. |

## Method details

### MetaData

Sends the current dataset field structure to the given client connection.

```pascal
procedure MetaData(aConnection: TsgcWSConnection);
```

```cpp
void __fastcall MetaData(TsgcWSConnection * aConnection);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | Client connection that will receive the metadata frame; use the Connection passed by OnConnect or obtain it from Server.Connections. |

**Remarks**

Ships only the field definitions (names, types, sizes, keys) of the currently open DataSet so the client can create an in-memory dataset with a matching structure before any rows arrive. The method does nothing when `DataSet` is not active. Call it before Synchronize when you need to drive the handshake manually; AutoSynchronize calls it for you on every new connection.

**Example**

```pascal
oProtocol.MetaData(Connection);
```

### Synchronize

Sends every row of the server dataset to the given client connection.

```pascal
procedure Synchronize(aConnection: TsgcWSConnection);
```

```cpp
void __fastcall Synchronize(TsgcWSConnection * aConnection);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | Client connection that will receive the dataset snapshot; use the Connection passed by OnConnect or obtain it from Server.Connections. |

**Remarks**

Wraps the row traversal in a `synchronize.start`/`synchronize.end` pair so the client knows when the snapshot begins and ends, walks every record in the assigned DataSet from the first to the last and dispatches each one on the dataset update channel. Call this method when AutoSynchronize is False, or any time you need to re-send the full data set (for example after the client applies a local filter reset).

**Example**

```pascal
procedure TForm1.oProtocolConnect(Connection: TsgcWSConnection);
begin
  oProtocol.Synchronize(Connection);
end;
```

### BroadcastRecord

Broadcasts the current record of the server dataset to every connected client.

```pascal
procedure BroadcastRecord;
```

```cpp
void __fastcall BroadcastRecord();
```

**Remarks**

Serialises the record currently pointed at by the assigned DataSet and sends it on the dataset update channel so every subscribed client raises OnAfterUpdateRecord (or OnAfterNewRecord) and mirrors the change. Use this method to push a row manually when NotifyUpdates is False, or after computing values in memory without posting through the dataset events.

**Example**

```pascal
FDQuery1.Edit;
FDQuery1.FieldByName('Price').AsCurrency := 99.90;
FDQuery1.Post;
oProtocol.BroadcastRecord;
```

### WriteData

Sends a message to the connection identified by its Guid using the sgc envelope.

```pascal
function WriteData(aGuid, aMessage: string): Boolean;
```

```cpp
bool __fastcall WriteData(UnicodeString aGuid, UnicodeString aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGuid` | `string` | Connection Guid of the target client; pass a semicolon-separated list to reach several connections at once. |
| `aMessage` | `string` | Text payload wrapped in a method=message envelope and surfaced on the client through its OnMessage event. |

**Returns:** True when the underlying transport accepts the message, False when no matching connection is found or the send fails (`Boolean`)

**Remarks**

Unlike Publish and Broadcast, WriteData targets specific clients by Guid and bypasses the PubSub fan-out. The payload is wrapped in the sgc envelope (method=message) so recipients raise OnMessage, not OnBinary or OnEvent.

**Example**

```pascal
oProtocol.WriteData(aConnection.Guid, 'welcome');
```

### Broadcast

Broadcasts a text or stream payload to all connected clients, optionally filtered by channel.

```pascal
procedure Broadcast(aMessage: string; aChannel: string = ''; Exclude: String = ''; Include: String = '');
procedure Broadcast(aStream: TStream; aChannel: string = ''; Exclude: String = ''; Include: String = ''; aSize: Integer = 0; aStreaming: TwsStreaming = stmNone);
```

```cpp
void __fastcall Broadcast(UnicodeString aMessage, UnicodeString aChannel = '', UnicodeString Exclude = '', UnicodeString Include = '');
void __fastcall Broadcast(TStream * aStream, UnicodeString aChannel = '', UnicodeString Exclude = '', UnicodeString Include = '', int aSize = 0, TwsStreaming aStreaming = stmNone);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `string` | Text payload wrapped in the sgc envelope and delivered to recipients through OnMessage. |
| `aChannel` | `string` | Optional channel filter. When supplied, only clients subscribed to that channel receive the payload; leave empty to reach every connection. |
| `Exclude` | `String` | Semicolon-separated list of connection Guids that must not receive the broadcast. |
| `Include` | `String` | Semicolon-separated list of connection Guids that the broadcast is restricted to, overriding the channel filter. |
| `aStream` | `TStream` | Binary payload sent as-is on the WebSocket; recipients receive it through OnBinary. |
| `aSize` | `Integer` | Chunk size in bytes when the payload is fragmented; pass 0 to send the stream as a single frame. |
| `aStreaming` | `TwsStreaming` | Streaming strategy (`stmNone`, `stmFragmented`, `stmCustom`) used to chop the stream into frames. |

**Remarks**

Text overload. Sends a method=message envelope to the selected recipients, independent from the internal dataset update channel. Use it for side-band notifications (status, presence, custom signalling) that should reach peers without going through the dataset sync path.

Binary overload. Dispatches the stream directly to selected recipients without wrapping it in the sgc JSON envelope, so clients see a raw binary frame. Useful to push attachments, images or protobuf payloads alongside the dataset sync.

**Example**

```pascal
oProtocol.Broadcast('hello everyone');
oProtocol.Broadcast('channel update', 'news');
```

```pascal
oStream := TFileStream.Create('image.png', fmOpenRead);
try
  oProtocol.Broadcast(oStream, 'news');
finally
  oStream.Free;
end;
```

### ClearQueue

Discards queued retained publications pending on a channel.

```pascal
function ClearQueue(const aChannel: String): Boolean;
```

```cpp
bool __fastcall ClearQueue(const UnicodeString aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const String` | Name of the channel whose queued publications must be discarded. |

**Returns:** True when a queue was found for the channel and emptied, False when no queue exists for that channel (`Boolean`)

**Remarks**

When clients publish with QoS Level 1 or Level 2 the server keeps the latest (Level 1) or the full history (Level 2) of messages per channel so late subscribers can receive them on connect or on Subscribe. ClearQueue drops those retained messages for the given channel without affecting currently connected subscribers.

**Example**

```pascal
oProtocol.ClearQueue('news');
```

### Publish

Publishes a message to every client subscribed to a channel.

```pascal
procedure Publish(const aMessage, aChannel: String; const aExclude: String = ''; const aInclude: String = ''; const aQueue: TwsQueue = queueLevel0);
procedure Publish(const aMessage, aChannel: String; const aQueue: TwsQueue);
```

```cpp
void __fastcall Publish(const UnicodeString aMessage, const UnicodeString aChannel, const UnicodeString aExclude = '', const UnicodeString aInclude = '', const TwsQueue aQueue = queueLevel0);
void __fastcall Publish(const UnicodeString aMessage, const UnicodeString aChannel, const TwsQueue aQueue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `const String` | Payload to publish; delivered to subscribers through their OnEvent handler. |
| `aChannel` | `const String` | Channel the message is published on; wildcards such as `news*` fan out to every matching channel with active subscribers. |
| `aExclude` | `const String` | Semicolon-separated list of connection Guids to skip when fanning out. |
| `aInclude` | `const String` | Semicolon-separated list of connection Guids the publication is restricted to. |
| `aQueue` | `const TwsQueue` | Retention policy: `queueLevel0` (no retention), `queueLevel1` (keep last message per channel), or `queueLevel2` (queue every message) so subscribers that connect later receive them. |

**Remarks**

Full overload. Expands wildcard channels against current subscriptions, writes a retained copy into the server-side queue when `aQueue` is `queueLevel1` or `queueLevel2`, and then broadcasts the payload to all matching subscribers honouring the Exclude/Include filters. This is independent of the dataset sync channel, so it is the right choice for side-channel notifications and chat-style events.

Convenience overload that delegates to the full overload with empty Exclude and Include filters. Use this when you only need to select a retention level and want every matching subscriber to receive the message.

**Example**

```pascal
oProtocol.Publish('breaking news', 'news');
oProtocol.Publish('sticky banner', 'news', '', '', queueLevel1);
```

```pascal
oProtocol.Publish('tick', 'prices', queueLevel1);
```

### RPCResult

Replies to a pending RPC request with a successful result.

```pascal
procedure RPCResult(aID, aResult: String);
```

```cpp
void __fastcall RPCResult(UnicodeString aID, UnicodeString aResult);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aID` | `String` | Id of the RPC request originally received by OnRPC; used to route the reply back to the calling client. |
| `aResult` | `String` | Result payload placed in the JSON-RPC `result` field; can be a literal value or a JSON-encoded object/array. |

**Remarks**

Call from the OnRPC handler once the method has executed successfully. The server locates the pending connection by `aID`, clears it from the method-id tracker and sends a JSON-RPC 2.0 success reply which the client surfaces through its OnRPCResult event.

**Example**

```pascal
oProtocol.RPCResult(aID, '{"balance":1250}');
```

### RPCError

Replies to a pending RPC request with a JSON-RPC error object.

```pascal
procedure RPCError(aID: String; aCode: Integer; aMessage: String; aData: String = '');
```

```cpp
void __fastcall RPCError(UnicodeString aID, int aCode, UnicodeString aMessage, UnicodeString aData = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aID` | `String` | Id of the RPC request originally received by OnRPC; used to route the reply back to the calling client. |
| `aCode` | `Integer` | JSON-RPC error code (for example -32601 for Method not found or an application-defined negative code). |
| `aMessage` | `String` | Human-readable error message placed in the `error.message` field. |
| `aData` | `String` | Optional implementation-defined payload placed in the `error.data` field; leave empty to omit it. |

**Remarks**

Call from the OnRPC handler when the requested method cannot be fulfilled. The server looks up the connection that issued `aID`, removes the pending method tracker, and sends a JSON-RPC 2.0 error reply. The client surfaces it through its OnRPCError event.

**Example**

```pascal
oProtocol.RPCError(aID, -32602, 'Invalid params', 'missing "amount"');
```

