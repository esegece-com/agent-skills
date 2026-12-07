# TsgcWSPServer_Dataset

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This is the Server Protocol Dataset Component.

This is the Server Protocol Dataset Component. You need to drop this component in the form and select a TsgcWebSocketServer Component using Server Property and select a Dataset Component using Dataset Property.

This component inherits from TsgcWSProtocol_Server_sgc all methods and properties.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool ApplyUpdates { get; set; }` | `bool` | Apply client-originated insert, update and delete messages to the server dataset. |
| `bool AutoEscapeText { get; set; }` | `bool` | Escape special JSON characters in text fields before they are placed in the envelope. |
| `bool AutoSynchronize { get; set; }` | `bool` | Send metadata and a full dataset snapshot automatically as soon as a client connects. |
| `TsgcWSProtocol_Broker_Server Broker { get; set; }` | [TsgcWSProtocol_Broker_Server](../types/TsgcWSProtocol_Broker_Server.md) | Optional TsgcWSPServer_Broker that lets several server-side subprotocols share a single WebSocket server instead of each subprotocol owning its own Server. |
| `string ClusterProtocolName { get; }` | `string` | |
| `DataTable DataSet { get; set; }` | `DataTable` | TDataSet instance whose rows the server publishes to connected clients. |
| `bool EncodeBase64 { get; set; }` | `bool` | Encode string and blob field values as Base64 to protect non-ASCII or binary payloads. |
| `TsgcWSDatasetFormatSettings FormatSettings { get; set; }` | [TsgcWSDatasetFormatSettings](../types/TsgcWSDatasetFormatSettings.md) | Date, time and numeric format settings used when serialising field values. |
| `string Guid { get; set; }` | `string` | Unique identifier used to route messages to a specific server-side protocol instance. |
| `TsgcWSHistoryOptions History { get; }` | `TsgcWSHistoryOptions` | |
| `string LastError { get; }` | `string` | |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `bool NotifyDeletes { get; set; }` | `bool` | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `bool NotifyUpdates { get; set; }` | `bool` | Broadcast inserts and updates to connected clients whenever the server dataset posts a record. |
| `string Protocol { get; }` | `string` | |
| `TsgcWSQoS_Options QoS { get; set; }` | [TsgcWSQoS_Options](../types/TsgcWSQoS_Options.md) | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcWSAuthentication_Methods RPCAuthentication { get; set; }` | [TsgcWSAuthentication_Methods](../types/TsgcWSAuthentication_Methods.md) | Optional allow-list of RPC methods and matching users required to execute them. |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | WebSocket server component used as transport for the Dataset subprotocol. |
| `TsgcQueueListChannels Subscriptions { get; set; }` | [TsgcQueueListChannels](../types/TsgcQueueListChannels.md) | |
| `TwsDatasetUpdateMode UpdateMode { get; set; }` | [TwsDatasetUpdateMode](../types/TwsDatasetUpdateMode.md) | Strategy used to match an incoming update against a row in the server dataset. |
| `bool UseMatchesMask { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only subprotocol version string. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAcknowledgment` | [TsgcWSAcknowledgment](../types/TsgcWSAcknowledgment.md) | |
| `OnAfterDeleteRecord` | [TsgcWSAfterRecordEvent](../types/TsgcWSAfterRecordEvent.md) | Fires after the server successfully deletes a client-originated record. |
| `OnAfterNewRecord` | [TsgcWSAfterRecordEvent](../types/TsgcWSAfterRecordEvent.md) | Fires after the server successfully inserts a client-originated record. |
| `OnAfterUpdateRecord` | [TsgcWSAfterRecordEvent](../types/TsgcWSAfterRecordEvent.md) | Fires after the server successfully updates a client-originated record. |
| `OnBeforeDatasetUpdate` | [TsgcWSBeforeDatasetUpdateEvent](../types/TsgcWSBeforeDatasetUpdateEvent.md) | Fires before any client-originated dataset change is applied, for global inspection. |
| `OnBeforeDeleteRecord` | [TsgcWSBeforeRecordEvent](../types/TsgcWSBeforeRecordEvent.md) | Fires before the server applies a client-originated delete to the dataset. |
| `OnBeforeNewRecord` | [TsgcWSBeforeRecordEvent](../types/TsgcWSBeforeRecordEvent.md) | Fires before the server applies a client-originated insert to the dataset. |
| `OnBeforePublish` | [TsgcWSBeforePublish](../types/TsgcWSBeforePublish.md) | Fires before a client publication is broadcast; the handler can rewrite or deny it. |
| `OnBeforeSubscription` | [TsgcWSBeforeSubscriptionEvent](../types/TsgcWSBeforeSubscriptionEvent.md) | Fires before a subscription is accepted; the handler can deny or authorise it. |
| `OnBeforeUpdateRecord` | [TsgcWSBeforeRecordEvent](../types/TsgcWSBeforeRecordEvent.md) | Fires before the server applies a client-originated update to the dataset. |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | Fires when a client sends a binary frame to the server. |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fires after a client completes the WebSocket handshake for this subprotocol. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fires when a client disconnects from the server. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fires when the subprotocol reports a protocol-level error string for a connection. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fires when an unhandled exception is raised while processing a connection. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | Fires for each fragment of a fragmented WebSocket message received from a client. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | Fires when a client sends a plain text message wrapped in the sgc envelope. |
| `OnNotification` | [TsgcWSNotificationEvent](../types/TsgcWSNotificationEvent.md) | Fires when a client sends a JSON-RPC Notification (no Id, no reply expected). |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnRPC` | [TsgcWSRPCEvent](../types/TsgcWSRPCEvent.md) | Fires when a client invokes a JSON-RPC method on this server. |
| `OnRPCAuthentication` | [TsgcWSRPCAuthenticationEvent](../types/TsgcWSRPCAuthenticationEvent.md) | Fires when an RPC method is not on the allow-list, letting the handler authorise it. |
| `OnRawMessage` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | Fires before a text message is decoded, allowing the handler to consume it. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | Fires after a client successfully subscribes to a channel. |
| `OnUnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | Fires after a client unsubscribes from a channel. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Broadcast(string aMessage, string aChannel, string Exclude, string Include)` | `void` | Broadcasts a text or stream payload to all connected clients, optionally filtered by channel. |
| `void Broadcast(Stream aStream, string aChannel, string Exclude, string Include, int aSize, TwsStreaming aStreaming)` | `void` | Broadcasts a text or stream payload to all connected clients, optionally filtered by channel. |
| `void BroadcastDelete()` | `void` | |
| `void BroadcastDelete(DataRow aRow)` | `void` | |
| `void BroadcastNew()` | `void` | |
| `void BroadcastNew(DataRow aRow)` | `void` | |
| `void BroadcastRecord()` | `void` | Broadcasts the current record of the server dataset to every connected client. |
| `void BroadcastRecord(DataRow aRow)` | `void` | Broadcasts the current record of the server dataset to every connected client. |
| `void BroadcastUpdate()` | `void` | |
| `void BroadcastUpdate(DataRow aRow)` | `void` | |
| `bool ClearQueue(string aChannel)` | `bool` | Discards queued retained publications pending on a channel. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void InjectClusterMessage(TsgcWSClusterMessage aMsg)` | `void` | |
| `void LeaveCS()` | `void` | |
| `void MetaData(TsgcWSConnection aConnection)` | `void` | Sends the current dataset field structure to the given client connection. |
| `void Publish(string aMessage, string aChannel, string aExclude, string aInclude, TwsQueue aQueue)` | `void` | Publishes a message to every client subscribed to a channel. |
| `void Publish(string aMessage, string aChannel, TwsQueue aQueue)` | `void` | Publishes a message to every client subscribed to a channel. |
| `void QueueClear()` | `void` | |
| `void RPCError(string aID, int aCode, string aMessage, string aData)` | `void` | Replies to a pending RPC request with a JSON-RPC error object. |
| `void RPCResult(string aID, string aResult)` | `void` | Replies to a pending RPC request with a successful result. |
| `void SetCluster(object aCluster)` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Synchronize(TsgcWSConnection aConnection)` | `void` | Sends every row of the server dataset to the given client connection. |
| `bool WriteData(string aGuid, string aMessage)` | `bool` | Sends a message to the connection identified by its Guid using the sgc envelope. |

## Method details

### Broadcast

Broadcasts a text or stream payload to all connected clients, optionally filtered by channel.

```csharp
void Broadcast(string aMessage, string aChannel, string Exclude, string Include);
void Broadcast(Stream aStream, string aChannel, string Exclude, string Include, int aSize, TwsStreaming aStreaming);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `string` | Text payload wrapped in the sgc envelope and delivered to recipients through OnMessage. |
| `aChannel` | `string` | Optional channel filter. When supplied, only clients subscribed to that channel receive the payload; leave empty to reach every connection. |
| `Exclude` | `string` | Semicolon-separated list of connection Guids that must not receive the broadcast. |
| `Include` | `string` | Semicolon-separated list of connection Guids that the broadcast is restricted to, overriding the channel filter. |
| `aStream` | `Stream` | Binary payload sent as-is on the WebSocket; recipients receive it through OnBinary. |
| `aSize` | `int` | Chunk size in bytes when the payload is fragmented; pass 0 to send the stream as a single frame. |
| `aStreaming` | `TwsStreaming` | Streaming strategy (`stmNone`, `stmFragmented`, `stmCustom`) used to chop the stream into frames. |

