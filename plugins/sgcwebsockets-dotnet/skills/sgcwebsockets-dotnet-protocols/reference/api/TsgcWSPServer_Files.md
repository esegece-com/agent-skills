# TsgcWSPServer_Files

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This is the Server Files Protocol Component.

This is the Server Files Protocol Component. You need to drop this component in the form and select a TsgcWebSocketServer Component using Server Property.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSProtocol_Broker_Server Broker { get; set; }` | [TsgcWSProtocol_Broker_Server](../types/TsgcWSProtocol_Broker_Server.md) | Optional TsgcWSPServer_Broker that lets several server-side subprotocols share a single WebSocket server instead of each subprotocol owning its own Server. |
| `TsgcWSFileStreams FileReceivedStreams { get; set; }` | [TsgcWSFileStreams](../types/TsgcWSFileStreams.md) | |
| `TsgcWSFileStreams FileSentStreams { get; set; }` | [TsgcWSFileStreams](../types/TsgcWSFileStreams.md) | |
| `TsgcWSFilesServer_Options Files { get; set; }` | [TsgcWSFilesServer_Options](../types/TsgcWSFilesServer_Options.md) | File transfer options: buffer size, save directory, QoS and disconnect clean-up flags. |
| `string Guid { get; set; }` | `string` | Unique identifier used to namespace channels handled by this subprotocol instance. |
| `string LastError { get; }` | `string` | |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `string Protocol { get; }` | `string` | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | WebSocket server component hosting this Files subprotocol. |
| `TsgcQueueListChannels Subscriptions { get; set; }` | [TsgcQueueListChannels](../types/TsgcQueueListChannels.md) | |
| `bool UseMatchesMask { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only component version string. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBeforeSubscription` | [TsgcWSBeforeSubscriptionEvent](../types/TsgcWSBeforeSubscriptionEvent.md) | Fired before a client is subscribed to a channel, allowing the server to accept or reject the subscription. |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | Fired when a raw binary frame is received from a client. |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fired when a client successfully connects to the server. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fired when a client disconnects from the server. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fired when a protocol-level error is reported for a connection. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fired when an unhandled exception is raised while processing a connection. |
| `OnFileBeforeSent` | [TsgcWSFileBeforeEvent](../types/TsgcWSFileBeforeEvent.md) | Fired before a file is sent, allowing inspection and customization of the outgoing file metadata. |
| `OnFileReceived` | [TsgcWSFileEvent](../types/TsgcWSFileEvent.md) | Fired when a file has been successfully received from a client. |
| `OnFileReceivedAuthorization` | [TsgcWSFileAuthorizationEvent](../types/TsgcWSFileAuthorizationEvent.md) | Fired before an incoming file is accepted, allowing authorization and rename of the destination file. |
| `OnFileReceivedError` | [TsgcWSFileErrorEvent](../types/TsgcWSFileErrorEvent.md) | Fired when an error occurs while receiving a file from a client. |
| `OnFileReceivedFragment` | [TsgcWSFileFragmentEvent](../types/TsgcWSFileFragmentEvent.md) | Fired when a fragment of a file is received; useful to report progress and allow cancellation. |
| `OnFileSent` | [TsgcWSFileEvent](../types/TsgcWSFileEvent.md) | Fired when a file has been successfully delivered to the client. |
| `OnFileSentAcknowledgment` | [TsgcWSFileEvent](../types/TsgcWSFileEvent.md) | Fired when the receiver acknowledges a sent fragment under QoS Level 1 or 2. |
| `OnFileSentError` | [TsgcWSFileErrorEvent](../types/TsgcWSFileErrorEvent.md) | Fired when an error occurs while sending a file to a client. |
| `OnFileSentFragmentRequest` | [TsgcWSFileFragmentRequestEvent](../types/TsgcWSFileFragmentRequestEvent.md) | Fired when the receiver requests the next fragment under QoS Level 2; allows cancelling the transfer. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | Fired when a fragmented WebSocket frame is received from a client. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | Fired when a plain text message is received from a client over the Files subprotocol. |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnRawMessage` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | Fired before the subprotocol parses a text message, allowing custom handling. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | Fired after a client has been successfully subscribed to a channel. |
| `OnUnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | Fired after a client has been unsubscribed from a channel. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void BroadcastFile(string aFileName, int aSize, string aData, string aChannel, string Exclude, string Include, string aFileId)` | `void` | Broadcasts a file to every connected client, optionally filtered by channel, include and exclude lists. |
| `void BroadcastFile(string aFileName, int aSize, string aData, TwsQoS aQoS, string aChannel, string Exclude, string Include, string aFileId)` | `void` | Broadcasts a file to every connected client, optionally filtered by channel, include and exclude lists. |
| `void BroadcastFile(string aFileName, string aData, string aChannel, string Exclude, string Include, string aFileId)` | `void` | Broadcasts a file to every connected client, optionally filtered by channel, include and exclude lists. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void LeaveCS()` | `void` | |
| `void QueueClear()` | `void` | |
| `void SendFile(string aGuid, string aFileName, int aSize, TwsQoS aQoS, string aData, string aFileId)` | `void` | Sends a file to a single connected client identified by its connection guid. |
| `void SendFile(string aGuid, string aFileName)` | `void` | Sends a file to a single connected client identified by its connection guid. |
| `void SendFile(string aGuid, string aFileName, string aData, string aFileId)` | `void` | Sends a file to a single connected client identified by its connection guid. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `bool WriteData(string aGuid, string aMessage)` | `bool` | Sends a plain text message to a connected client wrapped in the Files subprotocol envelope. |

## Method details

### BroadcastFile

Broadcasts a file to every connected client, optionally filtered by channel, include and exclude lists.

```csharp
void BroadcastFile(string aFileName, int aSize, string aData, string aChannel, string Exclude, string Include, string aFileId);
void BroadcastFile(string aFileName, int aSize, string aData, TwsQoS aQoS, string aChannel, string Exclude, string Include, string aFileId);
void BroadcastFile(string aFileName, string aData, string aChannel, string Exclude, string Include, string aFileId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `string` | Full path to the file that will be broadcast. |
| `aSize` | `int` | Size in bytes of every packet the file is chunked into. |
| `aData` | `string` | Optional user data travelling with the file header; forwarded to every receiver. |
| `aChannel` | `string` | When non-empty, restricts delivery to clients subscribed to this channel. |
| `Exclude` | `string` | Comma-separated list of connection guids that must not receive the file. |
| `Include` | `string` | Comma-separated list of connection guids that are the only ones to receive the file. |
| `aFileId` | `string` | Optional file identifier; auto-generated when left empty. |
| `aQoS` | `TwsQoS` | Quality of service: `qosLevel0`, `qosLevel1` or `qosLevel2`. |

**Remarks**

Uses `Files.QoS.Level` as the effective QoS. Pass an empty `aChannel` to broadcast to every connected client.

Full overload with explicit QoS. For `qosLevel2` the file is delivered per-client using the QoS Level 2 flow so each receiver can individually resume the transfer.

### SendFile

Sends a file to a single connected client identified by its connection guid.

```csharp
void SendFile(string aGuid, string aFileName, int aSize, TwsQoS aQoS, string aData, string aFileId);
void SendFile(string aGuid, string aFileName);
void SendFile(string aGuid, string aFileName, string aData, string aFileId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGuid` | `string` | Guid of the target client connection. |
| `aFileName` | `string` | Full path to the file that will be sent. |
| `aSize` | `int` | Size in bytes of every packet the file is chunked into. |
| `aQoS` | `TwsQoS` | Quality of service: `qosLevel0` (fire-and-forget), `qosLevel1` (acknowledged) or `qosLevel2` (acknowledged + fragment-requested). |
| `aData` | `string` | Optional user data travelling with the file header; forwarded to the receiver in the message metadata. |
| `aFileId` | `string` | Optional file identifier; auto-generated when left empty. |

**Remarks**

Full overload with explicit buffer size and QoS. For `qosLevel0` / `qosLevel1` the server streams the file to the client; for `qosLevel2` the server waits for the receiver to request fragments so interrupted transfers can be resumed.

Convenience overload that uses `Files.BufferSize` and `Files.QoS.Level` as defaults and sends the file with no accompanying user data.

### WriteData

Sends a plain text message to a connected client wrapped in the Files subprotocol envelope.

```csharp
bool WriteData(string aGuid, string aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGuid` | `string` | Guid of the target client connection. |
| `aMessage` | `string` | Text payload to deliver to the client. |

**Returns:** `True` when the message was queued for the connection; `False` when the target connection was not found. (`bool`)

**Remarks**

The text is wrapped in the Files subprotocol message envelope (method `message`) so it is surfaced to the client's `OnMessage` event rather than to the underlying `TsgcWebSocketServer`. Use this to send control or application-level notifications while a file transfer is in flight.

