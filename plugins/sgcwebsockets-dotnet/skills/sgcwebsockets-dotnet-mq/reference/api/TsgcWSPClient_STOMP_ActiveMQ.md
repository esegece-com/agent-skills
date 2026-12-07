# TsgcWSPClient_STOMP_ActiveMQ

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This is the Client Protocol STOMP Component for ActiveMQ Broker.

This is the Client Protocol STOMP Component for ActiveMQ Broker. You need to drop this component in the form and select a TsgcWebSocketClient Component using Client Property.

### Destinations

The STOMP specification does not prescribe what kinds of destinations a broker must support, instead the value of the destination header in SEND and MESSAGE frames is broker-specific. The Active STOMP adapter supports a number of different destination types:

- **Topic:** SEND and SUBSCRIBE to transient and durable topics.
- **Queue:** SEND and SUBSCRIBE to queues managed by the STOMP gateway.

### Publish Options

Note that STOMP is designed to be as simple as possible - so any scripting language/platform can message any other with minimal effort. STOMP allows pluggable headers on each request such as sending & receiving messages. ActiveMQ has several extensions to the Stomp protocol, so that JMS semantics can be supported by Stomp clients. An OpenWire JMS producer can send messages to a Stomp consumer, and a Stomp producer can send messages to an OpenWire JMS consumer. And Stomp to Stomp configurations, can use the richer JMS message control.

STOMP supports the following standard JMS properties on SENT messages:

- **CorrelationId:** Good consumers will add this header to any responses they send.
- **Expires:** Expiration time of the message.
- **JMSXGroupID:** Specifies the Message Groups.
- **JMSXGroupSeq:** Optional header that specifies the sequence number in the Message Groups.
- **Persistent:** Whether or not the message is persistent.
- **Priority:** Priority on the message.
- **ReplyTo:** Destination you should send replies to.
- **MsgType:** Type of the message.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSActiveMQSTOMP_Options ActiveMQ_Options { get; set; }` | [TsgcWSActiveMQSTOMP_Options](../types/TsgcWSActiveMQSTOMP_Options.md) | ActiveMQ-specific STOMP extensions added to the CONNECT frame, such as the durable `activemq.client-id` required to resume durable topic subscriptions. |
| `TsgcWSSTOMPAuthentication_Options Authentication { get; set; }` | [TsgcWSSTOMPAuthentication_Options](../types/TsgcWSSTOMPAuthentication_Options.md) | Sends `login` and `passcode` headers in the STOMP CONNECT frame to authenticate the client against the ActiveMQ broker. |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `TsgcWSBrokerSTOMP_Options Broker_Options { get; set; }` | [TsgcWSBrokerSTOMP_Options](../types/TsgcWSBrokerSTOMP_Options.md) | |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | References the TsgcWebSocketClient that carries STOMP frames to the ActiveMQ broker when connecting over WebSockets. |
| `List<string> ConnectHeaders { get; set; }` | `List<string>` | |
| `string Guid { get; set; }` | `string` | Unique identifier that binds this ActiveMQ STOMP subprotocol instance to its WebSocket or broker connection. |
| `TsgcWSSTOMPHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSSTOMPHeartBeat_Options](../types/TsgcWSSTOMPHeartBeat_Options.md) | Negotiates the STOMP 1.1/1.2 `heart-beat` header so the client and the ActiveMQ broker exchange keep-alive newlines and detect silent drops. |
| `string LastError { get; }` | `string` | |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `string NegotiatedVersion { get; }` | `string` | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `TsgcWSSTOMP_Options Options { get; set; }` | [TsgcWSSTOMP_Options](../types/TsgcWSSTOMP_Options.md) | Generic STOMP-level settings sent in the CONNECT frame, such as the virtual host header. For ActiveMQ-specific JMS extensions use ActiveMQ_Options. |
| `string Protocol { get; }` | `string` | |
| `TsgcWSActiveMQSTOMP_Queue_Options Queue { get; set; }` | [TsgcWSActiveMQSTOMP_Queue_Options](../types/TsgcWSActiveMQSTOMP_Queue_Options.md) | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only string with the sgcWebSockets build version of the ActiveMQ STOMP subprotocol component. |
| `TsgcWSSTOMPVersion_Options Versions { get; set; }` | [TsgcWSSTOMPVersion_Options](../types/TsgcWSSTOMPVersion_Options.md) | Selects which STOMP wire versions (1.0, 1.1, 1.2) are offered to the ActiveMQ broker in the WebSocket subprotocol list and the CONNECT `accept-version` header. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnActiveMQConnected` | [TsgcWSActiveMQSTOMPConnectedEvent](../types/TsgcWSActiveMQSTOMPConnectedEvent.md) | Fires after the ActiveMQ broker answers the CONNECT frame with a CONNECTED frame; exposes the negotiated session via a typed Headers object. |
| `OnActiveMQDisconnected` | [TsgcWSActiveMQDisconnectedEvent](../types/TsgcWSActiveMQDisconnectedEvent.md) | Fires when the ActiveMQ STOMP session is closed; reports the underlying WebSocket close code. |
| `OnActiveMQError` | [TsgcWSActiveMQSTOMPErrorEvent](../types/TsgcWSActiveMQSTOMPErrorEvent.md) | Fires when an ERROR frame is received from the ActiveMQ broker; delivers the error message and the full ERROR Headers. |
| `OnActiveMQMessage` | [TsgcWSActiveMQSTOMPMessageEvent](../types/TsgcWSActiveMQSTOMPMessageEvent.md) | Fires when a MESSAGE frame is received for an active ActiveMQ subscription; delivers the body, the typed Headers and the originating Subscription item. |
| `OnActiveMQPing` | [TsgcWSActiveMQPingEvent](../types/TsgcWSActiveMQPingEvent.md) | Fires when a heart-beat (single newline) is exchanged with the ActiveMQ broker; reports direction and timestamps of the last exchange. |
| `OnActiveMQReceipt` | [TsgcWSActiveMQSTOMPReceiptEvent](../types/TsgcWSActiveMQSTOMPReceiptEvent.md) | Fires when a RECEIPT frame is received, confirming that a prior client frame requesting a receipt has been processed by ActiveMQ. |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSTOMPConnected` | [TsgcWSSTOMPConnectedEvent](../types/TsgcWSSTOMPConnectedEvent.md) | |
| `OnSTOMPDisconnected` | [TsgcWSSTOMPDisconnectedEvent](../types/TsgcWSSTOMPDisconnectedEvent.md) | |
| `OnSTOMPError` | [TsgcWSSTOMPErrorEvent](../types/TsgcWSSTOMPErrorEvent.md) | |
| `OnSTOMPMessage` | [TsgcWSSTOMPMessageEvent](../types/TsgcWSSTOMPMessageEvent.md) | |
| `OnSTOMPPing` | [TsgcWSSTOMPPingEvent](../types/TsgcWSSTOMPPingEvent.md) | |
| `OnSTOMPReceipt` | [TsgcWSSTOMPReceiptEvent](../types/TsgcWSSTOMPReceiptEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ACK(string aId, string aTransaction)` | `void` | Sends an ACK frame acknowledging the successful consumption of a message. |
| `void ACKEx(string aId, string aSubscription, string aTransaction)` | `void` | |
| `void AbortTransaction(string aTransaction)` | `void` | Sends an ABORT frame rolling back the transaction in progress. |
| `void BeginTransaction(string aTransaction)` | `void` | Sends a BEGIN frame starting a new transaction identified by the supplied id. |
| `void CommitTransaction(string aTransaction)` | `void` | Sends a COMMIT frame committing all sends and acks in the transaction. |
| `void Disconnect(bool aGraceful)` | `void` | Sends a DISCONNECT frame to gracefully shut down the ActiveMQ STOMP session. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `TsgcWSBrokerSTOMPSubscriptionItem GetSubscriptionById(string aId)` | [TsgcWSBrokerSTOMPSubscriptionItem](../types/TsgcWSBrokerSTOMPSubscriptionItem.md) | |
| `TsgcWSBrokerSTOMPSubscriptionItem GetSubscriptionByName(string aName)` | [TsgcWSBrokerSTOMPSubscriptionItem](../types/TsgcWSBrokerSTOMPSubscriptionItem.md) | |
| `void LeaveCS()` | `void` | |
| `void NACK(string aId, string aTransaction)` | `void` | Sends a NACK frame telling the server the message was not consumed. |
| `void NACKEx(string aId, string aSubscription, string aTransaction)` | `void` | |
| `void PublishEx(string aDestination, string aText, string aContentType, string aTransaction, TsgcWSActiveMQSTOMP_Message_Options aOptions)` | `void` | Sends a message to an arbitrary STOMP destination using a full ActiveMQ header collection. |
| `void PublishQueue(string aQueue, string aText, string aContentType, string aTransaction, TsgcWSActiveMQSTOMP_Message_Options aOptions)` | `void` | Publishes a message to an ActiveMQ queue. |
| `void PublishTopic(string aTopic, string aText, string aContentType, string aTransaction, TsgcWSActiveMQSTOMP_Message_Options aOptions)` | `void` | Publishes a message to an ActiveMQ topic. |
| `void QueueClear()` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void SubscribeEx(string aDestination, bool aDurable, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSActiveMQSTOMP_Queue_Options aOptions)` | `void` | Subscribes to an arbitrary STOMP destination using a full ActiveMQ header collection. |
| `void SubscribeQueue(string aQueue, bool aDurable, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSActiveMQSTOMP_Queue_Options aOptions)` | `void` | Subscribes to an ActiveMQ queue, prefixing the destination with /queue/. |
| `void SubscribeTopic(string aTopic, bool aDurable, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSActiveMQSTOMP_Queue_Options aOptions)` | `void` | Subscribes to an ActiveMQ topic, prefixing the destination with /topic/. |
| `void UnSubscribeEx(string aDestination)` | `void` | Removes a subscription previously opened with SubscribeEx. |
| `void UnSubscribeQueue(string aQueue)` | `void` | Removes a previous queue subscription. |
| `void UnSubscribeTopic(string aTopic)` | `void` | Removes a previous topic subscription. |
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

Discards every SEND, ACK and NACK that carried this transaction id since BeginTransaction was called. The ActiveMQ broker releases any resources held for the transaction and the associated messages are not delivered to other subscribers. Call this when an application error makes the batch of operations invalid.

### BeginTransaction

Sends a BEGIN frame starting a new transaction identified by the supplied id.

```csharp
void BeginTransaction(string aTransaction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTransaction` | `string` | Client-generated transaction id; the same id must later be passed to CommitTransaction or AbortTransaction. |

**Remarks**

STOMP transactions group SEND and ACK/NACK operations so they are processed atomically by the ActiveMQ broker. After BeginTransaction, pass the same id in the aTransaction parameter of PublishEx, PublishTopic, PublishQueue, ACK or NACK; nothing is visible to other subscribers until CommitTransaction is called. Invoke AbortTransaction to discard all buffered operations.

### CommitTransaction

Sends a COMMIT frame committing all sends and acks in the transaction.

```csharp
void CommitTransaction(string aTransaction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTransaction` | `string` | Transaction id originally supplied to BeginTransaction; identifies the transaction being committed. |

**Remarks**

Finalises a transaction previously opened with BeginTransaction. The ActiveMQ broker applies every SEND, ACK and NACK that carried this transaction id as a single atomic unit; subscribers only see the published messages after the commit succeeds. Once committed the id is consumed and cannot be reused without a new BeginTransaction.

### Disconnect

Sends a DISCONNECT frame to gracefully shut down the ActiveMQ STOMP session.

```csharp
void Disconnect(bool aGraceful);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGraceful` | `bool` | When True (default) a DISCONNECT frame with a receipt header is sent and the client waits for the broker to acknowledge before closing; when False the underlying WebSocket is simply dropped. |

**Remarks**

A graceful DISCONNECT lets ActiveMQ guarantee that all previously sent frames have been processed before the connection is torn down, which is important when the last operation was a SEND that must not be lost. Use aGraceful := False only when an abrupt close is acceptable (for example during application shutdown after a fatal error).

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

NACK is the opposite of ACK: it informs the ActiveMQ broker the message could not be processed so it can redeliver or dead-letter it. Only valid on subscriptions opened with ackClient or ackClientIndividual. Broker-specific behaviour (redelivery count, DLQ routing) depends on the ActiveMQ server configuration. When aTransaction is supplied the NACK is deferred until CommitTransaction.

### PublishEx

Sends a message to an arbitrary STOMP destination using a full ActiveMQ header collection.

```csharp
void PublishEx(string aDestination, string aText, string aContentType, string aTransaction, TsgcWSActiveMQSTOMP_Message_Options aOptions);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDestination` | `string` | Fully-qualified ActiveMQ destination written as-is to the destination header (for example /topic/prices, /queue/orders or a composite destination). |
| `aText` | `string` | Message body written verbatim to the SEND frame. |
| `aContentType` | `string` | Value of the content-type header; defaults to text/plain. Use application/json, application/octet-stream, etc. for other payloads. |
| `aTransaction` | `string` | Optional transaction id previously opened with BeginTransaction; when set the SEND is buffered on the broker until CommitTransaction. |
| `aOptions` | `TsgcWSActiveMQSTOMP_Message_Options` | Optional JMS/ActiveMQ message headers (CorrelationId, Expires, JMSXGroupID, Persistent, Priority, ReplyTo and custom entries) added to the SEND frame. |

**Remarks**

Low-level publish that does not apply any prefix to aDestination and accepts the full ActiveMQ message options via aOptions. Use this when the destination is already formatted (for example composite destinations, virtual topics or advisory channels) or when the richer JMS header semantics of TsgcWSActiveMQSTOMP_Message_Options are required.

### PublishQueue

Publishes a message to an ActiveMQ queue.

```csharp
void PublishQueue(string aQueue, string aText, string aContentType, string aTransaction, TsgcWSActiveMQSTOMP_Message_Options aOptions);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `string` | Queue name without the /queue/ prefix; the component prepends it before sending the SEND frame. |
| `aText` | `string` | Message body written verbatim to the SEND frame. |
| `aContentType` | `string` | Value of the content-type header; defaults to text/plain. Use application/json, application/octet-stream, etc. for other payloads. |
| `aTransaction` | `string` | Optional transaction id previously opened with BeginTransaction; when set the SEND is buffered on the broker until CommitTransaction. |
| `aOptions` | `TsgcWSActiveMQSTOMP_Message_Options` | Optional JMS/ActiveMQ message headers (CorrelationId, Expires, JMSXGroupID, Persistent, Priority, ReplyTo and custom entries) added to the SEND frame. |

**Remarks**

Helper over PublishEx that targets an ActiveMQ queue: the destination header is built as /queue/ + aQueue. The message is delivered to exactly one connected consumer following ActiveMQ queue semantics; if no consumer is attached the broker stores the message until one becomes available (assuming persistent storage).

### PublishTopic

Publishes a message to an ActiveMQ topic.

```csharp
void PublishTopic(string aTopic, string aText, string aContentType, string aTransaction, TsgcWSActiveMQSTOMP_Message_Options aOptions);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `string` | Topic name without the /topic/ prefix; the component prepends it before sending the SEND frame. |
| `aText` | `string` | Message body written verbatim to the SEND frame. |
| `aContentType` | `string` | Value of the content-type header; defaults to text/plain. Use application/json, application/octet-stream, etc. for other payloads. |
| `aTransaction` | `string` | Optional transaction id previously opened with BeginTransaction; when set the SEND is buffered on the broker until CommitTransaction. |
| `aOptions` | `TsgcWSActiveMQSTOMP_Message_Options` | Optional JMS/ActiveMQ message headers (CorrelationId, Expires, JMSXGroupID, Persistent, Priority, ReplyTo and custom entries) added to the SEND frame. |

**Remarks**

Helper over PublishEx that targets an ActiveMQ topic: the destination header is built as /topic/ + aTopic. All connected subscribers of the topic receive the message, with durable subscribers also getting messages that arrived while they were offline.

### SubscribeEx

Subscribes to an arbitrary STOMP destination using a full ActiveMQ header collection.

```csharp
void SubscribeEx(string aDestination, bool aDurable, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSActiveMQSTOMP_Queue_Options aOptions);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDestination` | `string` | Fully-qualified ActiveMQ destination written as-is to the destination header (for example /topic/prices, /queue/orders or a composite destination). |
| `aDurable` | `bool` | When True the subscription is registered as durable so ActiveMQ retains messages while the client is offline; requires a stable client-id. |
| `aExclusive` | `bool` | When True requests an ActiveMQ exclusive consumer so only this client receives messages from the destination at a time. |
| `aACK` | `TsgcSTOMPACK` | Acknowledgement mode (ackAuto, ackClient or ackClientIndividual) used on the SUBSCRIBE frame; governs when ACK/NACK must be issued. |
| `aOptions` | `TsgcWSActiveMQSTOMP_Queue_Options` | Optional ActiveMQ header collection (selector, prefetch-size, retroactive and custom headers) added to the SUBSCRIBE frame. |

**Remarks**

Low-level subscribe that does not apply any prefix to aDestination and accepts the full ActiveMQ header collection via aOptions. Use this when the destination is already formatted (for example composite destinations, virtual topics or advisory channels) or when SubscribeTopic/SubscribeQueue are not flexible enough.

### SubscribeQueue

Subscribes to an ActiveMQ queue, prefixing the destination with /queue/.

```csharp
void SubscribeQueue(string aQueue, bool aDurable, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSActiveMQSTOMP_Queue_Options aOptions);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `string` | Queue name without the /queue/ prefix; the component prepends it before sending the SUBSCRIBE frame. |
| `aDurable` | `bool` | When True the subscription is registered as durable so ActiveMQ retains messages while the client is offline; requires a stable client-id. |
| `aExclusive` | `bool` | When True requests an ActiveMQ exclusive consumer so only this client receives messages from the queue at a time. |
| `aACK` | `TsgcSTOMPACK` | Acknowledgement mode (ackAuto, ackClient or ackClientIndividual) used on the SUBSCRIBE frame; governs when ACK/NACK must be issued. |
| `aOptions` | `TsgcWSActiveMQSTOMP_Queue_Options` | Optional ActiveMQ header collection (selector, prefetch-size, retroactive and custom headers) added to the SUBSCRIBE frame. |

**Remarks**

Helper over SubscribeEx that targets an ActiveMQ queue: the destination header is built as /queue/ + aQueue. Queue semantics mean each message is delivered to a single consumer, so competing-consumer patterns are supported by subscribing multiple clients to the same queue. Use UnSubscribeQueue to cancel the subscription with the same queue name.

### SubscribeTopic

Subscribes to an ActiveMQ topic, prefixing the destination with /topic/.

```csharp
void SubscribeTopic(string aTopic, bool aDurable, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSActiveMQSTOMP_Queue_Options aOptions);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `string` | Topic name without the /topic/ prefix; the component prepends it before sending the SUBSCRIBE frame. |
| `aDurable` | `bool` | When True the subscription is registered as durable so ActiveMQ retains messages while the client is offline; requires a stable client-id. |
| `aExclusive` | `bool` | When True requests an ActiveMQ exclusive consumer so only this client receives messages from the topic at a time. |
| `aACK` | `TsgcSTOMPACK` | Acknowledgement mode (ackAuto, ackClient or ackClientIndividual) used on the SUBSCRIBE frame; governs when ACK/NACK must be issued. |
| `aOptions` | `TsgcWSActiveMQSTOMP_Queue_Options` | Optional ActiveMQ header collection (selector, prefetch-size, retroactive and custom headers) added to the SUBSCRIBE frame. |

**Remarks**

Helper over SubscribeEx that targets an ActiveMQ topic: the destination header is built as /topic/ + aTopic. Every MESSAGE frame arriving on the subscription is surfaced by the OnActiveMQMessage event. Use UnSubscribeTopic to cancel the subscription with the same topic name.

### UnSubscribeEx

Removes a subscription previously opened with SubscribeEx.

```csharp
void UnSubscribeEx(string aDestination);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDestination` | `string` | Destination string originally supplied to SubscribeEx, written as-is into the UNSUBSCRIBE frame. |

**Remarks**

Sends an UNSUBSCRIBE frame for a destination that was opened with SubscribeEx. No prefix is applied, so the caller must pass the same string used when subscribing. After the broker processes the frame no more MESSAGE frames are delivered on that subscription.

### UnSubscribeQueue

Removes a previous queue subscription.

```csharp
void UnSubscribeQueue(string aQueue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `string` | Queue name originally passed to SubscribeQueue (without the /queue/ prefix). |

**Remarks**

Sends an UNSUBSCRIBE frame with destination /queue/ + aQueue so the ActiveMQ broker stops delivering messages for that queue to this client. Any messages still held for the subscription remain in the queue for other consumers.

### UnSubscribeTopic

Removes a previous topic subscription.

```csharp
void UnSubscribeTopic(string aTopic);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `string` | Topic name originally passed to SubscribeTopic (without the /topic/ prefix). |

**Remarks**

Sends an UNSUBSCRIBE frame with destination /topic/ + aTopic so the ActiveMQ broker stops delivering messages for that topic to this client. No additional MESSAGE frames are received on the subscription once the broker has processed the request.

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

Bypasses the Publish/Subscribe/ACK helpers and writes the supplied text directly to the transport. Use only when ActiveMQ requires a non-standard frame or when replaying a captured frame; no validation is performed on the content.

Stream overload for sending large payloads without loading them into a string first. Useful for relaying pre-built frames or large binary bodies. The aStreaming parameter lets the caller drive a multi-frame WebSocket message manually, which is required by some ActiveMQ configurations when the payload exceeds the negotiated maximum frame size.

