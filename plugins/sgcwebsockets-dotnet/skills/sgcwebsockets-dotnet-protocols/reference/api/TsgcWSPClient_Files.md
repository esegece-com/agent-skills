# TsgcWSPClient_Files

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This is the Client Files Protocol Component.

This is the Client Files Protocol Component. You need to drop this component in the form and select a TsgcWebSocketClient Component using Client Property.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | WebSocket client component used as transport for the Files subprotocol. |
| `TsgcWSFileStreams FileReceivedStreams { get; set; }` | [TsgcWSFileStreams](../types/TsgcWSFileStreams.md) | |
| `TsgcWSFileStreams FileSentStreams { get; set; }` | [TsgcWSFileStreams](../types/TsgcWSFileStreams.md) | |
| `TsgcWSFilesClient_Options Files { get; set; }` | [TsgcWSFilesClient_Options](../types/TsgcWSFilesClient_Options.md) | File-transfer settings collection covering buffer size, save directory and QoS. |
| `string Guid { get; set; }` | `string` | Identifier used by the server to route file-protocol traffic to this client instance. |
| `string LastError { get; }` | `string` | |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `string Protocol { get; }` | `string` | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `List<string> Subscriptions { get; set; }` | `List<string>` | |
| `string Version { get; }` | `string` | Read-only sgcWebSockets library version string. |
| `TsgcWSMessageFile WSMessageFile { get; set; }` | [TsgcWSMessageFile](../types/TsgcWSMessageFile.md) | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | Fires when a raw binary frame arrives through the Files subprotocol transport. |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fires after the WebSocket handshake completes and the Files subprotocol is ready to transfer files. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fires when the transport connection drops; the subprotocol stops its QoS timer and optionally clears the pending streams. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fires for transport-level errors reported by the underlying sgcWebSocket client. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fires when an unhandled exception is raised inside the subprotocol worker or QoS timer thread. |
| `OnFileBeforeSent` | [TsgcWSFileBeforeEvent](../types/TsgcWSFileBeforeEvent.md) | Fires just before the file header leaves the client, letting you inspect or tweak the outgoing TsgcWSMessageFile. |
| `OnFileReceived` | [TsgcWSFileEvent](../types/TsgcWSFileEvent.md) | Fires when an incoming file has been fully received and persisted to disk. |
| `OnFileReceivedAuthorization` | [TsgcWSFileAuthorizationEvent](../types/TsgcWSFileAuthorizationEvent.md) | Fires when a qosLevel2 file is about to be saved, letting you accept or reject it and optionally rename the destination. |
| `OnFileReceivedError` | [TsgcWSFileErrorEvent](../types/TsgcWSFileErrorEvent.md) | Fires when an error occurs while receiving a file. |
| `OnFileReceivedFragment` | [TsgcWSFileFragmentEvent](../types/TsgcWSFileFragmentEvent.md) | Fires every time a new fragment of an incoming file has been written to disk; ideal for progress indicators. |
| `OnFileSent` | [TsgcWSFileEvent](../types/TsgcWSFileEvent.md) | Fires when the server confirms that a file has been fully received. |
| `OnFileSentAcknowledgment` | [TsgcWSFileEvent](../types/TsgcWSFileEvent.md) | Fires when the server acknowledges processing of an outbound file fragment under qosLevel1 or qosLevel2. |
| `OnFileSentError` | [TsgcWSFileErrorEvent](../types/TsgcWSFileErrorEvent.md) | Fires when the upload of a file fails either locally or after a rejection from the server. |
| `OnFileSentFragmentRequest` | [TsgcWSFileFragmentRequestEvent](../types/TsgcWSFileFragmentRequestEvent.md) | Fires each time the client is about to send a new outbound file fragment; ideal for upload progress and cancellation. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | Fires for every fragmented WebSocket frame passing through the Files subprotocol transport. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | Fires when a plain text message arrives inside a Files subprotocol envelope. |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnRawMessage` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | Fires with the untouched incoming text before the subprotocol parses it; set Handled to stop default processing. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | Fires when the server confirms a channel subscription requested with Subscribe. |
| `OnUnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | Fires when the server confirms that a channel subscription has been cancelled. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void LeaveCS()` | `void` | |
| `void QueueClear()` | `void` | |
| `void SendFile(string aFileName, int aSize, TwsQoS aQoS, string aData, string aFileId)` | `void` | Uploads a file to the server in fragmented chunks with configurable QoS. |
| `void SendFile(string aFileName)` | `void` | Uploads a file to the server in fragmented chunks with configurable QoS. |
| `void SendFile(string aFileName, string aData, string aFileId)` | `void` | Uploads a file to the server in fragmented chunks with configurable QoS. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Subscribe(string aChannel, string aGuid)` | `void` | Subscribes this client to a channel so it receives file-protocol notifications published on it. |
| `void UnSubscribe(string aChannel, string aGuid)` | `void` | Cancels a previous Subscribe so the client no longer receives messages from the channel. |
| `void WriteData(string aText)` | `void` | Sends a plain text message to the server over the Files subprotocol. |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` | Sends a plain text message to the server over the Files subprotocol. |

## Method details

### SendFile

Uploads a file to the server in fragmented chunks with configurable QoS.

```csharp
void SendFile(string aFileName, int aSize, TwsQoS aQoS, string aData, string aFileId);
void SendFile(string aFileName);
void SendFile(string aFileName, string aData, string aFileId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `string` | Full path to the local file that will be uploaded. |
| `aSize` | `int` | Size in bytes of every fragment sent to the server. Pass 0 to send the file in a single chunk. |
| `aQoS` | `TwsQoS` | Quality of service: qosLevel0 fire-and-forget, qosLevel1 acknowledged, qosLevel2 acknowledged with fragment-request and resume support. |
| `aData` | `string` | Free-form custom payload forwarded to the server (for example a destination path, tag or auth token). |
| `aFileId` | `string` | Optional file identifier; when empty a new Guid is assigned automatically. |

**Remarks**

Full-control overload. OnFileBeforeSent fires before the header leaves, OnFileSentFragmentRequest fires per fragment and OnFileSent fires when the server confirms reception. For qosLevel2 the transfer is queued so it can resume after a reconnection.

Convenience overload that reuses the defaults declared in Files.BufferSize and Files.QoS.Level, leaving the custom data and file id empty.

### Subscribe

Subscribes this client to a channel so it receives file-protocol notifications published on it.

```csharp
void Subscribe(string aChannel, string aGuid);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the channel the client joins. |
| `aGuid` | `string` | Optional target subprotocol Guid on the server; leave empty to use the default instance. |

**Remarks**

Issue Subscribe inside OnConnect so the server registers interest for this client. Once confirmed, OnSubscription fires and any file notification broadcast to the channel will be delivered.

### UnSubscribe

Cancels a previous Subscribe so the client no longer receives messages from the channel.

```csharp
void UnSubscribe(string aChannel, string aGuid);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the channel the client leaves. |
| `aGuid` | `string` | Optional target subprotocol Guid on the server; leave empty to use the default instance. |

**Remarks**

Sends an unsubscribe request so the server stops forwarding messages for the specified channel. OnUnSubscription fires once the server processes the request.

### WriteData

Sends a plain text message to the server over the Files subprotocol.

```csharp
void WriteData(string aText);
void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Text payload to send inside a sgc message envelope. |

**Remarks**

Low-level send that wraps the text in a sgc message envelope (method=Message) and writes it on the underlying Client. Use SendFile for file uploads; WriteData is intended for auxiliary control messages that share the same transport.

