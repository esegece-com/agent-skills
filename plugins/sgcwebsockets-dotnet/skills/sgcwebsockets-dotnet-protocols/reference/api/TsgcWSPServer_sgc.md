# TsgcWSPServer_sgc

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This is the Server Protocol Default Component.

This is the Server Protocol Default Component. You need to drop this component in the form and select a TsgcWebSocketServer Component using Server Property.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSProtocol_Broker_Server Broker { get; set; }` | [TsgcWSProtocol_Broker_Server](../types/TsgcWSProtocol_Broker_Server.md) | Optional TsgcWSPServer_Broker that lets several server-side subprotocols share a single WebSocket server instead of each subprotocol owning its own Server. |
| `string ClusterProtocolName { get; }` | `string` | |
| `string Guid { get; set; }` | `string` | Unique identifier used to route messages to a specific server-side protocol instance. |
| `TsgcWSHistoryOptions History { get; }` | `TsgcWSHistoryOptions` | Per-channel message history options (Enabled, Size, TTLSeconds) used for reconnect recovery. |
| `string LastError { get; }` | `string` | |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `string Protocol { get; }` | `string` | |
| `TsgcWSQoS_Options QoS { get; set; }` | [TsgcWSQoS_Options](../types/TsgcWSQoS_Options.md) | Quality of Service options (Level, Interval, Timeout) for acknowledged delivery. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcWSAuthentication_Methods RPCAuthentication { get; set; }` | [TsgcWSAuthentication_Methods](../types/TsgcWSAuthentication_Methods.md) | Optional allow-list of RPC methods and matching users required to execute them. |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | WebSocket server component used as transport for the sgc subprotocol. |
| `TsgcQueueListChannels Subscriptions { get; set; }` | [TsgcQueueListChannels](../types/TsgcQueueListChannels.md) | |
| `bool UseMatchesMask { get; set; }` | `bool` | Enables mask-style matching of channel names instead of an exact string match. |
| `string Version { get; }` | `string` | Read-only subprotocol version string. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAcknowledgment` | [TsgcWSAcknowledgment](../types/TsgcWSAcknowledgment.md) | Fires when a client confirms receipt of a QoS Level 1 or Level 2 message. |
| `OnBeforePublish` | [TsgcWSBeforePublish](../types/TsgcWSBeforePublish.md) | Fires before a client publication is broadcast; the handler can rewrite or deny it. |
| `OnBeforeSubscription` | [TsgcWSBeforeSubscriptionEvent](../types/TsgcWSBeforeSubscriptionEvent.md) | Fires before a subscription is accepted; the handler can deny or authorise it. |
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
| `bool ClearQueue(string aChannel)` | `bool` | Discards queued retained publications pending on a channel. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void InjectClusterMessage(TsgcWSClusterMessage aMsg)` | `void` | |
| `void LeaveCS()` | `void` | |
| `void Publish(string aMessage, string aChannel, string aExclude, string aInclude, TwsQueue aQueue)` | `void` | Publishes a message to every client subscribed to a channel. |
| `void Publish(string aMessage, string aChannel, TwsQueue aQueue)` | `void` | Publishes a message to every client subscribed to a channel. |
| `void QueueClear()` | `void` | |
| `void RPCError(string aID, int aCode, string aMessage, string aData)` | `void` | Replies to a pending RPC request with a JSON-RPC error object. |
| `void RPCResult(string aID, string aResult)` | `void` | Replies to a pending RPC request with a successful result. |
| `void SetCluster(object aCluster)` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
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

Text overload. Sends a method=message envelope to the selected recipients. When QoS is Level 1 or Level 2 the server stores the message in the pending list and waits for per-connection acknowledgements, resending if necessary; with QoS Level 0 the message is transmitted once without tracking.

Binary overload. Dispatches the stream directly to selected recipients without wrapping it in the sgc JSON envelope, so clients see a raw binary frame. Unlike the text overload this path does not use the QoS pending list; delivery is best-effort on the underlying WebSocket transport.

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

Full overload. Expands wildcard channels against current subscriptions, writes a retained copy into the server-side queue when `aQueue` is `queueLevel1` or `queueLevel2`, and then broadcasts the payload to all matching subscribers honouring the Exclude/Include filters.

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

Call from the OnRPC handler once the method has executed successfully. The server locates the pending connection by `aID`, clears it from the method-id tracker and sends a JSON-RPC 2.0 success reply which the client surfaces through its OnRPCResult event. When QoS is Level 1 or 2 the reply is also added to the pending list so the server can resend it if no acknowledgment arrives.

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