**Remarks**

Text overload. Sends a method=message envelope to the selected recipients, independent from the internal dataset update channel. Use it for side-band notifications (status, presence, custom signalling) that should reach peers without going through the dataset sync path.

Binary overload. Dispatches the stream directly to selected recipients without wrapping it in the sgc JSON envelope, so clients see a raw binary frame. Useful to push attachments, images or protobuf payloads alongside the dataset sync.

### BroadcastRecord

Broadcasts the current record of the server dataset to every connected client.

```csharp
void BroadcastRecord();
void BroadcastRecord(DataRow aRow);
```

**Remarks**

Serialises the record currently pointed at by the assigned DataSet and sends it on the dataset update channel so every subscribed client raises OnAfterUpdateRecord (or OnAfterNewRecord) and mirrors the change. Use this method to push a row manually when NotifyUpdates is False, or after computing values in memory without posting through the dataset events.

### ClearQueue

Discards queued retained publications pending on a channel.

```csharp
bool ClearQueue(string aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the channel whose queued publications must be discarded. |

**Returns:** True when a queue was found for the channel and emptied, False when no queue exists for that channel (`bool`)

**Remarks**

When clients publish with QoS Level 1 or Level 2 the server keeps the latest (Level 1) or the full history (Level 2) of messages per channel so late subscribers can receive them on connect or on Subscribe. ClearQueue drops those retained messages for the given channel without affecting currently connected subscribers.

### MetaData

Sends the current dataset field structure to the given client connection.

```csharp
void MetaData(TsgcWSConnection aConnection);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | Client connection that will receive the metadata frame; use the Connection passed by OnConnect or obtain it from Server.Connections. |

