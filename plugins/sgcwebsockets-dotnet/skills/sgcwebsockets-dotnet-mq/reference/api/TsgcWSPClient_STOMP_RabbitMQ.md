# TsgcWSPClient_STOMP_RabbitMQ

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This is the Client Protocol STOMP Component for RabbitMQ Broker.

This is the Client Protocol STOMP Component for RabbitMQ Broker. You need to drop this component in the form and select a TsgcWebSocketClient Component using Client Property.

### Destinations

The STOMP specification does not prescribe what kinds of destinations a broker must support, instead the value of the destination header in SEND and MESSAGE frames is broker-specific. The RabbitMQ STOMP adapter supports a number of different destination types:

- **Topic:** SEND and SUBSCRIBE to transient and durable topics.
- **Queue:** SEND and SUBSCRIBE to queues managed by the STOMP gateway.
- **QueueOutside:** SEND and SUBSCRIBE to queues created outside the STOMP gateway.
- **TemporaryQueue:** create temporary queues (in reply-to headers only).
- **Exchange:** SEND to arbitrary routing keys and SUBSCRIBE to arbitrary binding patterns.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSSTOMPAuthentication_Options Authentication { get; set; }` | [TsgcWSSTOMPAuthentication_Options](../types/TsgcWSSTOMPAuthentication_Options.md) | Sends `login` and `passcode` headers in the STOMP CONNECT frame to authenticate the client against the RabbitMQ Web-STOMP plugin. |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `TsgcWSBrokerSTOMP_Options Broker_Options { get; set; }` | [TsgcWSBrokerSTOMP_Options](../types/TsgcWSBrokerSTOMP_Options.md) | |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | References the TsgcWebSocketClient that carries STOMP frames to RabbitMQ's Web-STOMP plugin on port 15674. |
| `List<string> ConnectHeaders { get; set; }` | `List<string>` | |
| `string Guid { get; set; }` | `string` | Unique identifier that binds this STOMP RabbitMQ subprotocol instance to its WebSocket or broker connection. |
| `TsgcWSSTOMPHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSSTOMPHeartBeat_Options](../types/TsgcWSSTOMPHeartBeat_Options.md) | Negotiates the STOMP 1.1/1.2 `heart-beat` header so the client and RabbitMQ exchange keep-alive newlines and detect silent drops. |
| `string LastError { get; }` | `string` | |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `string NegotiatedVersion { get; }` | `string` | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `TsgcWSSTOMP_Options Options { get; set; }` | [TsgcWSSTOMP_Options](../types/TsgcWSSTOMP_Options.md) | Extra STOMP-level settings sent in the CONNECT frame, such as the RabbitMQ virtual host used to select the broker logical namespace. |
| `string Protocol { get; }` | `string` | |
| `TsgcWSRabbitMQSTOMP_Queue_Options Queue { get; set; }` | [TsgcWSRabbitMQSTOMP_Queue_Options](../types/TsgcWSRabbitMQSTOMP_Queue_Options.md) | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only string with the sgcWebSockets build version of the STOMP RabbitMQ subprotocol component. |
| `TsgcWSSTOMPVersion_Options Versions { get; set; }` | [TsgcWSSTOMPVersion_Options](../types/TsgcWSSTOMPVersion_Options.md) | Selects which STOMP wire versions (1.0, 1.1, 1.2) are offered to RabbitMQ in the WebSocket subprotocol list and the CONNECT `accept-version` header. |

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
| `OnRabbitMQConnected` | [TsgcWSRabbitMQSTOMPConnectedEvent](../types/TsgcWSRabbitMQSTOMPConnectedEvent.md) | Fires after the RabbitMQ broker answers the CONNECT frame with a CONNECTED frame; exposes the negotiated session via a typed Headers object. |
| `OnRabbitMQDisconnected` | [TsgcWSRabbitMQDisconnectedEvent](../types/TsgcWSRabbitMQDisconnectedEvent.md) | Fires when the RabbitMQ STOMP session is closed; reports the underlying WebSocket close code. |
| `OnRabbitMQError` | [TsgcWSRabbitMQSTOMPErrorEvent](../types/TsgcWSRabbitMQSTOMPErrorEvent.md) | Fires when an ERROR frame is received from the RabbitMQ broker; delivers the error message and the full ERROR Headers. |
| `OnRabbitMQMessage` | [TsgcWSRabbitMQSTOMPMessageEvent](../types/TsgcWSRabbitMQSTOMPMessageEvent.md) | Fires when a MESSAGE frame is received for an active RabbitMQ subscription; delivers the body, the typed Headers and the originating Subscription item. |
| `OnRabbitMQPing` | [TsgcWSRabbitMQPingEvent](../types/TsgcWSRabbitMQPingEvent.md) | Fires when a heart-beat (single newline) is exchanged with the RabbitMQ broker; reports direction and timestamps of the last exchange. |
| `OnRabbitMQReceipt` | [TsgcWSRabbitMQSTOMPReceiptEvent](../types/TsgcWSRabbitMQSTOMPReceiptEvent.md) | Fires when a RECEIPT frame is received, confirming that a prior client frame requesting a receipt has been processed by RabbitMQ. |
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
| `void ACK(string aId, string aTransaction)` | `void` | Acknowledges consumption of a message previously received from a subscription. |
| `void ACKEx(string aId, string aSubscription, string aTransaction)` | `void` | |
| `void AbortTransaction(string aTransaction)` | `void` | Rolls back a transaction started with BeginTransaction. |
| `void BeginTransaction(string aTransaction)` | `void` | Starts a named STOMP transaction used to group SEND and ACK frames atomically. |
| `void CommitTransaction(string aTransaction)` | `void` | Commits a transaction started with BeginTransaction. |
| `void Disconnect(bool aGraceful)` | `void` | Sends a DISCONNECT frame and closes the STOMP session with the RabbitMQ broker. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `TsgcWSBrokerSTOMPSubscriptionItem GetSubscriptionById(string aId)` | [TsgcWSBrokerSTOMPSubscriptionItem](../types/TsgcWSBrokerSTOMPSubscriptionItem.md) | |
| `TsgcWSBrokerSTOMPSubscriptionItem GetSubscriptionByName(string aName)` | [TsgcWSBrokerSTOMPSubscriptionItem](../types/TsgcWSBrokerSTOMPSubscriptionItem.md) | |
| `void LeaveCS()` | `void` | |
| `void NACK(string aId, string aTransaction)` | `void` | Rejects a previously received message so the broker can requeue or dead-letter it. |
| `void NACKEx(string aId, string aSubscription, string aTransaction)` | `void` | |
| `void PublishEx(string aDestination, string aText, string aContentType, string aTransaction, List<string> aHeaders)` | `void` | Low-level SEND to a full RabbitMQ destination string supplied by the caller. |
| `void PublishExchange(string aName, string aRoutingKey, string aText, string aContentType, string aTransaction, List<string> aHeaders)` | `void` | Publishes a message directly to an exchange with an optional routing key using the `/exchange/name[/routing-key]` prefix. |
| `void PublishQueue(string aQueue, string aText, string aContentType, string aTransaction, List<string> aHeaders)` | `void` | Publishes a message to a gateway-managed queue using the `/queue/name` prefix. |
| `void PublishQueueOutside(string aQueue, string aText, string aContentType, string aTransaction, List<string> aHeaders)` | `void` | Publishes a message to an externally declared queue using the `/amq/queue/name` prefix. |
| `void PublishTemporaryQueue(string aQueue, string aReplyTo, string aText, string aContentType, string aTransaction, List<string> aHeaders)` | `void` | Publishes a message to a queue and sets a `reply-to` header pointing at a `/temp-queue/name` destination. |
| `void PublishTopic(string aTopic, string aText, string aContentType, string aTransaction, List<string> aHeaders)` | `void` | Publishes a message to a RabbitMQ topic using the `/topic/name` destination prefix. |
| `void QueueClear()` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void SubscribeEx(string aDestination, bool aDurable, bool aAutoDelete, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSRabbitMQSTOMP_Queue_Options aOptions)` | `void` | Low-level SUBSCRIBE with a full RabbitMQ destination string supplied by the caller. |
| `void SubscribeExchange(string aName, string aPattern, bool aDurable, bool aAutoDelete, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSRabbitMQSTOMP_Queue_Options aOptions)` | `void` | Subscribes directly to an exchange with an optional binding pattern using the `/exchange/name[/pattern]` prefix. |
| `void SubscribeQueue(string aQueue, bool aDurable, bool aAutoDelete, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSRabbitMQSTOMP_Queue_Options aOptions)` | `void` | Subscribes to a shared queue auto-declared by the STOMP gateway using the `/queue/name` prefix. |
| `void SubscribeQueueOutside(string aQueue, bool aDurable, bool aAutoDelete, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSRabbitMQSTOMP_Queue_Options aOptions)` | `void` | Subscribes to a queue already declared outside STOMP (e.g. via AMQP) using the `/amq/queue/name` prefix. |
| `void SubscribeTemporaryQueue(string aQueue, string aReplyTo, bool aDurable, bool aAutoDelete, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSRabbitMQSTOMP_Queue_Options aOptions)` | `void` | Subscribes to a unique private reply-queue using the `/temp-queue/name` prefix. |
| `void SubscribeTopic(string aTopic, bool aDurable, bool aAutoDelete, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSRabbitMQSTOMP_Queue_Options aOptions)` | `void` | Subscribes to a RabbitMQ topic using the `/topic/name` destination prefix. |
| `void UnSubscribeEx(string aDestination)` | `void` | Low-level UNSUBSCRIBE for a subscription registered with a raw destination string. |
| `void UnSubscribeExchange(string aName, string aPattern)` | `void` | Cancels a previous subscription registered with SubscribeExchange. |
| `void UnSubscribeQueue(string aQueue)` | `void` | Cancels a previous subscription registered with SubscribeQueue. |
| `void UnSubscribeQueueOutside(string aQueue)` | `void` | Cancels a previous subscription registered with SubscribeQueueOutside. |
| `void UnSubscribeTemporaryQueue(string aQueue)` | `void` | Cancels a previous subscription registered with SubscribeTemporaryQueue. |
| `void UnSubscribeTopic(string aTopic)` | `void` | Cancels a previous topic subscription registered with SubscribeTopic. |
| `void WriteData(string aText)` | `void` | Writes raw text or stream data over the underlying WebSocket connection. |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` | Writes raw text or stream data over the underlying WebSocket connection. |

