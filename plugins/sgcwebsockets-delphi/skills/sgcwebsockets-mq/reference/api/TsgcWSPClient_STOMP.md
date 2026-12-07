# TsgcWSPClient_STOMP

unit: sgcWebSocket_Protocols
Edition: Standard

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

This is the Client Protocol STOMP Component.

This is the Client Protocol STOMP Component. You need to drop this component in the form and select a TsgcWebSocketClient Component using Client Property.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | `__property TsgcWSComponent_WSClient * Client;` | References the TsgcWebSocketClient that carries STOMP frames when connecting over WebSockets. |
| `Broker: TsgcWSProtocol_Broker_Client` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | `__property TsgcWSProtocol_Broker_Client * Broker;` | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `Authentication: TsgcWSSTOMPAuthentication_Options` | [TsgcWSSTOMPAuthentication_Options](../types/TsgcWSSTOMPAuthentication_Options.md) | `__property TsgcWSSTOMPAuthentication_Options * Authentication;` | Sends `login` and `passcode` headers in the STOMP CONNECT frame to authenticate the client against the broker. |
| `HeartBeat: TsgcWSSTOMPHeartBeat_Options` | [TsgcWSSTOMPHeartBeat_Options](../types/TsgcWSSTOMPHeartBeat_Options.md) | `__property TsgcWSSTOMPHeartBeat_Options * HeartBeat;` | Negotiates the STOMP 1.1/1.2 `heart-beat` header so the client and broker exchange keep-alive newlines and detect silent drops. |
| `Versions: TsgcWSSTOMPVersion_Options` | [TsgcWSSTOMPVersion_Options](../types/TsgcWSSTOMPVersion_Options.md) | `__property TsgcWSSTOMPVersion_Options * Versions;` | Selects which STOMP wire versions (1.0, 1.1, 1.2) are offered to the broker in the WebSocket subprotocol list and the CONNECT `accept-version` header. |
| `Options: TsgcWSSTOMP_Options` | [TsgcWSSTOMP_Options](../types/TsgcWSSTOMP_Options.md) | `__property TsgcWSSTOMP_Options * Options;` | Extra STOMP-level settings sent in the CONNECT frame, such as the virtual host used to select the broker logical namespace. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Unique identifier that binds this STOMP subprotocol instance to its WebSocket or broker connection. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets build version of the STOMP subprotocol component. |
| `ConnectHeaders: TStringList` | `TStringList` | `__property TStringList * ConnectHeaders;` |  |
| `NegotiatedVersion: String (read-only)` | `String` | `__property UnicodeString NegotiatedVersion /* read-only */;` |  |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnSTOMPConnected: TsgcWSSTOMPConnectedEvent` | [TsgcWSSTOMPConnectedEvent](../types/TsgcWSSTOMPConnectedEvent.md) | `__property TsgcWSSTOMPConnectedEvent OnSTOMPConnected;` | Fires after a CONNECTED frame is received; reports the negotiated STOMP version, server identity, session id and heart-beat settings. |
| `OnSTOMPMessage: TsgcWSSTOMPMessageEvent` | [TsgcWSSTOMPMessageEvent](../types/TsgcWSSTOMPMessageEvent.md) | `__property TsgcWSSTOMPMessageEvent OnSTOMPMessage;` | Fires when a MESSAGE frame is received for an active subscription; delivers destination, body and all message headers. |
| `OnSTOMPReceipt: TsgcWSSTOMPReceiptEvent` | [TsgcWSSTOMPReceiptEvent](../types/TsgcWSSTOMPReceiptEvent.md) | `__property TsgcWSSTOMPReceiptEvent OnSTOMPReceipt;` | Fires when a RECEIPT frame is received, confirming that a prior client frame that requested a receipt has been processed by the broker. |
| `OnSTOMPError: TsgcWSSTOMPErrorEvent` | [TsgcWSSTOMPErrorEvent](../types/TsgcWSSTOMPErrorEvent.md) | `__property TsgcWSSTOMPErrorEvent OnSTOMPError;` | Fires when an ERROR frame is received from the broker; reports the error message, content metadata and optional receipt correlation id. |
| `OnSTOMPDisconnected: TsgcWSSTOMPDisconnectedEvent` | [TsgcWSSTOMPDisconnectedEvent](../types/TsgcWSSTOMPDisconnectedEvent.md) | `__property TsgcWSSTOMPDisconnectedEvent OnSTOMPDisconnected;` | Fires when the STOMP session is closed; reports the underlying close code. |
| `OnSTOMPPing: TsgcWSSTOMPPingEvent` | [TsgcWSSTOMPPingEvent](../types/TsgcWSSTOMPPingEvent.md) | `__property TsgcWSSTOMPPingEvent OnSTOMPPing;` | Fires when a heart-beat (single newline) is sent to or received from the broker; reports direction and timestamps of the last exchange. |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` |  |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` |  |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` |  |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` |  |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` |  |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` |  |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` |  |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure Send(const aDestination, aText: string; const aContentType: String = ''; const aTransaction: String = ''; const aCustomHeaders: TStrings = nil);
procedure Subscribe(const aId, aDestination: string; const aACK: TsgcSTOMPACK = ackAuto; const aCustomHeaders: TStrings = nil);
procedure UnSubscribe(const aId: string; const aCustomHeaders: TStrings = nil);
procedure ACK(const aId: string; const aTransaction: String = '');
procedure NACK(const aId: string; const aTransaction: String = '');
procedure BeginTransaction(const aTransaction: String);
procedure CommitTransaction(const aTransaction: String);
procedure AbortTransaction(const aTransaction: String);
procedure Disconnect(const aGraceful: Boolean = True);
procedure Ping;
procedure ACKEx(const aId, aSubscription: string; const aTransaction: String = '');
procedure NACKEx(const aId, aSubscription: string; const aTransaction: String = '');
procedure WriteData(const aText: String);
procedure WriteData(aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall Send(const UnicodeString aDestination, const UnicodeString aText, const UnicodeString aContentType = '', const UnicodeString aTransaction = '', TStrings * const aCustomHeaders = nil);
void __fastcall Subscribe(const UnicodeString aId, const UnicodeString aDestination, const TsgcSTOMPACK aACK = ackAuto, TStrings * const aCustomHeaders = nil);
void __fastcall UnSubscribe(const UnicodeString aId, TStrings * const aCustomHeaders = nil);
void __fastcall ACK(const UnicodeString aId, const UnicodeString aTransaction = '');
void __fastcall NACK(const UnicodeString aId, const UnicodeString aTransaction = '');
void __fastcall BeginTransaction(const UnicodeString aTransaction);
void __fastcall CommitTransaction(const UnicodeString aTransaction);
void __fastcall AbortTransaction(const UnicodeString aTransaction);
void __fastcall Disconnect(const bool aGraceful = True);
void __fastcall Ping();
void __fastcall ACKEx(const UnicodeString aId, const UnicodeString aSubscription, const UnicodeString aTransaction = '');
void __fastcall NACKEx(const UnicodeString aId, const UnicodeString aSubscription, const UnicodeString aTransaction = '');
void __fastcall WriteData(const UnicodeString aText);
void __fastcall WriteData(TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `Send` | Sends a SEND frame delivering a message body to a destination (queue or topic). |
| `Subscribe` | Sends a SUBSCRIBE frame to register interest in a destination using a client-assigned id. |
| `UnSubscribe` | Sends an UNSUBSCRIBE frame to cancel an existing subscription by id. |
| `ACK` | Sends an ACK frame acknowledging the successful consumption of a message. |
| `NACK` | Sends a NACK frame telling the server the message was not consumed. |
| `BeginTransaction` | Sends a BEGIN frame starting a new transaction identified by the supplied id. |
| `CommitTransaction` | Sends a COMMIT frame committing all sends and acks in the transaction. |
| `AbortTransaction` | Sends an ABORT frame rolling back the transaction in progress. |
| `Disconnect` | Sends a DISCONNECT frame to gracefully shut down the STOMP session. |
| `Ping` | Sends a heart-beat (newline) to keep the STOMP connection alive. |
| `WriteData` | Low-level write of a raw STOMP frame or stream over the WebSocket connection. |

## Method details

### Send

Sends a SEND frame delivering a message body to a destination (queue or topic).

```pascal
procedure Send(const aDestination, aText: string; const aContentType: String = ''; const aTransaction: String = ''; const aCustomHeaders: TStrings = nil);
```

```cpp
void __fastcall Send(const UnicodeString aDestination, const UnicodeString aText, const UnicodeString aContentType = '', const UnicodeString aTransaction = '', TStrings * const aCustomHeaders = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDestination` | `const string` | Target destination (queue, topic or broker-specific address) the message is routed to. |
| `aText` | `const string` | Message body delivered in the SEND frame payload. |
| `aContentType` | `const String` | Optional content-type header (for example text/plain or application/json). Empty string omits the header. |
| `aTransaction` | `const String` | Optional transaction id; when set the SEND is bound to an active transaction previously started with BeginTransaction. |
| `aCustomHeaders` | `const TStrings` | Optional list of additional STOMP headers in Name=Value form; pass nil when no custom headers are required. |

**Remarks**

Builds and writes a STOMP SEND frame to the server. The broker dispatches the message to the destination according to its own routing rules (for example queue semantics versus topic fan-out). Call Send only after the STOMP session has been established (OnSTOMPConnected). Combine with BeginTransaction/CommitTransaction to publish several messages atomically.

**Example**

```pascal
oSTOMP.Send('/queue/orders', '{"id":1}', 'application/json');
```

### Subscribe

Sends a SUBSCRIBE frame to register interest in a destination using a client-assigned id.

```pascal
procedure Subscribe(const aId, aDestination: string; const aACK: TsgcSTOMPACK = ackAuto; const aCustomHeaders: TStrings = nil);
```

```cpp
void __fastcall Subscribe(const UnicodeString aId, const UnicodeString aDestination, const TsgcSTOMPACK aACK = ackAuto, TStrings * const aCustomHeaders = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aId` | `const string` | Client-assigned subscription id used later by UnSubscribe and matched on every incoming MESSAGE frame. |
| `aDestination` | `const string` | Destination to subscribe to (for example /queue/foo or /topic/bar). |
| `aACK` | `const TsgcSTOMPACK` | Acknowledgement mode: ackAuto (default, no ACK needed), ackClient (cumulative) or ackClientIndividual (per-message). |
| `aCustomHeaders` | `const TStrings` | Optional list of additional STOMP headers in Name=Value form; pass nil when no custom headers are required. |

**Remarks**

Registers the client as a listener on a destination. After the broker accepts the subscription all matching MESSAGE frames arrive through OnSTOMPMessage carrying the same subscription id. When ackClient or ackClientIndividual is used the application is responsible for calling ACK (or NACK) for each delivered message; otherwise the broker may stop delivering further frames.

**Example**

```pascal
oSTOMP.Subscribe('sub-1', '/queue/orders', ackClient);
```

### UnSubscribe

Sends an UNSUBSCRIBE frame to cancel an existing subscription by id.

```pascal
procedure UnSubscribe(const aId: string; const aCustomHeaders: TStrings = nil);
```

```cpp
void __fastcall UnSubscribe(const UnicodeString aId, TStrings * const aCustomHeaders = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aId` | `const string` | Subscription id previously supplied to Subscribe; must match exactly for the broker to cancel it. |
| `aCustomHeaders` | `const TStrings` | Optional list of additional STOMP headers in Name=Value form; pass nil when no custom headers are required. |

**Remarks**

Instructs the broker to stop delivering messages for the given subscription. After the frame is acknowledged no further OnSTOMPMessage events arrive for that id. Any in-flight messages that were delivered before the UNSUBSCRIBE took effect may still need to be ACKed depending on the original acknowledgement mode.

**Example**

```pascal
oSTOMP.UnSubscribe('sub-1');
```

### ACK

Sends an ACK frame acknowledging the successful consumption of a message.

```pascal
procedure ACK(const aId: string; const aTransaction: String = '');
```

```cpp
void __fastcall ACK(const UnicodeString aId, const UnicodeString aTransaction = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aId` | `const string` | Value of the ack header (STOMP 1.2) or message-id (STOMP 1.1) received in the MESSAGE frame being acknowledged. |
| `aTransaction` | `const String` | Optional transaction id; when set the ACK participates in an ongoing transaction and only takes effect on COMMIT. |

**Remarks**

Only required when the subscription was opened with ackClient or ackClientIndividual. In ackClient mode the ACK is cumulative and also acknowledges every prior unacked message on the same subscription; in ackClientIndividual mode only the referenced message is acknowledged. When aTransaction is supplied the ACK is buffered and released when CommitTransaction is called.

**Example**

```pascal
procedure TForm1.oSTOMPMessage(Sender: TObject; const aMessage: TsgcSTOMPMessage);
begin
  oSTOMP.ACK(aMessage.Ack);
end;
```

### NACK

Sends a NACK frame telling the server the message was not consumed.

```pascal
procedure NACK(const aId: string; const aTransaction: String = '');
```

```cpp
void __fastcall NACK(const UnicodeString aId, const UnicodeString aTransaction = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aId` | `const string` | Value of the ack header (STOMP 1.2) or message-id (STOMP 1.1) received in the MESSAGE frame being rejected. |
| `aTransaction` | `const String` | Optional transaction id; when set the NACK participates in an ongoing transaction and only takes effect on COMMIT. |

**Remarks**

NACK is the opposite of ACK: it informs the broker the message could not be processed so it can redeliver or dead-letter it. Only valid on subscriptions opened with ackClient or ackClientIndividual. Broker-specific behaviour (redelivery count, DLQ routing) depends on the server implementation. When aTransaction is supplied the NACK is deferred until CommitTransaction.

**Example**

```pascal
oSTOMP.NACK(aMessage.Ack);
```

### BeginTransaction

Sends a BEGIN frame starting a new transaction identified by the supplied id.

```pascal
procedure BeginTransaction(const aTransaction: String);
```

```cpp
void __fastcall BeginTransaction(const UnicodeString aTransaction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTransaction` | `const String` | Client-generated transaction id; the same id must later be passed to CommitTransaction or AbortTransaction. |

**Remarks**

STOMP transactions group SEND and ACK/NACK operations so they are processed atomically by the broker. After BeginTransaction, pass the same id in the aTransaction parameter of Send, ACK or NACK; nothing is visible to other subscribers until CommitTransaction is called. Invoke AbortTransaction to discard all buffered operations.

**Example**

```pascal
oSTOMP.BeginTransaction('tx-1');
oSTOMP.Send('/queue/orders', 'msg-1', '', 'tx-1');
oSTOMP.Send('/queue/orders', 'msg-2', '', 'tx-1');
oSTOMP.CommitTransaction('tx-1');
```

### CommitTransaction

Sends a COMMIT frame committing all sends and acks in the transaction.

```pascal
procedure CommitTransaction(const aTransaction: String);
```

```cpp
void __fastcall CommitTransaction(const UnicodeString aTransaction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTransaction` | `const String` | Transaction id originally supplied to BeginTransaction; identifies the transaction being committed. |

**Remarks**

Finalises a transaction previously opened with BeginTransaction. The broker applies every SEND, ACK and NACK that carried this transaction id as a single atomic unit; subscribers only see the published messages after the commit succeeds. Once committed the id is consumed and cannot be reused without a new BeginTransaction.

**Example**

```pascal
oSTOMP.CommitTransaction('tx-1');
```

### AbortTransaction

Sends an ABORT frame rolling back the transaction in progress.

```pascal
procedure AbortTransaction(const aTransaction: String);
```

```cpp
void __fastcall AbortTransaction(const UnicodeString aTransaction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTransaction` | `const String` | Transaction id originally supplied to BeginTransaction; identifies the transaction being rolled back. |

**Remarks**

Discards every SEND, ACK and NACK that carried this transaction id since BeginTransaction was called. The broker releases any resources held for the transaction and the associated messages are not delivered to other subscribers. Call this when an application error makes the batch of operations invalid.

**Example**

```pascal
oSTOMP.AbortTransaction('tx-1');
```

### Disconnect

Sends a DISCONNECT frame to gracefully shut down the STOMP session.

```pascal
procedure Disconnect(const aGraceful: Boolean = True);
```

```cpp
void __fastcall Disconnect(const bool aGraceful = True);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGraceful` | `const Boolean` | When True (default) a DISCONNECT frame with a receipt header is sent and the client waits for the broker to acknowledge before closing; when False the underlying WebSocket is simply dropped. |

**Remarks**

A graceful DISCONNECT lets the broker guarantee that all previously sent frames have been processed before the connection is torn down, which is important when the last operation was a SEND that must not be lost. Use aGraceful := False only when an abrupt close is acceptable (for example during application shutdown after a fatal error).

**Example**

```pascal
oSTOMP.Disconnect;
```

### Ping

Sends a heart-beat (newline) to keep the STOMP connection alive.

```pascal
procedure Ping;
```

```cpp
void __fastcall Ping();
```

**Remarks**

STOMP 1.1+ uses a bare end-of-line (EOL) character as a heart-beat to prove the underlying TCP connection is still healthy. The component normally sends heart-beats automatically based on the HeartBeat property negotiated during CONNECT; call Ping only when you need to force an immediate heart-beat outside of that schedule. The OnSTOMPPing event fires for every heart-beat sent or received.

**Example**

```pascal
oSTOMP.Ping;
```

### WriteData

Low-level write of a raw STOMP frame or stream over the WebSocket connection.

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
| `aText` | `const String` | Raw text payload written as-is to the WebSocket; callers are responsible for supplying a fully-formed STOMP frame when bypassing the high-level helpers. |
| `aStream` | `TStream` | Source stream whose bytes are written to the WebSocket transport; position is advanced as data is read. |
| `aSize` | `Integer` | Number of bytes to write; pass 0 to write from the current position to the end of the stream. |
| `aStreaming` | `const TwsStreaming` | Fragmentation mode (stmNone, stmStart, stmContinue, stmEnd) used when the payload must be split across multiple WebSocket frames. |

**Remarks**

Bypasses the Send/Subscribe/ACK helpers and writes the supplied text directly to the transport. Use only when a server requires a non-standard frame or when replaying a captured frame; no validation is performed on the content.

Stream overload for sending large payloads without loading them into a string first. Useful for relaying pre-built frames or large binary bodies. The aStreaming parameter lets the caller drive a multi-frame WebSocket message manually, which is required by some brokers when the payload exceeds the negotiated maximum frame size.

**Example**

```pascal
oSTOMP.WriteData('SEND' + #10 + 'destination:/queue/foo' + #10 + #10 + 'hello' + #0);
```

```pascal
oStream := TFileStream.Create('frame.bin', fmOpenRead);
try
  oSTOMP.WriteData(oStream);
finally
  oStream.Free;
end;
```

