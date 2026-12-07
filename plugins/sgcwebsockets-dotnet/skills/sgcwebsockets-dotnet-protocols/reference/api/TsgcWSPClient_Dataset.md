# TsgcWSPClient_Dataset

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This is the Client Protocol Dataset Component.

This is the Client Protocol Dataset Component. You need to drop this component in the form and select a TsgcWebSocketClient Component using Client Property and select a Dataset Component using Dataset Property.

This component inherits from TsgcWSProtocol_Client_sgc all methods and properties.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool ApplyUpdates { get; set; }` | `bool` | Apply Dataset changes received from the server to the local Dataset. |
| `bool AutoEscapeText { get; set; }` | `bool` | Automatically escape/unescape reserved characters inside string field values. |
| `bool AutoSubscribe { get; set; }` | `bool` | Subscribe automatically to the internal Dataset channels after connecting. |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | WebSocket client component used as transport for the Dataset subprotocol. |
| `DataTable DataSet { get; set; }` | `DataTable` | TDataSet instance that the component keeps in sync with the server. |
| `bool EncodeBase64 { get; set; }` | `bool` | Encode string field values in Base64 before sending them over the wire. |
| `TsgcWSDatasetFormatSettings FormatSettings { get; set; }` | [TsgcWSDatasetFormatSettings](../types/TsgcWSDatasetFormatSettings.md) | Shared format settings used to serialize numeric and date/time fields. |
| `string Guid { get; set; }` | `string` | Unique identifier used to route messages to a specific protocol instance. |
| `string LastError { get; }` | `string` | |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `bool NotifyUpdates { get; set; }` | `bool` | Send a message to the server each time the local Dataset changes. |
| `string Protocol { get; }` | `string` | |
| `TsgcWSQoS_Options QoS { get; set; }` | [TsgcWSQoS_Options](../types/TsgcWSQoS_Options.md) | Quality of Service options (Level, Interval, Timeout) for acknowledged delivery. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `List<string> Subscriptions { get; set; }` | `List<string>` | |
| `TwsDatasetUpdateMode UpdateMode { get; set; }` | [TwsDatasetUpdateMode](../types/TwsDatasetUpdateMode.md) | Selects which fields are sent on update: all, changed, or full refresh. |
| `string Version { get; }` | `string` | Read-only subprotocol version string. |
| `TsgcWSMessage WSMessage { get; set; }` | [TsgcWSMessage](../types/TsgcWSMessage.md) | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAcknowledgment` | [TsgcWSAcknowledgment](../types/TsgcWSAcknowledgment.md) | Fires when the server acknowledges receipt of a QoS 1 or 2 message. |
| `OnAfterDeleteRecord` | [TsgcWSAfterRecordEvent](../types/TsgcWSAfterRecordEvent.md) | Fires after a delete received from the server has been applied to the local Dataset. |
| `OnAfterNewRecord` | [TsgcWSAfterRecordEvent](../types/TsgcWSAfterRecordEvent.md) | Fires after a new record received from the server has been inserted in the local Dataset. |
| `OnAfterSynchronize` | `EventHandler` | Fires when the server signals that the Synchronize batch has ended. |
| `OnAfterUpdateRecord` | [TsgcWSAfterRecordEvent](../types/TsgcWSAfterRecordEvent.md) | Fires after an update received from the server has been applied to the local Dataset. |
| `OnBeforeDatasetUpdate` | [TsgcWSBeforeDatasetUpdateEvent](../types/TsgcWSBeforeDatasetUpdateEvent.md) | Fires before any Dataset message from the server is applied locally; set Handled to skip it. |
| `OnBeforeDeleteRecord` | [TsgcWSBeforeRecordEvent](../types/TsgcWSBeforeRecordEvent.md) | Fires before a delete received from the server is applied to the local Dataset. |
| `OnBeforeNewRecord` | [TsgcWSBeforeRecordEvent](../types/TsgcWSBeforeRecordEvent.md) | Fires before a new record received from the server is inserted in the local Dataset. |
| `OnBeforeSynchronize` | `EventHandler` | Fires when the server announces the start of a Synchronize batch. |
| `OnBeforeUpdateRecord` | [TsgcWSBeforeRecordEvent](../types/TsgcWSBeforeRecordEvent.md) | Fires before an update received from the server is applied to the local Dataset. |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | Fires when a binary frame arrives; payload is delivered as a TMemoryStream. |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fires after the WebSocket handshake completes and the Dataset subprotocol is initialized. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fires when the connection is closed, reporting the close code. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fires when the server or transport reports an error string. |
| `OnEvent` | [TsgcWSCustomEvent](../types/TsgcWSCustomEvent.md) | Fires when a message is received on a subscribed channel. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fires when an unhandled exception occurs on the connection. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | Fires for fragmented WebSocket frames, exposing OpCode and continuation flag. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | Fires when a plain text message arrives on the sgc channel. |
| `OnMetaData` | [TsgcWSMetaDataEvent](../types/TsgcWSMetaDataEvent.md) | Fires when the server answers a GetMetaData request with the Dataset field definitions. |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnRPCError` | [TsgcWSRPCErrorEvent](../types/TsgcWSRPCErrorEvent.md) | Fires when the server returns an error response to an RPC request. |
| `OnRPCResult` | [TsgcWSRPCResultEvent](../types/TsgcWSRPCResultEvent.md) | Fires when the server returns a successful RPC response. |
| `OnRawMessage` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | Fires before the component parses a message; set Handled to True to suppress default processing. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnSession` | [TsgcWSSessionEvent](../types/esegece.sgcWebSockets.TsgcWSSessionEvent.md) | Fires after a successful connection or GetSession request with the assigned session Guid. |
| `OnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | Fires when the client has been subscribed to a channel. |
| `OnUnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | Fires when the client has been unsubscribed from a channel. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Broadcast(string aText, string aChannel, string aGuid)` | `void` | Broadcasts a message to all connected clients, optionally filtered by channel. |
| `void Commit(string aChannel)` | `void` | Commits the current transaction so the server processes all queued messages. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `long GetLastOffset(string aChannel)` | `long` | |
| `void GetMetaData()` | `void` | |
| `string GetRPCMethodById(string aId)` | `string` | |
| `string GetRPCParamsById(string aId)` | `string` | |
| `void GetSession()` | `void` | |
| `void LeaveCS()` | `void` | |
| `void Notify(string aMethod, string aParams, string aGuid, TwsQueue aQueue)` | `void` | Sends a one-way notification to the server that does not expect a response. |
| `void NotifyDelete()` | `void` | |
| `void NotifyDelete(DataRow aRow)` | `void` | |
| `void NotifyNew()` | `void` | |
| `void NotifyNew(DataRow aRow)` | `void` | |
| `void NotifyUpdate()` | `void` | |
| `void NotifyUpdate(DataRow aRow)` | `void` | |
| `void Publish(string aText, string aChannel, string aGuid, TwsQueue aQueue)` | `void` | Publishes a message to all clients subscribed to a channel. |
| `void QueueClear()` | `void` | |
| `void RPC(string aId, string aMethod, string aParams, string aGuid, TwsQueue aQueue)` | `void` | Sends a remote procedure call request and awaits a Result or Error response. |
| `void ResetOffsets()` | `void` | |
| `void RollBack(string aChannel)` | `void` | Rolls back the current transaction and discards all queued messages on the server. |
| `void SetLastOffset(string aChannel, long aOffset)` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void StartTransaction(string aChannel)` | `void` | Begins a new transaction; subsequent messages are queued until Commit or RollBack. |
| `void Subscribe(string aChannel, string aGuid)` | `void` | Subscribes the client to a custom channel. |
| `void Subscribe(string aChannel, long aSinceOffset, string aGuid)` | `void` | Subscribes the client to a custom channel. |
| `void Subscribe_all()` | `void` | Subscribes to the three internal Dataset channels (new, update, delete). |
| `void Synchronize()` | `void` | Requests the full Dataset content from the server to refresh the local copy. |
| `void UnSubscribe(string aChannel, string aGuid)` | `void` | Unsubscribes the client from a custom channel. |
| `void UnSubscribeAll(string aGuid)` | `void` | Unsubscribes the client from all active channel subscriptions. |
| `void UnSubscribe_all()` | `void` | Unsubscribes from the three internal Dataset channels (new, update, delete). |
| `void WriteData(string aText)` | `void` | Sends a plain text message to the server using the sgc message envelope. |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` | Sends a plain text message to the server using the sgc message envelope. |

## Method details

### Broadcast

Broadcasts a message to all connected clients, optionally filtered by channel.

```csharp
void Broadcast(string aText, string aChannel, string aGuid);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Payload to broadcast. |
| `aChannel` | `string` | Optional channel filter. When supplied, only clients subscribed to that channel receive the message. |
| `aGuid` | `string` | Optional Guid of the target server-side Dataset protocol instance. Leave empty to use the default. |