## Method details

### ACK

Acknowledges consumption of a message previously received from a subscription.

```csharp
void ACK(string aId, string aTransaction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aId` | `string` | Value of the `ack` header carried by the incoming MESSAGE frame; identifies the message being acknowledged. |
| `aTransaction` | `string` | Optional transaction identifier; when supplied, the acknowledgement is included in the named transaction and only takes effect on commit. |

**Remarks**

Call ACK from the OnRabbitMQMessage handler whenever the subscription was registered with `ackClient` or `ackClient-Individual`. The `aId` argument must be the value of the `ack` header of the MESSAGE frame, not the `message-id`. Subscriptions created with `ackAuto` do not require ACK.

### AbortTransaction

Rolls back a transaction started with BeginTransaction.

```csharp
void AbortTransaction(string aTransaction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTransaction` | `string` | Identifier of the transaction previously opened with BeginTransaction. |

**Remarks**

Sends an ABORT frame. Every SEND, ACK and NACK buffered under `aTransaction` is discarded and the broker will redeliver unacknowledged messages according to its redelivery policy.

### BeginTransaction

Starts a named STOMP transaction used to group SEND and ACK frames atomically.

```csharp
void BeginTransaction(string aTransaction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTransaction` | `string` | Unique identifier used to correlate subsequent SEND, ACK, NACK, COMMIT and ABORT frames that belong to the same transaction. |

