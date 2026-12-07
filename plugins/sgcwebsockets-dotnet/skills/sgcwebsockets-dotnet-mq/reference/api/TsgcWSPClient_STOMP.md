# TsgcWSPClient_STOMP

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This is the Client Protocol STOMP Component.

This is the Client Protocol STOMP Component. You need to drop this component in the form and select a TsgcWebSocketClient Component using Client Property.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSSTOMPAuthentication_Options Authentication { get; set; }` | [TsgcWSSTOMPAuthentication_Options](../types/TsgcWSSTOMPAuthentication_Options.md) | Sends `login` and `passcode` headers in the STOMP CONNECT frame to authenticate the client against the broker. |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | References the TsgcWebSocketClient that carries STOMP frames when connecting over WebSockets. |
| `List<string> ConnectHeaders { get; set; }` | `List<string>` | |
| `string Guid { get; set; }` | `string` | Unique identifier that binds this STOMP subprotocol instance to its WebSocket or broker connection. |
| `TsgcWSSTOMPHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSSTOMPHeartBeat_Options](../types/TsgcWSSTOMPHeartBeat_Options.md) | Negotiates the STOMP 1.1/1.2 `heart-beat` header so the client and broker exchange keep-alive newlines and detect silent drops. |
| `string LastError { get; }` | `string` | |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `string NegotiatedVersion { get; }` | `string` | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `TsgcWSSTOMP_Options Options { get; set; }` | [TsgcWSSTOMP_Options](../types/TsgcWSSTOMP_Options.md) | Extra STOMP-level settings sent in the CONNECT frame, such as the virtual host used to select the broker logical namespace. |
| `string Protocol { get; }` | `string` | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only string with the sgcWebSockets build version of the STOMP subprotocol component. |
| `TsgcWSSTOMPVersion_Options Versions { get; set; }` | [TsgcWSSTOMPVersion_Options](../types/TsgcWSSTOMPVersion_Options.md) | Selects which STOMP wire versions (1.0, 1.1, 1.2) are offered to the broker in the WebSocket subprotocol list and the CONNECT `accept-version` header. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSTOMPConnected` | [TsgcWSSTOMPConnectedEvent](../types/TsgcWSSTOMPConnectedEvent.md) | Fires after a CONNECTED frame is received; reports the negotiated STOMP version, server identity, session id and heart-beat settings. |
| `OnSTOMPDisconnected` | [TsgcWSSTOMPDisconnectedEvent](../types/TsgcWSSTOMPDisconnectedEvent.md) | Fires when the STOMP session is closed; reports the underlying close code. |
| `OnSTOMPError` | [TsgcWSSTOMPErrorEvent](../types/TsgcWSSTOMPErrorEvent.md) | Fires when an ERROR frame is received from the broker; reports the error message, content metadata and optional receipt correlation id. |
| `OnSTOMPMessage` | [TsgcWSSTOMPMessageEvent](../types/TsgcWSSTOMPMessageEvent.md) | Fires when a MESSAGE frame is received for an active subscription; delivers destination, body and all message headers. |
| `OnSTOMPPing` | [TsgcWSSTOMPPingEvent](../types/TsgcWSSTOMPPingEvent.md) | Fires when a heart-beat (single newline) is sent to or received from the broker; reports direction and timestamps of the last exchange. |
| `OnSTOMPReceipt` | [TsgcWSSTOMPReceiptEvent](../types/TsgcWSSTOMPReceiptEvent.md) | Fires when a RECEIPT frame is received, confirming that a prior client frame that requested a receipt has been processed by the broker. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ACK(string aId, string aTransaction)` | `void` | Sends an ACK frame acknowledging the successful consumption of a message. |
| `void ACKEx(string aId, string aSubscription, string aTransaction)` | `void` | |
| `void AbortTransaction(string aTransaction)` | `void` | Sends an ABORT frame rolling back the transaction in progress. |
| `void BeginTransaction(string aTransaction)` | `void` | Sends a BEGIN frame starting a new transaction identified by the supplied id. |
| `void CommitTransaction(string aTransaction)` | `void` | Sends a COMMIT frame committing all sends and acks in the transaction. |
| `void Disconnect(bool aGraceful)` | `void` | Sends a DISCONNECT frame to gracefully shut down the STOMP session. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void LeaveCS()` | `void` | |
| `void NACK(string aId, string aTransaction)` | `void` | Sends a NACK frame telling the server the message was not consumed. |
| `void NACKEx(string aId, string aSubscription, string aTransaction)` | `void` | |
| `void Ping()` | `void` | Sends a heart-beat (newline) to keep the STOMP connection alive. |
| `void QueueClear()` | `void` | |
| `void Send(string aDestination, string aText, string aContentType, string aTransaction, List<string> aCustomHeaders)` | `void` | Sends a SEND frame delivering a message body to a destination (queue or topic). |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Subscribe(string aId, string aDestination, TsgcSTOMPACK aACK, List<string> aCustomHeaders)` | `void` | Sends a SUBSCRIBE frame to register interest in a destination using a client-assigned id. |
| `void UnSubscribe(string aId, List<string> aCustomHeaders)` | `void` | Sends an UNSUBSCRIBE frame to cancel an existing subscription by id. |
| `void WriteData(string aText)` | `void` | Low-level write of a raw STOMP frame or stream over the WebSocket connection. |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` | Low-level write of a raw STOMP frame or stream over the WebSocket connection. |

## Method details

### ACK

Sends an ACK frame acknowledging the successful consumption of a message.

```csharp
void ACK(string aId, string aTransaction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aId` | `string` | Value of the ack header (STOMP 1.2) or message-id (STOMP 1.1) received in the MESSAGE frame being acknowledged. |
| `aTransaction` | `string` | Optional transaction id; when set the ACK participates in an ongoing transaction and only takes effect on COMMIT. |

**Remarks**

Only required when the subscription was opened with ackClient or ackClientIndividual. In ackClient mode the ACK is cumulative and also acknowledges every prior unacked message on the same subscription; in ackClientIndividual mode only the referenced message is acknowledged. When aTransaction is supplied the ACK is buffered and released when CommitTransaction is called.

### AbortTransaction

Sends an ABORT frame rolling back the transaction in progress.

```csharp
void AbortTransaction(string aTransaction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTransaction` | `string` | Transaction id originally supplied to BeginTransaction; identifies the transaction being rolled back. |

**Remarks**

Discards every SEND, ACK and NACK that carried this transaction id since BeginTransaction was called. The broker releases any resources held for the transaction and the associated messages are not delivered to other subscribers. Call this when an application error makes the batch of operations invalid.

### BeginTransaction

Sends a BEGIN frame starting a new transaction identified by the supplied id.

```csharp
void BeginTransaction(string aTransaction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTransaction` | `string` | Client-generated transaction id; the same id must later be passed to CommitTransaction or AbortTransaction. |

**Remarks**

STOMP transactions group SEND and ACK/NACK operations so they are processed atomically by the broker. After BeginTransaction, pass the same id in the aTransaction parameter of Send, ACK or NACK; nothing is visible to other subscribers until CommitTransaction is called. Invoke AbortTransaction to discard all buffered operations.

### CommitTransaction

Sends a COMMIT frame committing all sends and acks in the transaction.

```csharp
void CommitTransaction(string aTransaction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTransaction` | `string` | Transaction id originally supplied to BeginTransaction; identifies the transaction being committed. |

**Remarks**

Finalises a transaction previously opened with BeginTransaction. The broker applies every SEND, ACK and NACK that carried this transaction id as a single atomic unit; subscribers only see the published messages after the commit succeeds. Once committed the id is consumed and cannot be reused without a new BeginTransaction.

### Disconnect

Sends a DISCONNECT frame to gracefully shut down the STOMP session.

```csharp
void Disconnect(bool aGraceful);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGraceful` | `bool` | When True (default) a DISCONNECT frame with a receipt header is sent and the client waits for the broker to acknowledge before closing; when False the underlying WebSocket is simply dropped. |

**Remarks**

A graceful DISCONNECT lets the broker guarantee that all previously sent frames have been processed before the connection is torn down, which is important when the last operation was a SEND that must not be lost. Use aGraceful := False only when an abrupt close is acceptable (for example during application shutdown after a fatal error).

### NACK

Sends a NACK frame telling the server the message was not consumed.

```csharp
void NACK(string aId, string aTransaction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aId` | `string` | Value of the ack header (STOMP 1.2) or message-id (STOMP 1.1) received in the MESSAGE frame being rejected. |
| `aTransaction` | `string` | Optional transaction id; when set the NACK participates in an ongoing transaction and only takes effect on COMMIT. |

**Remarks**

NACK is the opposite of ACK: it informs the broker the message could not be processed so it can redeliver or dead-letter it. Only valid on subscriptions opened with ackClient or ackClientIndividual. Broker-specific behaviour (redelivery count, DLQ routing) depends on the server implementation. When aTransaction is supplied the NACK is deferred until CommitTransaction.

### Ping

Sends a heart-beat (newline) to keep the STOMP connection alive.

```csharp
void Ping();
```

**Remarks**

STOMP 1.1+ uses a bare end-of-line (EOL) character as a heart-beat to prove the underlying TCP connection is still healthy. The component normally sends heart-beats automatically based on the HeartBeat property negotiated during CONNECT; call Ping only when you need to force an immediate heart-beat outside of that schedule. The OnSTOMPPing event fires for every heart-beat sent or received.

### Send

Sends a SEND frame delivering a message body to a destination (queue or topic).

```csharp
void Send(string aDestination, string aText, string aContentType, string aTransaction, List<string> aCustomHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDestination` | `string` | Target destination (queue, topic or broker-specific address) the message is routed to. |
| `aText` | `string` | Message body delivered in the SEND frame payload. |
| `aContentType` | `string` | Optional content-type header (for example text/plain or application/json). Empty string omits the header. |
| `aTransaction` | `string` | Optional transaction id; when set the SEND is bound to an active transaction previously started with BeginTransaction. |
| `aCustomHeaders` | `List<string>` | Optional list of additional STOMP headers in Name=Value form; pass nil when no custom headers are required. |

**Remarks**

Builds and writes a STOMP SEND frame to the server. The broker dispatches the message to the destination according to its own routing rules (for example queue semantics versus topic fan-out). Call Send only after the STOMP session has been established (OnSTOMPConnected). Combine with BeginTransaction/CommitTransaction to publish several messages atomically.

### Subscribe

Sends a SUBSCRIBE frame to register interest in a destination using a client-assigned id.

```csharp
void Subscribe(string aId, string aDestination, TsgcSTOMPACK aACK, List<string> aCustomHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aId` | `string` | Client-assigned subscription id used later by UnSubscribe and matched on every incoming MESSAGE frame. |
| `aDestination` | `string` | Destination to subscribe to (for example /queue/foo or /topic/bar). |
| `aACK` | `TsgcSTOMPACK` | Acknowledgement mode: ackAuto (default, no ACK needed), ackClient (cumulative) or ackClientIndividual (per-message). |
| `aCustomHeaders` | `List<string>` | Optional list of additional STOMP headers in Name=Value form; pass nil when no custom headers are required. |

**Remarks**

Registers the client as a listener on a destination. After the broker accepts the subscription all matching MESSAGE frames arrive through OnSTOMPMessage carrying the same subscription id. When ackClient or ackClientIndividual is used the application is responsible for calling ACK (or NACK) for each delivered message; otherwise the broker may stop delivering further frames.

### UnSubscribe

Sends an UNSUBSCRIBE frame to cancel an existing subscription by id.

```csharp
void UnSubscribe(string aId, List<string> aCustomHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aId` | `string` | Subscription id previously supplied to Subscribe; must match exactly for the broker to cancel it. |
| `aCustomHeaders` | `List<string>` | Optional list of additional STOMP headers in Name=Value form; pass nil when no custom headers are required. |

**Remarks**

Instructs the broker to stop delivering messages for the given subscription. After the frame is acknowledged no further OnSTOMPMessage events arrive for that id. Any in-flight messages that were delivered before the UNSUBSCRIBE took effect may still need to be ACKed depending on the original acknowledgement mode.

### WriteData

Low-level write of a raw STOMP frame or stream over the WebSocket connection.

```csharp
void WriteData(string aText);
void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Raw text payload written as-is to the WebSocket; callers are responsible for supplying a fully-formed STOMP frame when bypassing the high-level helpers. |
| `aStream` | `Stream` | Source stream whose bytes are written to the WebSocket transport; position is advanced as data is read. |
| `aSize` | `int` | Number of bytes to write; pass 0 to write from the current position to the end of the stream. |
| `aStreaming` | `TwsStreaming` | Fragmentation mode (stmNone, stmStart, stmContinue, stmEnd) used when the payload must be split across multiple WebSocket frames. |

**Remarks**

Bypasses the Send/Subscribe/ACK helpers and writes the supplied text directly to the transport. Use only when a server requires a non-standard frame or when replaying a captured frame; no validation is performed on the content.

Stream overload for sending large payloads without loading them into a string first. Useful for relaying pre-built frames or large binary bodies. The aStreaming parameter lets the caller drive a multi-frame WebSocket message manually, which is required by some brokers when the payload exceeds the negotiated maximum frame size.