**Remarks**

Unlike Publish (which targets subscribers of a channel), Broadcast is delivered to every connected client that matches the optional channel filter. Recipients receive the payload through their OnMessage event.

### Commit

Commits the current transaction so the server processes all queued messages.

```csharp
void Commit(string aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Optional channel scope of the transaction to commit. Leave empty to commit the default transaction. |

**Remarks**

Closes the transaction opened with StartTransaction and instructs the server to dispatch every message queued during the transaction. Pair every StartTransaction with either Commit or RollBack.

### Notify

Sends a one-way notification to the server that does not expect a response.

```csharp
void Notify(string aMethod, string aParams, string aGuid, TwsQueue aQueue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMethod` | `string` | Name of the remote method to invoke on the server. |
| `aParams` | `string` | Optional parameter payload (typically a JSON string). |
| `aGuid` | `string` | Optional Guid of the target server-side Dataset protocol instance. Leave empty to use the default. |
| `aQueue` | `TwsQueue` | Queue level used when the server applies transactional queuing to the notification. |

**Remarks**

Notify is a fire-and-forget variant of RPC: no Id is generated and neither OnRPCResult nor OnRPCError is raised. Use it when the client does not need to correlate a response with the call.

### Publish

Publishes a message to all clients subscribed to a channel.

```csharp
void Publish(string aText, string aChannel, string aGuid, TwsQueue aQueue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Payload to publish. |
| `aChannel` | `string` | Channel the message is published on; only clients subscribed to this channel receive it. |
| `aGuid` | `string` | Optional Guid of the target server-side Dataset protocol instance. Leave empty to use the default. |
| `aQueue` | `TwsQueue` | Queue level used when the server applies transactional queuing to the publication. |

**Remarks**

Delivers the payload to every connected client subscribed to the channel through their OnEvent handler. When QoS is set to Level 1 or 2, the message is assigned an Id and the server acknowledges delivery through OnAcknowledgment.

### RPC

Sends a remote procedure call request and awaits a Result or Error response.

```csharp
void RPC(string aId, string aMethod, string aParams, string aGuid, TwsQueue aQueue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aId` | `string` | Unique call identifier used to correlate the response. Leave empty to let the component generate a new Guid. |
| `aMethod` | `string` | Name of the remote method to invoke on the server. |
| `aParams` | `string` | Optional parameter payload (typically a JSON string). |
| `aGuid` | `string` | Optional Guid of the target server-side Dataset protocol instance. Leave empty to use the default. |
| `aQueue` | `TwsQueue` | Queue level used when the server applies transactional queuing to the call. |

**Remarks**

The call is tracked locally in the RPC list; when the server responds, either OnRPCResult or OnRPCError fires with the matching Id and the entry is removed. Use GetRPCMethodById or GetRPCParamsById inside those handlers to retrieve the original request.

### RollBack

Rolls back the current transaction and discards all queued messages on the server.

```csharp
void RollBack(string aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Optional channel scope of the transaction to roll back. Leave empty to roll back the default transaction. |

**Remarks**

Cancels the transaction started by StartTransaction. Messages that were sent between StartTransaction and RollBack are deleted server-side and are never delivered to subscribers.

### StartTransaction

Begins a new transaction; subsequent messages are queued until Commit or RollBack.

```csharp
void StartTransaction(string aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Optional channel scope of the transaction. Leave empty to start a default transaction. |

**Remarks**

Opens a transaction on the server for this client. Messages sent afterwards are held in a queue and are only dispatched to subscribers when Commit is called, or discarded when RollBack is called.

### Subscribe

Subscribes the client to a custom channel.

```csharp
void Subscribe(string aChannel, string aGuid);
void Subscribe(string aChannel, long aSinceOffset, string aGuid);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the channel to subscribe to. |
| `aGuid` | `string` | Optional Guid of the target server-side Dataset protocol instance. Leave empty to use the default. |

**Remarks**

Sends a subscribe request for the given channel. When the server confirms the subscription, the OnSubscription event fires. After subscribing, messages published to the channel are delivered through OnEvent. Use Subscribe_all for the internal new/update/delete Dataset channels.

### Subscribe_all

Subscribes to the three internal Dataset channels (new, update, delete).

```csharp
void Subscribe_all();
```

**Remarks**

Shortcut that subscribes the client to the three internal channels used by the Dataset protocol (new-record, update-record, delete-record) so the component receives every Dataset change from the server. This is called automatically after connection when AutoSubscribe is True; call it explicitly if you disabled AutoSubscribe.

### Synchronize

Requests the full Dataset content from the server to refresh the local copy.

```csharp
void Synchronize();
```

**Remarks**

Sends a synchronize request to the server. The server answers with the entire current Dataset content: OnBeforeSynchronize fires first, then one Dataset new/update message per row is applied to the local DataSet, and finally OnAfterSynchronize fires. Use this after connecting or after a reconnect to bring a freshly opened local DataSet up to date.

### UnSubscribe

Unsubscribes the client from a custom channel.

```csharp
void UnSubscribe(string aChannel, string aGuid);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the channel to unsubscribe from. |
| `aGuid` | `string` | Optional Guid of the target server-side Dataset protocol instance. Leave empty to use the default. |

**Remarks**

Removes the client from the given channel. When the server confirms the removal, the OnUnSubscription event fires and no further OnEvent messages are delivered for that channel.

### UnSubscribeAll

Unsubscribes the client from all active channel subscriptions.

```csharp
void UnSubscribeAll(string aGuid);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGuid` | `string` | Optional Guid of the target server-side Dataset protocol instance. Leave empty to use the default. |

**Remarks**

Removes the client from every channel it is currently subscribed to. OnUnSubscription fires once per channel as the server processes the removals.

### UnSubscribe_all

Unsubscribes from the three internal Dataset channels (new, update, delete).

```csharp
void UnSubscribe_all();
```

**Remarks**

Reverses Subscribe_all, removing the client from the three internal Dataset channels so it no longer receives Dataset changes from the server. Subscriptions to user-defined channels (created with Subscribe) are not affected.

### WriteData

Sends a plain text message to the server using the sgc message envelope.

```csharp
void WriteData(string aText);
void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Text payload to send to the server. |

**Remarks**

Wraps the payload in the sgc message envelope (method=message) and sends it to the server, which re-raises it through OnMessage on the server side. Unlike Publish and Broadcast, WriteData targets the server itself and does not involve subscribers.