**Remarks**

STOMP transactions in RabbitMQ apply to sending and acknowledging frames: every SEND, ACK or NACK carrying the same transaction header is buffered by the broker and only processed when CommitTransaction is received. AbortTransaction discards all buffered frames.

### CommitTransaction

Commits a transaction started with BeginTransaction.

```csharp
void CommitTransaction(string aTransaction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTransaction` | `string` | Identifier of the transaction previously opened with BeginTransaction. |

**Remarks**

Sends a COMMIT frame to RabbitMQ. All SEND, ACK and NACK frames previously buffered under `aTransaction` are applied atomically. After commit the transaction identifier must not be reused.

### Disconnect

Sends a DISCONNECT frame and closes the STOMP session with the RabbitMQ broker.

```csharp
void Disconnect(bool aGraceful);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGraceful` | `bool` | If True (default) a DISCONNECT frame with a receipt header is sent and the component waits for the broker RECEIPT confirming that all previous frames were processed before closing the socket. If False the WebSocket is closed immediately. |

**Remarks**

Use a graceful disconnect to guarantee that any pending SEND or ACK frames have been received by RabbitMQ before the TCP connection is torn down. After Disconnect returns the OnRabbitMQDisconnected event is fired.

### NACK

Rejects a previously received message so the broker can requeue or dead-letter it.