**Remarks**

Ships only the field definitions (names, types, sizes, keys) of the currently open DataSet so the client can create an in-memory dataset with a matching structure before any rows arrive. The method does nothing when `DataSet` is not active. Call it before Synchronize when you need to drive the handshake manually; AutoSynchronize calls it for you on every new connection.

### Publish

Publishes a message to every client subscribed to a channel.

```csharp
void Publish(string aMessage, string aChannel, string aExclude, string aInclude, TwsQueue aQueue);
void Publish(string aMessage, string aChannel, TwsQueue aQueue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `string` | Payload to publish; delivered to subscribers through their OnEvent handler. |
| `aChannel` | `string` | Channel the message is published on; wildcards such as `news*` fan out to every matching channel with active subscribers. |
| `aExclude` | `string` | Semicolon-separated list of connection Guids to skip when fanning out. |
| `aInclude` | `string` | Semicolon-separated list of connection Guids the publication is restricted to. |
| `aQueue` | `TwsQueue` | Retention policy: `queueLevel0` (no retention), `queueLevel1` (keep last message per channel), or `queueLevel2` (queue every message) so subscribers that connect later receive them. |

**Remarks**

Full overload. Expands wildcard channels against current subscriptions, writes a retained copy into the server-side queue when `aQueue` is `queueLevel1` or `queueLevel2`, and then broadcasts the payload to all matching subscribers honouring the Exclude/Include filters. This is independent of the dataset sync channel, so it is the right choice for side-channel notifications and chat-style events.

Convenience overload that delegates to the full overload with empty Exclude and Include filters. Use this when you only need to select a retention level and want every matching subscriber to receive the message.

### RPCError

Replies to a pending RPC request with a JSON-RPC error object.

```csharp
void RPCError(string aID, int aCode, string aMessage, string aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aID` | `string` | Id of the RPC request originally received by OnRPC; used to route the reply back to the calling client. |
| `aCode` | `int` | JSON-RPC error code (for example -32601 for Method not found or an application-defined negative code). |
| `aMessage` | `string` | Human-readable error message placed in the `error.message` field. |
| `aData` | `string` | Optional implementation-defined payload placed in the `error.data` field; leave empty to omit it. |

**Remarks**

Call from the OnRPC handler when the requested method cannot be fulfilled. The server looks up the connection that issued `aID`, removes the pending method tracker, and sends a JSON-RPC 2.0 error reply. The client surfaces it through its OnRPCError event.

### RPCResult

Replies to a pending RPC request with a successful result.

```csharp
void RPCResult(string aID, string aResult);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aID` | `string` | Id of the RPC request originally received by OnRPC; used to route the reply back to the calling client. |
| `aResult` | `string` | Result payload placed in the JSON-RPC `result` field; can be a literal value or a JSON-encoded object/array. |

**Remarks**

Call from the OnRPC handler once the method has executed successfully. The server locates the pending connection by `aID`, clears it from the method-id tracker and sends a JSON-RPC 2.0 success reply which the client surfaces through its OnRPCResult event.

### Synchronize

Sends every row of the server dataset to the given client connection.

```csharp
void Synchronize(TsgcWSConnection aConnection);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | Client connection that will receive the dataset snapshot; use the Connection passed by OnConnect or obtain it from Server.Connections. |

**Remarks**

Wraps the row traversal in a `synchronize.start`/`synchronize.end` pair so the client knows when the snapshot begins and ends, walks every record in the assigned DataSet from the first to the last and dispatches each one on the dataset update channel. Call this method when AutoSynchronize is False, or any time you need to re-send the full data set (for example after the client applies a local filter reset).

### WriteData

Sends a message to the connection identified by its Guid using the sgc envelope.

```csharp
bool WriteData(string aGuid, string aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGuid` | `string` | Connection Guid of the target client; pass a semicolon-separated list to reach several connections at once. |
| `aMessage` | `string` | Text payload wrapped in a method=message envelope and surfaced on the client through its OnMessage event. |

**Returns:** True when the underlying transport accepts the message, False when no matching connection is found or the send fails (`bool`)

**Remarks**

Unlike Publish and Broadcast, WriteData targets specific clients by Guid and bypasses the PubSub fan-out. The payload is wrapped in the sgc envelope (method=message) so recipients raise OnMessage, not OnBinary or OnEvent.