```csharp
void NACK(string aId, string aTransaction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aId` | `string` | Value of the `ack` header carried by the incoming MESSAGE frame; identifies the message being rejected. |
| `aTransaction` | `string` | Optional transaction identifier; when supplied, the rejection is included in the named transaction and only takes effect on commit. |

**Remarks**

NACK is the negative counterpart of ACK and tells RabbitMQ the message was not consumed successfully. Depending on the queue configuration the broker will requeue the message for redelivery or route it to the configured dead-letter exchange. Only valid for subscriptions created with `ackClient` or `ackClient-Individual`.

### PublishEx

Low-level SEND to a full RabbitMQ destination string supplied by the caller.

```csharp
void PublishEx(string aDestination, string aText, string aContentType, string aTransaction, List<string> aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDestination` | `string` | Raw RabbitMQ STOMP destination, e.g. `/topic/prices`, `/queue/orders`, `/amq/queue/legacy` or `/exchange/amq.topic/stock.eur`. |
| `aText` | `string` | Message body to publish. |
| `aContentType` | `string` | MIME content-type sent as the `content-type` header. Defaults to `text/plain`. |
| `aTransaction` | `string` | Optional transaction identifier. When supplied, the SEND frame is buffered under the named transaction and only delivered on commit. |
| `aHeaders` | `List<string>` | Optional application headers appended to the SEND frame; each item must be formatted as `name:value`. |

**Remarks**

PublishEx is the raw counterpart of the prefix-specific helpers. Use it when the destination string is computed dynamically or points at a non-standard RabbitMQ endpoint. The component does not prepend any prefix.

### PublishExchange

Publishes a message directly to an exchange with an optional routing key using the `/exchange/name[/routing-key]` prefix.

```csharp
void PublishExchange(string aName, string aRoutingKey, string aText, string aContentType, string aTransaction, List<string> aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Name of the target exchange (must already exist in RabbitMQ). |
| `aRoutingKey` | `string` | Optional routing key appended to the destination. Required for direct and topic exchanges; ignored for fanout. Leave empty to omit the trailing segment. |
| `aText` | `string` | Message body to publish. |
| `aContentType` | `string` | MIME content-type sent as the `content-type` header. Defaults to `text/plain`. |
| `aTransaction` | `string` | Optional transaction identifier. When supplied, the SEND frame is buffered under the named transaction and only delivered on commit. |
| `aHeaders` | `List<string>` | Optional application headers appended to the SEND frame; each item must be formatted as `name:value`. |

**Remarks**

Sends a SEND frame targeting the exchange directly, which gives full control over routing without going through `/topic` or `/queue` helpers. The exchange must exist; otherwise RabbitMQ returns an ERROR.

### PublishQueue

Publishes a message to a gateway-managed queue using the `/queue/name` prefix.

```csharp
void PublishQueue(string aQueue, string aText, string aContentType, string aTransaction, List<string> aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `string` | Queue name (without the `/queue/` prefix). The component builds the final destination as `/queue/aQueue`. |
| `aText` | `string` | Message body to publish. |
| `aContentType` | `string` | MIME content-type sent as the `content-type` header. Defaults to `text/plain`. |
| `aTransaction` | `string` | Optional transaction identifier. When supplied, the SEND frame is buffered under the named transaction and only delivered on commit. |
| `aHeaders` | `List<string>` | Optional application headers appended to the SEND frame; each item must be formatted as `name:value`. |

**Remarks**

Messages are routed through the default exchange of RabbitMQ to the shared queue `aQueue` auto-declared by the STOMP gateway. All active consumers of that queue compete for messages (work-queue pattern).

### PublishQueueOutside

Publishes a message to an externally declared queue using the `/amq/queue/name` prefix.

```csharp
void PublishQueueOutside(string aQueue, string aText, string aContentType, string aTransaction, List<string> aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `string` | Name of an existing AMQP queue declared outside the STOMP gateway. The component builds the destination as `/amq/queue/aQueue`. |
| `aText` | `string` | Message body to publish. |
| `aContentType` | `string` | MIME content-type sent as the `content-type` header. Defaults to `text/plain`. |
| `aTransaction` | `string` | Optional transaction identifier. When supplied, the SEND frame is buffered under the named transaction and only delivered on commit. |
| `aHeaders` | `List<string>` | Optional application headers appended to the SEND frame; each item must be formatted as `name:value`. |

**Remarks**

Use this method to deliver messages to a queue that was declared through AMQP, the management UI or a policy. The queue must already exist; the STOMP gateway does not declare it on publish.

### PublishTemporaryQueue

Publishes a message to a queue and sets a `reply-to` header pointing at a `/temp-queue/name` destination.

```csharp
void PublishTemporaryQueue(string aQueue, string aReplyTo, string aText, string aContentType, string aTransaction, List<string> aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `string` | Target queue name (without the `/queue/` prefix) where the request is published. |
| `aReplyTo` | `string` | Temporary queue identifier (without the `/temp-queue/` prefix) advertised to the responder; the component writes the full destination `/temp-queue/aReplyTo` to the `reply-to` header. |
| `aText` | `string` | Request body to publish. |
| `aContentType` | `string` | MIME content-type sent as the `content-type` header. Defaults to `text/plain`. |
| `aTransaction` | `string` | Optional transaction identifier. When supplied, the SEND frame is buffered under the named transaction and only delivered on commit. |
| `aHeaders` | `List<string>` | Optional application headers appended to the SEND frame; each item must be formatted as `name:value`. |

**Remarks**

Implements the request-response pattern: the request is routed to `/queue/aQueue` and the responder is instructed to send its reply to `/temp-queue/aReplyTo`. Combine with SubscribeTemporaryQueue to consume the response on the same connection.

### PublishTopic

Publishes a message to a RabbitMQ topic using the `/topic/name` destination prefix.

```csharp
void PublishTopic(string aTopic, string aText, string aContentType, string aTransaction, List<string> aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `string` | Topic name (without the `/topic/` prefix). The component builds the final destination as `/topic/aTopic` and the broker routes the message through the `amq.topic` exchange. |
| `aText` | `string` | Message body to publish. |
| `aContentType` | `string` | MIME content-type sent as the `content-type` header. Defaults to `text/plain`. |
| `aTransaction` | `string` | Optional transaction identifier. When supplied, the SEND frame is buffered under the named transaction and only delivered on commit. |
| `aHeaders` | `List<string>` | Optional application headers appended to the SEND frame; each item must be formatted as `name:value`. |

**Remarks**

The destination `/topic/name` is routed through the `amq.topic` exchange with `name` as routing key, so every subscriber bound with a matching pattern receives a copy of the message.

### SubscribeEx

Low-level SUBSCRIBE with a full RabbitMQ destination string supplied by the caller.

```csharp
void SubscribeEx(string aDestination, bool aDurable, bool aAutoDelete, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSRabbitMQSTOMP_Queue_Options aOptions);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDestination` | `string` | Raw RabbitMQ STOMP destination, e.g. `/topic/prices`, `/queue/orders`, `/amq/queue/legacy`, `/temp-queue/reply` or `/exchange/amq.topic/stock.*`. |
| `aDurable` | `bool` | If True (default), declares a durable subscription queue that survives a broker restart. |
| `aAutoDelete` | `bool` | If True, the subscription queue is deleted automatically when the last consumer disconnects. |
| `aExclusive` | `bool` | If True, the subscription queue is restricted to the current connection and deleted on disconnect. |
| `aACK` | `TsgcSTOMPACK` | Acknowledgement mode: `ackAuto`, `ackClient` or `ackClient-Individual`. |
| `aOptions` | `TsgcWSRabbitMQSTOMP_Queue_Options` | Optional RabbitMQ x-arguments. When nil the component Queue property is used. |

**Remarks**

SubscribeEx bypasses the prefix helpers and sends the destination exactly as provided, which is useful for custom RabbitMQ destinations (for example pre-built exchange bindings or vhost-scoped names). Prefer the prefix-specific helpers for standard cases.

### SubscribeExchange

Subscribes directly to an exchange with an optional binding pattern using the `/exchange/name[/pattern]` prefix.

```csharp
void SubscribeExchange(string aName, string aPattern, bool aDurable, bool aAutoDelete, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSRabbitMQSTOMP_Queue_Options aOptions);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Name of the target exchange (must already exist in RabbitMQ). |
| `aPattern` | `string` | Optional binding pattern: a routing key for direct exchanges, a wildcard expression such as `stock.*.eur` for topic exchanges, or empty for fanout. Leave empty to bind to the exchange default. |
| `aDurable` | `bool` | If True (default), declares a durable subscription queue that survives a broker restart. |
| `aAutoDelete` | `bool` | If True, the subscription queue is deleted automatically when the last consumer disconnects. |
| `aExclusive` | `bool` | If True, the subscription queue is restricted to the current connection and deleted on disconnect. |
| `aACK` | `TsgcSTOMPACK` | Acknowledgement mode: `ackAuto`, `ackClient` or `ackClient-Individual`. |
| `aOptions` | `TsgcWSRabbitMQSTOMP_Queue_Options` | Optional RabbitMQ x-arguments (MessageTTL, Expires, MaxLength, MaxLengthBytes, DeadLetterExchange, DeadLetterRoutingKey, MaxPriority). When nil the component Queue property is used. |

**Remarks**

The RabbitMQ STOMP plugin creates an anonymous queue and binds it to `aName` using `aPattern` as binding key. This form gives full control over the exchange type and routing semantics, which the topic / queue helpers hide.

### SubscribeQueue

Subscribes to a shared queue auto-declared by the STOMP gateway using the `/queue/name` prefix.

```csharp
void SubscribeQueue(string aQueue, bool aDurable, bool aAutoDelete, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSRabbitMQSTOMP_Queue_Options aOptions);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `string` | Queue name (without the `/queue/` prefix). The component builds the final destination as `/queue/aQueue`; the STOMP gateway declares the queue on first use. |
| `aDurable` | `bool` | If True (default), declares a durable queue that survives a broker restart. |
| `aAutoDelete` | `bool` | If True, the queue is deleted automatically when the last consumer disconnects. |
| `aExclusive` | `bool` | If True, the queue is restricted to the current connection and deleted on disconnect. |
| `aACK` | `TsgcSTOMPACK` | Acknowledgement mode: `ackAuto`, `ackClient` or `ackClient-Individual`. When not `ackAuto` the application must call ACK or NACK for every received message. |
| `aOptions` | `TsgcWSRabbitMQSTOMP_Queue_Options` | Optional RabbitMQ x-arguments (MessageTTL, Expires, MaxLength, MaxLengthBytes, DeadLetterExchange, DeadLetterRoutingKey, MaxPriority). When nil the component Queue property is used. |

**Remarks**

The `/queue/name` destination points at a shared queue managed by the STOMP gateway. All subscribers with the same queue name share message delivery (work-queue pattern). Use SubscribeQueueOutside to consume from a queue declared through AMQP or the management UI.

### SubscribeQueueOutside

Subscribes to a queue already declared outside STOMP (e.g. via AMQP) using the `/amq/queue/name` prefix.

```csharp
void SubscribeQueueOutside(string aQueue, bool aDurable, bool aAutoDelete, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSRabbitMQSTOMP_Queue_Options aOptions);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `string` | Name of an existing AMQP queue declared outside the STOMP gateway (for example through the management UI or by a native AMQP client). The component builds the destination as `/amq/queue/aQueue`. |
| `aDurable` | `bool` | Informational flag forwarded as a header; the queue itself is not declared by this call. |
| `aAutoDelete` | `bool` | Informational flag forwarded as a header; the queue itself is not declared by this call. |
| `aExclusive` | `bool` | Informational flag forwarded as a header; the queue itself is not declared by this call. |
| `aACK` | `TsgcSTOMPACK` | Acknowledgement mode: `ackAuto`, `ackClient` or `ackClient-Individual`. When not `ackAuto` the application must call ACK or NACK for every received message. |
| `aOptions` | `TsgcWSRabbitMQSTOMP_Queue_Options` | Optional subscription-level x-arguments attached to the SUBSCRIBE frame. When nil the component Queue property is used. |

**Remarks**

Use this method when the queue has been created by an AMQP client, the RabbitMQ management UI or a policy and must not be declared by the STOMP gateway. The queue must already exist before the SUBSCRIBE frame is sent; otherwise RabbitMQ returns an ERROR.

### SubscribeTemporaryQueue

Subscribes to a unique private reply-queue using the `/temp-queue/name` prefix.

```csharp
void SubscribeTemporaryQueue(string aQueue, string aReplyTo, bool aDurable, bool aAutoDelete, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSRabbitMQSTOMP_Queue_Options aOptions);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `string` | Logical identifier of the temporary queue (without the `/temp-queue/` prefix). The component builds the destination as `/temp-queue/aQueue`; RabbitMQ maps it to an exclusive, auto-delete queue unique to this connection. |
| `aReplyTo` | `string` | Reserved for API symmetry with PublishTemporaryQueue. Currently not forwarded on SUBSCRIBE; pass an empty string if not used. |
| `aDurable` | `bool` | Informational flag forwarded as a header; temporary queues are always non-durable. |
| `aAutoDelete` | `bool` | Informational flag forwarded as a header; temporary queues are always auto-delete. |
| `aExclusive` | `bool` | Informational flag forwarded as a header; temporary queues are always exclusive to the current connection. |
| `aACK` | `TsgcSTOMPACK` | Acknowledgement mode: `ackAuto`, `ackClient` or `ackClient-Individual`. |
| `aOptions` | `TsgcWSRabbitMQSTOMP_Queue_Options` | Optional RabbitMQ x-arguments. When nil the component Queue property is used. |

**Remarks**

Temporary queues implement the request-response / private-reply pattern: the client creates a queue that is unique to its session and uses it as the `reply-to` destination when publishing requests through PublishTemporaryQueue. The queue is automatically deleted when the connection closes.

### SubscribeTopic

Subscribes to a RabbitMQ topic using the `/topic/name` destination prefix.

```csharp
void SubscribeTopic(string aTopic, bool aDurable, bool aAutoDelete, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSRabbitMQSTOMP_Queue_Options aOptions);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `string` | Topic name (without the `/topic/` prefix). The component builds the final destination as `/topic/aTopic` and the broker binds it to the `amq.topic` exchange using the topic as routing key. |
| `aDurable` | `bool` | If True (default), declares a durable subscription queue that survives a broker restart. |
| `aAutoDelete` | `bool` | If True, the subscription queue is deleted automatically when the last consumer disconnects. |
| `aExclusive` | `bool` | If True, the subscription queue is restricted to the current connection and deleted on disconnect. |
| `aACK` | `TsgcSTOMPACK` | Acknowledgement mode: `ackAuto`, `ackClient` or `ackClient-Individual`. When not `ackAuto` the application must call ACK or NACK for every received message. |
| `aOptions` | `TsgcWSRabbitMQSTOMP_Queue_Options` | Optional RabbitMQ x-arguments (MessageTTL, Expires, MaxLength, MaxLengthBytes, DeadLetterExchange, DeadLetterRoutingKey, MaxPriority). When nil the component Queue property is used. |

**Remarks**

The RabbitMQ STOMP plugin auto-declares an anonymous queue bound to the `amq.topic` exchange with the topic name as routing key. Incoming messages are delivered through the OnRabbitMQMessage event.

### UnSubscribeEx

Low-level UNSUBSCRIBE for a subscription registered with a raw destination string.

```csharp
void UnSubscribeEx(string aDestination);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDestination` | `string` | Raw RabbitMQ destination exactly as passed to the matching SubscribeEx call. |

**Remarks**

Locates the subscription by destination and sends the UNSUBSCRIBE frame using its original subscription identifier. No effect if the destination was not previously subscribed.

### UnSubscribeExchange

Cancels a previous subscription registered with SubscribeExchange.

```csharp
void UnSubscribeExchange(string aName, string aPattern);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Name of the exchange passed to the matching SubscribeExchange call. |
| `aPattern` | `string` | Binding pattern used at subscription time. Must match exactly the value passed to SubscribeExchange; leave empty if the subscription used no pattern. |

**Remarks**

Sends an UNSUBSCRIBE frame for destination `/exchange/aName` or `/exchange/aName/aPattern` when a pattern is supplied, removing the binding created at subscription time.

### UnSubscribeQueue

Cancels a previous subscription registered with SubscribeQueue.

```csharp
void UnSubscribeQueue(string aQueue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `string` | Queue name (without the `/queue/` prefix) passed to the matching SubscribeQueue call. |

**Remarks**

Sends an UNSUBSCRIBE frame for destination `/queue/aQueue`. Pending messages already queued will follow the queue `auto-delete` and consumer-count rules configured when the queue was declared.

### UnSubscribeQueueOutside

Cancels a previous subscription registered with SubscribeQueueOutside.

```csharp
void UnSubscribeQueueOutside(string aQueue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `string` | Queue name (without the `/amq/queue/` prefix) passed to the matching SubscribeQueueOutside call. |

**Remarks**

Sends an UNSUBSCRIBE frame for destination `/amq/queue/aQueue`. The queue itself is not deleted because it was declared outside the STOMP gateway.

### UnSubscribeTemporaryQueue

Cancels a previous subscription registered with SubscribeTemporaryQueue.

```csharp
void UnSubscribeTemporaryQueue(string aQueue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `string` | Temporary queue identifier (without the `/temp-queue/` prefix) passed to the matching SubscribeTemporaryQueue call. |

**Remarks**

Sends an UNSUBSCRIBE frame for destination `/temp-queue/aQueue`. The temporary queue will be auto-deleted by the broker once the connection closes even if UnSubscribeTemporaryQueue is not called.

### UnSubscribeTopic

Cancels a previous topic subscription registered with SubscribeTopic.

```csharp
void UnSubscribeTopic(string aTopic);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `string` | Topic name (without the `/topic/` prefix) passed to the matching SubscribeTopic call. |

**Remarks**

Sends an UNSUBSCRIBE frame for the subscription registered at destination `/topic/aTopic` and removes it from the internal subscription list. No effect if the subscription does not exist.

### WriteData

Writes raw text or stream data over the underlying WebSocket connection.

```csharp
void WriteData(string aText);
void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Raw payload to send as a text WebSocket frame. The STOMP layer is bypassed, so the caller is responsible for producing a valid STOMP frame when one is required. |
| `aStream` | `Stream` | Binary source to send. The stream is read starting at its current position. |
| `aSize` | `int` | Number of bytes to send from the stream. When 0 (default) the component sends from the current position until the end of the stream. |
| `aStreaming` | `TwsStreaming` | Fragmentation mode: `stmNone` sends a single binary frame; other values split the payload into a sequence of continuation frames, useful for very large streams. |

**Remarks**

Low-level escape hatch used to send text payloads that the STOMP layer does not model directly (custom frames, diagnostics, etc.). Prefer the Publish* / Subscribe* helpers for regular STOMP traffic.

Binary overload intended for low-level transport scenarios (file transfer, custom binary protocols layered on top of the same WebSocket connection). The STOMP layer is bypassed.

