# TsgcWSPClient_STOMP_RabbitMQ

unit: sgcWebSocket_Protocols
Edition: Standard

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | `__property TsgcWSComponent_WSClient * Client;` | References the TsgcWebSocketClient that carries STOMP frames to RabbitMQ's Web-STOMP plugin on port 15674. |
| `Broker: TsgcWSProtocol_Broker_Client` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | `__property TsgcWSProtocol_Broker_Client * Broker;` | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `Authentication: TsgcWSSTOMPAuthentication_Options` | [TsgcWSSTOMPAuthentication_Options](../types/TsgcWSSTOMPAuthentication_Options.md) | `__property TsgcWSSTOMPAuthentication_Options * Authentication;` | Sends `login` and `passcode` headers in the STOMP CONNECT frame to authenticate the client against the RabbitMQ Web-STOMP plugin. |
| `HeartBeat: TsgcWSSTOMPHeartBeat_Options` | [TsgcWSSTOMPHeartBeat_Options](../types/TsgcWSSTOMPHeartBeat_Options.md) | `__property TsgcWSSTOMPHeartBeat_Options * HeartBeat;` | Negotiates the STOMP 1.1/1.2 `heart-beat` header so the client and RabbitMQ exchange keep-alive newlines and detect silent drops. |
| `Versions: TsgcWSSTOMPVersion_Options` | [TsgcWSSTOMPVersion_Options](../types/TsgcWSSTOMPVersion_Options.md) | `__property TsgcWSSTOMPVersion_Options * Versions;` | Selects which STOMP wire versions (1.0, 1.1, 1.2) are offered to RabbitMQ in the WebSocket subprotocol list and the CONNECT `accept-version` header. |
| `Options: TsgcWSSTOMP_Options` | [TsgcWSSTOMP_Options](../types/TsgcWSSTOMP_Options.md) | `__property TsgcWSSTOMP_Options * Options;` | Extra STOMP-level settings sent in the CONNECT frame, such as the RabbitMQ virtual host used to select the broker logical namespace. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Unique identifier that binds this STOMP RabbitMQ subprotocol instance to its WebSocket or broker connection. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets build version of the STOMP RabbitMQ subprotocol component. |
| `Queue: TsgcWSRabbitMQSTOMP_Queue_Options` | [TsgcWSRabbitMQSTOMP_Queue_Options](../types/TsgcWSRabbitMQSTOMP_Queue_Options.md) | `__property TsgcWSRabbitMQSTOMP_Queue_Options * Queue;` |  |
| `Broker_Options: TsgcWSBrokerSTOMP_Options` | [TsgcWSBrokerSTOMP_Options](../types/TsgcWSBrokerSTOMP_Options.md) | `__property TsgcWSBrokerSTOMP_Options * Broker_Options;` |  |
| `ConnectHeaders: TStringList` | `TStringList` | `__property TStringList * ConnectHeaders;` |  |
| `NegotiatedVersion: String (read-only)` | `String` | `__property UnicodeString NegotiatedVersion /* read-only */;` |  |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnRabbitMQConnected: TsgcWSRabbitMQSTOMPConnectedEvent` | [TsgcWSRabbitMQSTOMPConnectedEvent](../types/TsgcWSRabbitMQSTOMPConnectedEvent.md) | `__property TsgcWSRabbitMQSTOMPConnectedEvent OnRabbitMQConnected;` | Fires after the RabbitMQ broker answers the CONNECT frame with a CONNECTED frame; exposes the negotiated session via a typed Headers object. |
| `OnRabbitMQMessage: TsgcWSRabbitMQSTOMPMessageEvent` | [TsgcWSRabbitMQSTOMPMessageEvent](../types/TsgcWSRabbitMQSTOMPMessageEvent.md) | `__property TsgcWSRabbitMQSTOMPMessageEvent OnRabbitMQMessage;` | Fires when a MESSAGE frame is received for an active RabbitMQ subscription; delivers the body, the typed Headers and the originating Subscription item. |
| `OnRabbitMQReceipt: TsgcWSRabbitMQSTOMPReceiptEvent` | [TsgcWSRabbitMQSTOMPReceiptEvent](../types/TsgcWSRabbitMQSTOMPReceiptEvent.md) | `__property TsgcWSRabbitMQSTOMPReceiptEvent OnRabbitMQReceipt;` | Fires when a RECEIPT frame is received, confirming that a prior client frame requesting a receipt has been processed by RabbitMQ. |
| `OnRabbitMQError: TsgcWSRabbitMQSTOMPErrorEvent` | [TsgcWSRabbitMQSTOMPErrorEvent](../types/TsgcWSRabbitMQSTOMPErrorEvent.md) | `__property TsgcWSRabbitMQSTOMPErrorEvent OnRabbitMQError;` | Fires when an ERROR frame is received from the RabbitMQ broker; delivers the error message and the full ERROR Headers. |
| `OnRabbitMQDisconnected: TsgcWSRabbitMQDisconnectedEvent` | [TsgcWSRabbitMQDisconnectedEvent](../types/TsgcWSRabbitMQDisconnectedEvent.md) | `__property TsgcWSRabbitMQDisconnectedEvent OnRabbitMQDisconnected;` | Fires when the RabbitMQ STOMP session is closed; reports the underlying WebSocket close code. |
| `OnRabbitMQPing: TsgcWSRabbitMQPingEvent` | [TsgcWSRabbitMQPingEvent](../types/TsgcWSRabbitMQPingEvent.md) | `__property TsgcWSRabbitMQPingEvent OnRabbitMQPing;` | Fires when a heart-beat (single newline) is exchanged with the RabbitMQ broker; reports direction and timestamps of the last exchange. |
| `OnSTOMPError: TsgcWSSTOMPErrorEvent` | [TsgcWSSTOMPErrorEvent](../types/TsgcWSSTOMPErrorEvent.md) | `__property TsgcWSSTOMPErrorEvent OnSTOMPError;` |  |
| `OnSTOMPConnected: TsgcWSSTOMPConnectedEvent` | [TsgcWSSTOMPConnectedEvent](../types/TsgcWSSTOMPConnectedEvent.md) | `__property TsgcWSSTOMPConnectedEvent OnSTOMPConnected;` |  |
| `OnSTOMPMessage: TsgcWSSTOMPMessageEvent` | [TsgcWSSTOMPMessageEvent](../types/TsgcWSSTOMPMessageEvent.md) | `__property TsgcWSSTOMPMessageEvent OnSTOMPMessage;` |  |
| `OnSTOMPReceipt: TsgcWSSTOMPReceiptEvent` | [TsgcWSSTOMPReceiptEvent](../types/TsgcWSSTOMPReceiptEvent.md) | `__property TsgcWSSTOMPReceiptEvent OnSTOMPReceipt;` |  |
| `OnSTOMPDisconnected: TsgcWSSTOMPDisconnectedEvent` | [TsgcWSSTOMPDisconnectedEvent](../types/TsgcWSSTOMPDisconnectedEvent.md) | `__property TsgcWSSTOMPDisconnectedEvent OnSTOMPDisconnected;` |  |
| `OnSTOMPPing: TsgcWSSTOMPPingEvent` | [TsgcWSSTOMPPingEvent](../types/TsgcWSSTOMPPingEvent.md) | `__property TsgcWSSTOMPPingEvent OnSTOMPPing;` |  |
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
procedure SubscribeEx(const aDestination: String; const aDurable: Boolean = True; const aAutoDelete: Boolean = False; const aExclusive: Boolean = False; const aACK: TsgcSTOMPACK = ackAuto; const aOptions: TsgcWSRabbitMQSTOMP_Queue_Options = nil);
procedure PublishEx(const aDestination, aText: String; const aContentType: String = CS_TEXT_PLAIN; const aTransaction: String = ''; const aHeaders: TStrings = nil);
procedure UnSubscribeEx(const aDestination: String);
procedure SubscribeTopic(const aTopic: String; const aDurable: Boolean = True; const aAutoDelete: Boolean = False; const aExclusive: Boolean = False; const aACK: TsgcSTOMPACK = ackAuto; const aOptions: TsgcWSRabbitMQSTOMP_Queue_Options = nil);
procedure UnSubscribeTopic(const aTopic: String);
procedure PublishTopic(const aTopic, aText: String; const aContentType: String = CS_TEXT_PLAIN; const aTransaction: String = ''; const aHeaders: TStrings = nil);
procedure SubscribeQueue(const aQueue: String; const aDurable: Boolean = True; const aAutoDelete: Boolean = False; const aExclusive: Boolean = False; const aACK: TsgcSTOMPACK = ackAuto; const aOptions: TsgcWSRabbitMQSTOMP_Queue_Options = nil);
procedure UnSubscribeQueue(const aQueue: String);
procedure PublishQueue(const aQueue, aText: String; const aContentType: String = CS_TEXT_PLAIN; const aTransaction: String = ''; const aHeaders: TStrings = nil);
procedure SubscribeQueueOutside(const aQueue: String; const aDurable: Boolean = True; const aAutoDelete: Boolean = False; const aExclusive: Boolean = False; const aACK: TsgcSTOMPACK = ackAuto; const aOptions: TsgcWSRabbitMQSTOMP_Queue_Options = nil);
procedure UnSubscribeQueueOutside(const aQueue: String);
procedure PublishQueueOutside(const aQueue, aText: String; const aContentType: String = CS_TEXT_PLAIN; const aTransaction: String = ''; const aHeaders: TStrings = nil);
procedure SubscribeTemporaryQueue(const aQueue, aReplyTo: String; const aDurable: Boolean = True; const aAutoDelete: Boolean = False; const aExclusive: Boolean = False; const aACK: TsgcSTOMPACK = ackAuto; const aOptions: TsgcWSRabbitMQSTOMP_Queue_Options = nil);
procedure UnSubscribeTemporaryQueue(const aQueue: String);
procedure PublishTemporaryQueue(const aQueue, aReplyTo, aText: String; const aContentType: String = CS_TEXT_PLAIN; const aTransaction: String = ''; const aHeaders: TStrings = nil);
procedure SubscribeExchange(const aName, aPattern: String; const aDurable: Boolean = True; const aAutoDelete: Boolean = False; const aExclusive: Boolean = False; const aACK: TsgcSTOMPACK = ackAuto; const aOptions: TsgcWSRabbitMQSTOMP_Queue_Options = nil);
procedure UnSubscribeExchange(const aName, aPattern: String);
procedure PublishExchange(const aName, aRoutingKey, aText: String; const aContentType: String = CS_TEXT_PLAIN; const aTransaction: String = ''; const aHeaders: TStrings = nil);
function GetSubscriptionByName(const aName: String): TsgcWSBrokerSTOMPSubscriptionItem;
function GetSubscriptionById(const aId: String): TsgcWSBrokerSTOMPSubscriptionItem;
procedure BeginTransaction(const aTransaction: String);
procedure CommitTransaction(const aTransaction: String);
procedure AbortTransaction(const aTransaction: String);
procedure ACK(const aId: string; const aTransaction: String = '');
procedure NACK(const aId: string; const aTransaction: String = '');
procedure Disconnect(const aGraceful: Boolean = True);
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
void __fastcall SubscribeEx(const UnicodeString aDestination, const bool aDurable = True, const bool aAutoDelete = False, const bool aExclusive = False, const TsgcSTOMPACK aACK = ackAuto, TsgcWSRabbitMQSTOMP_Queue_Options * const aOptions = nil);
void __fastcall PublishEx(const UnicodeString aDestination, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', TStrings * const aHeaders = nil);
void __fastcall UnSubscribeEx(const UnicodeString aDestination);
void __fastcall SubscribeTopic(const UnicodeString aTopic, const bool aDurable = True, const bool aAutoDelete = False, const bool aExclusive = False, const TsgcSTOMPACK aACK = ackAuto, TsgcWSRabbitMQSTOMP_Queue_Options * const aOptions = nil);
void __fastcall UnSubscribeTopic(const UnicodeString aTopic);
void __fastcall PublishTopic(const UnicodeString aTopic, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', TStrings * const aHeaders = nil);
void __fastcall SubscribeQueue(const UnicodeString aQueue, const bool aDurable = True, const bool aAutoDelete = False, const bool aExclusive = False, const TsgcSTOMPACK aACK = ackAuto, TsgcWSRabbitMQSTOMP_Queue_Options * const aOptions = nil);
void __fastcall UnSubscribeQueue(const UnicodeString aQueue);
void __fastcall PublishQueue(const UnicodeString aQueue, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', TStrings * const aHeaders = nil);
void __fastcall SubscribeQueueOutside(const UnicodeString aQueue, const bool aDurable = True, const bool aAutoDelete = False, const bool aExclusive = False, const TsgcSTOMPACK aACK = ackAuto, TsgcWSRabbitMQSTOMP_Queue_Options * const aOptions = nil);
void __fastcall UnSubscribeQueueOutside(const UnicodeString aQueue);
void __fastcall PublishQueueOutside(const UnicodeString aQueue, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', TStrings * const aHeaders = nil);
void __fastcall SubscribeTemporaryQueue(const UnicodeString aQueue, const UnicodeString aReplyTo, const bool aDurable = True, const bool aAutoDelete = False, const bool aExclusive = False, const TsgcSTOMPACK aACK = ackAuto, TsgcWSRabbitMQSTOMP_Queue_Options * const aOptions = nil);
void __fastcall UnSubscribeTemporaryQueue(const UnicodeString aQueue);
void __fastcall PublishTemporaryQueue(const UnicodeString aQueue, const UnicodeString aReplyTo, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', TStrings * const aHeaders = nil);
void __fastcall SubscribeExchange(const UnicodeString aName, const UnicodeString aPattern, const bool aDurable = True, const bool aAutoDelete = False, const bool aExclusive = False, const TsgcSTOMPACK aACK = ackAuto, TsgcWSRabbitMQSTOMP_Queue_Options * const aOptions = nil);
void __fastcall UnSubscribeExchange(const UnicodeString aName, const UnicodeString aPattern);
void __fastcall PublishExchange(const UnicodeString aName, const UnicodeString aRoutingKey, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', TStrings * const aHeaders = nil);
TsgcWSBrokerSTOMPSubscriptionItem * __fastcall GetSubscriptionByName(const UnicodeString aName);
TsgcWSBrokerSTOMPSubscriptionItem * __fastcall GetSubscriptionById(const UnicodeString aId);
void __fastcall BeginTransaction(const UnicodeString aTransaction);
void __fastcall CommitTransaction(const UnicodeString aTransaction);
void __fastcall AbortTransaction(const UnicodeString aTransaction);
void __fastcall ACK(const UnicodeString aId, const UnicodeString aTransaction = '');
void __fastcall NACK(const UnicodeString aId, const UnicodeString aTransaction = '');
void __fastcall Disconnect(const bool aGraceful = True);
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
| `SubscribeEx` | Low-level SUBSCRIBE with a full RabbitMQ destination string supplied by the caller. |
| `PublishEx` | Low-level SEND to a full RabbitMQ destination string supplied by the caller. |
| `UnSubscribeEx` | Low-level UNSUBSCRIBE for a subscription registered with a raw destination string. |
| `SubscribeTopic` | Subscribes to a RabbitMQ topic using the `/topic/name` destination prefix. |
| `UnSubscribeTopic` | Cancels a previous topic subscription registered with SubscribeTopic. |
| `PublishTopic` | Publishes a message to a RabbitMQ topic using the `/topic/name` destination prefix. |
| `SubscribeQueue` | Subscribes to a shared queue auto-declared by the STOMP gateway using the `/queue/name` prefix. |
| `UnSubscribeQueue` | Cancels a previous subscription registered with SubscribeQueue. |
| `PublishQueue` | Publishes a message to a gateway-managed queue using the `/queue/name` prefix. |
| `SubscribeQueueOutside` | Subscribes to a queue already declared outside STOMP (e.g. via AMQP) using the `/amq/queue/name` prefix. |
| `UnSubscribeQueueOutside` | Cancels a previous subscription registered with SubscribeQueueOutside. |
| `PublishQueueOutside` | Publishes a message to an externally declared queue using the `/amq/queue/name` prefix. |
| `SubscribeTemporaryQueue` | Subscribes to a unique private reply-queue using the `/temp-queue/name` prefix. |
| `UnSubscribeTemporaryQueue` | Cancels a previous subscription registered with SubscribeTemporaryQueue. |
| `PublishTemporaryQueue` | Publishes a message to a queue and sets a `reply-to` header pointing at a `/temp-queue/name` destination. |
| `SubscribeExchange` | Subscribes directly to an exchange with an optional binding pattern using the `/exchange/name[/pattern]` prefix. |
| `UnSubscribeExchange` | Cancels a previous subscription registered with SubscribeExchange. |
| `PublishExchange` | Publishes a message directly to an exchange with an optional routing key using the `/exchange/name[/routing-key]` prefix. |
| `BeginTransaction` | Starts a named STOMP transaction used to group SEND and ACK frames atomically. |
| `CommitTransaction` | Commits a transaction started with BeginTransaction. |
| `AbortTransaction` | Rolls back a transaction started with BeginTransaction. |
| `ACK` | Acknowledges consumption of a message previously received from a subscription. |
| `NACK` | Rejects a previously received message so the broker can requeue or dead-letter it. |
| `Disconnect` | Sends a DISCONNECT frame and closes the STOMP session with the RabbitMQ broker. |
| `WriteData` | Writes raw text or stream data over the underlying WebSocket connection. |

## Method details

### SubscribeEx

Low-level SUBSCRIBE with a full RabbitMQ destination string supplied by the caller.

```pascal
procedure SubscribeEx(const aDestination: String; const aDurable: Boolean = True; const aAutoDelete: Boolean = False; const aExclusive: Boolean = False; const aACK: TsgcSTOMPACK = ackAuto; const aOptions: TsgcWSRabbitMQSTOMP_Queue_Options = nil);
```

```cpp
void __fastcall SubscribeEx(const UnicodeString aDestination, const bool aDurable = True, const bool aAutoDelete = False, const bool aExclusive = False, const TsgcSTOMPACK aACK = ackAuto, TsgcWSRabbitMQSTOMP_Queue_Options * const aOptions = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDestination` | `const String` | Raw RabbitMQ STOMP destination, e.g. `/topic/prices`, `/queue/orders`, `/amq/queue/legacy`, `/temp-queue/reply` or `/exchange/amq.topic/stock.*`. |
| `aDurable` | `const Boolean` | If True (default), declares a durable subscription queue that survives a broker restart. |
| `aAutoDelete` | `const Boolean` | If True, the subscription queue is deleted automatically when the last consumer disconnects. |
| `aExclusive` | `const Boolean` | If True, the subscription queue is restricted to the current connection and deleted on disconnect. |
| `aACK` | `const TsgcSTOMPACK` | Acknowledgement mode: `ackAuto`, `ackClient` or `ackClient-Individual`. |
| `aOptions` | `const TsgcWSRabbitMQSTOMP_Queue_Options` | Optional RabbitMQ x-arguments. When nil the component Queue property is used. |

**Remarks**

SubscribeEx bypasses the prefix helpers and sends the destination exactly as provided, which is useful for custom RabbitMQ destinations (for example pre-built exchange bindings or vhost-scoped names). Prefer the prefix-specific helpers for standard cases.

**Example**

```pascal
sgcRabbitMQ.SubscribeEx('/exchange/logs/error.*', True, False, False, ackClient);
```

### PublishEx

Low-level SEND to a full RabbitMQ destination string supplied by the caller.

```pascal
procedure PublishEx(const aDestination, aText: String; const aContentType: String = CS_TEXT_PLAIN; const aTransaction: String = ''; const aHeaders: TStrings = nil);
```

```cpp
void __fastcall PublishEx(const UnicodeString aDestination, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', TStrings * const aHeaders = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDestination` | `const String` | Raw RabbitMQ STOMP destination, e.g. `/topic/prices`, `/queue/orders`, `/amq/queue/legacy` or `/exchange/amq.topic/stock.eur`. |
| `aText` | `const String` | Message body to publish. |
| `aContentType` | `const String` | MIME content-type sent as the `content-type` header. Defaults to `text/plain`. |
| `aTransaction` | `const String` | Optional transaction identifier. When supplied, the SEND frame is buffered under the named transaction and only delivered on commit. |
| `aHeaders` | `const TStrings` | Optional application headers appended to the SEND frame; each item must be formatted as `name:value`. |

**Remarks**

PublishEx is the raw counterpart of the prefix-specific helpers. Use it when the destination string is computed dynamically or points at a non-standard RabbitMQ endpoint. The component does not prepend any prefix.

**Example**

```pascal
sgcRabbitMQ.PublishEx('/exchange/logs/info', 'service-started', 'text/plain');
```

### UnSubscribeEx

Low-level UNSUBSCRIBE for a subscription registered with a raw destination string.

```pascal
procedure UnSubscribeEx(const aDestination: String);
```

```cpp
void __fastcall UnSubscribeEx(const UnicodeString aDestination);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDestination` | `const String` | Raw RabbitMQ destination exactly as passed to the matching SubscribeEx call. |

**Remarks**

Locates the subscription by destination and sends the UNSUBSCRIBE frame using its original subscription identifier. No effect if the destination was not previously subscribed.

**Example**

```pascal
sgcRabbitMQ.UnSubscribeEx('/exchange/logs/error.*');
```

### SubscribeTopic

Subscribes to a RabbitMQ topic using the `/topic/name` destination prefix.

```pascal
procedure SubscribeTopic(const aTopic: String; const aDurable: Boolean = True; const aAutoDelete: Boolean = False; const aExclusive: Boolean = False; const aACK: TsgcSTOMPACK = ackAuto; const aOptions: TsgcWSRabbitMQSTOMP_Queue_Options = nil);
```

```cpp
void __fastcall SubscribeTopic(const UnicodeString aTopic, const bool aDurable = True, const bool aAutoDelete = False, const bool aExclusive = False, const TsgcSTOMPACK aACK = ackAuto, TsgcWSRabbitMQSTOMP_Queue_Options * const aOptions = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `const String` | Topic name (without the `/topic/` prefix). The component builds the final destination as `/topic/aTopic` and the broker binds it to the `amq.topic` exchange using the topic as routing key. |
| `aDurable` | `const Boolean` | If True (default), declares a durable subscription queue that survives a broker restart. |
| `aAutoDelete` | `const Boolean` | If True, the subscription queue is deleted automatically when the last consumer disconnects. |
| `aExclusive` | `const Boolean` | If True, the subscription queue is restricted to the current connection and deleted on disconnect. |
| `aACK` | `const TsgcSTOMPACK` | Acknowledgement mode: `ackAuto`, `ackClient` or `ackClient-Individual`. When not `ackAuto` the application must call ACK or NACK for every received message. |
| `aOptions` | `const TsgcWSRabbitMQSTOMP_Queue_Options` | Optional RabbitMQ x-arguments (MessageTTL, Expires, MaxLength, MaxLengthBytes, DeadLetterExchange, DeadLetterRoutingKey, MaxPriority). When nil the component Queue property is used. |

**Remarks**

The RabbitMQ STOMP plugin auto-declares an anonymous queue bound to the `amq.topic` exchange with the topic name as routing key. Incoming messages are delivered through the OnRabbitMQMessage event.

**Example**

```pascal
sgcRabbitMQ.SubscribeTopic('prices');
```

### UnSubscribeTopic

Cancels a previous topic subscription registered with SubscribeTopic.

```pascal
procedure UnSubscribeTopic(const aTopic: String);
```

```cpp
void __fastcall UnSubscribeTopic(const UnicodeString aTopic);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `const String` | Topic name (without the `/topic/` prefix) passed to the matching SubscribeTopic call. |

**Remarks**

Sends an UNSUBSCRIBE frame for the subscription registered at destination `/topic/aTopic` and removes it from the internal subscription list. No effect if the subscription does not exist.

**Example**

```pascal
sgcRabbitMQ.UnSubscribeTopic('prices');
```

### PublishTopic

Publishes a message to a RabbitMQ topic using the `/topic/name` destination prefix.

```pascal
procedure PublishTopic(const aTopic, aText: String; const aContentType: String = CS_TEXT_PLAIN; const aTransaction: String = ''; const aHeaders: TStrings = nil);
```

```cpp
void __fastcall PublishTopic(const UnicodeString aTopic, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', TStrings * const aHeaders = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `const String` | Topic name (without the `/topic/` prefix). The component builds the final destination as `/topic/aTopic` and the broker routes the message through the `amq.topic` exchange. |
| `aText` | `const String` | Message body to publish. |
| `aContentType` | `const String` | MIME content-type sent as the `content-type` header. Defaults to `text/plain`. |
| `aTransaction` | `const String` | Optional transaction identifier. When supplied, the SEND frame is buffered under the named transaction and only delivered on commit. |
| `aHeaders` | `const TStrings` | Optional application headers appended to the SEND frame; each item must be formatted as `name:value`. |

**Remarks**

The destination `/topic/name` is routed through the `amq.topic` exchange with `name` as routing key, so every subscriber bound with a matching pattern receives a copy of the message.

**Example**

```pascal
sgcRabbitMQ.PublishTopic('prices', '{"symbol":"EUR","value":1.09}', 'application/json');
```

### SubscribeQueue

Subscribes to a shared queue auto-declared by the STOMP gateway using the `/queue/name` prefix.

```pascal
procedure SubscribeQueue(const aQueue: String; const aDurable: Boolean = True; const aAutoDelete: Boolean = False; const aExclusive: Boolean = False; const aACK: TsgcSTOMPACK = ackAuto; const aOptions: TsgcWSRabbitMQSTOMP_Queue_Options = nil);
```

```cpp
void __fastcall SubscribeQueue(const UnicodeString aQueue, const bool aDurable = True, const bool aAutoDelete = False, const bool aExclusive = False, const TsgcSTOMPACK aACK = ackAuto, TsgcWSRabbitMQSTOMP_Queue_Options * const aOptions = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `const String` | Queue name (without the `/queue/` prefix). The component builds the final destination as `/queue/aQueue`; the STOMP gateway declares the queue on first use. |
| `aDurable` | `const Boolean` | If True (default), declares a durable queue that survives a broker restart. |
| `aAutoDelete` | `const Boolean` | If True, the queue is deleted automatically when the last consumer disconnects. |
| `aExclusive` | `const Boolean` | If True, the queue is restricted to the current connection and deleted on disconnect. |
| `aACK` | `const TsgcSTOMPACK` | Acknowledgement mode: `ackAuto`, `ackClient` or `ackClient-Individual`. When not `ackAuto` the application must call ACK or NACK for every received message. |
| `aOptions` | `const TsgcWSRabbitMQSTOMP_Queue_Options` | Optional RabbitMQ x-arguments (MessageTTL, Expires, MaxLength, MaxLengthBytes, DeadLetterExchange, DeadLetterRoutingKey, MaxPriority). When nil the component Queue property is used. |

**Remarks**

The `/queue/name` destination points at a shared queue managed by the STOMP gateway. All subscribers with the same queue name share message delivery (work-queue pattern). Use SubscribeQueueOutside to consume from a queue declared through AMQP or the management UI.

**Example**

```pascal
sgcRabbitMQ.SubscribeQueue('orders', True, False, False, ackClient);
```

### UnSubscribeQueue

Cancels a previous subscription registered with SubscribeQueue.

```pascal
procedure UnSubscribeQueue(const aQueue: String);
```

```cpp
void __fastcall UnSubscribeQueue(const UnicodeString aQueue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `const String` | Queue name (without the `/queue/` prefix) passed to the matching SubscribeQueue call. |

**Remarks**

Sends an UNSUBSCRIBE frame for destination `/queue/aQueue`. Pending messages already queued will follow the queue `auto-delete` and consumer-count rules configured when the queue was declared.

**Example**

```pascal
sgcRabbitMQ.UnSubscribeQueue('orders');
```

### PublishQueue

Publishes a message to a gateway-managed queue using the `/queue/name` prefix.

```pascal
procedure PublishQueue(const aQueue, aText: String; const aContentType: String = CS_TEXT_PLAIN; const aTransaction: String = ''; const aHeaders: TStrings = nil);
```

```cpp
void __fastcall PublishQueue(const UnicodeString aQueue, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', TStrings * const aHeaders = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `const String` | Queue name (without the `/queue/` prefix). The component builds the final destination as `/queue/aQueue`. |
| `aText` | `const String` | Message body to publish. |
| `aContentType` | `const String` | MIME content-type sent as the `content-type` header. Defaults to `text/plain`. |
| `aTransaction` | `const String` | Optional transaction identifier. When supplied, the SEND frame is buffered under the named transaction and only delivered on commit. |
| `aHeaders` | `const TStrings` | Optional application headers appended to the SEND frame; each item must be formatted as `name:value`. |

**Remarks**

Messages are routed through the default exchange of RabbitMQ to the shared queue `aQueue` auto-declared by the STOMP gateway. All active consumers of that queue compete for messages (work-queue pattern).

**Example**

```pascal
sgcRabbitMQ.PublishQueue('orders', 'order-42');
```

### SubscribeQueueOutside

Subscribes to a queue already declared outside STOMP (e.g. via AMQP) using the `/amq/queue/name` prefix.

```pascal
procedure SubscribeQueueOutside(const aQueue: String; const aDurable: Boolean = True; const aAutoDelete: Boolean = False; const aExclusive: Boolean = False; const aACK: TsgcSTOMPACK = ackAuto; const aOptions: TsgcWSRabbitMQSTOMP_Queue_Options = nil);
```

```cpp
void __fastcall SubscribeQueueOutside(const UnicodeString aQueue, const bool aDurable = True, const bool aAutoDelete = False, const bool aExclusive = False, const TsgcSTOMPACK aACK = ackAuto, TsgcWSRabbitMQSTOMP_Queue_Options * const aOptions = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `const String` | Name of an existing AMQP queue declared outside the STOMP gateway (for example through the management UI or by a native AMQP client). The component builds the destination as `/amq/queue/aQueue`. |
| `aDurable` | `const Boolean` | Informational flag forwarded as a header; the queue itself is not declared by this call. |
| `aAutoDelete` | `const Boolean` | Informational flag forwarded as a header; the queue itself is not declared by this call. |
| `aExclusive` | `const Boolean` | Informational flag forwarded as a header; the queue itself is not declared by this call. |
| `aACK` | `const TsgcSTOMPACK` | Acknowledgement mode: `ackAuto`, `ackClient` or `ackClient-Individual`. When not `ackAuto` the application must call ACK or NACK for every received message. |
| `aOptions` | `const TsgcWSRabbitMQSTOMP_Queue_Options` | Optional subscription-level x-arguments attached to the SUBSCRIBE frame. When nil the component Queue property is used. |

**Remarks**

Use this method when the queue has been created by an AMQP client, the RabbitMQ management UI or a policy and must not be declared by the STOMP gateway. The queue must already exist before the SUBSCRIBE frame is sent; otherwise RabbitMQ returns an ERROR.

**Example**

```pascal
sgcRabbitMQ.SubscribeQueueOutside('legacy.orders');
```

### UnSubscribeQueueOutside

Cancels a previous subscription registered with SubscribeQueueOutside.

```pascal
procedure UnSubscribeQueueOutside(const aQueue: String);
```

```cpp
void __fastcall UnSubscribeQueueOutside(const UnicodeString aQueue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `const String` | Queue name (without the `/amq/queue/` prefix) passed to the matching SubscribeQueueOutside call. |

**Remarks**

Sends an UNSUBSCRIBE frame for destination `/amq/queue/aQueue`. The queue itself is not deleted because it was declared outside the STOMP gateway.

**Example**

```pascal
sgcRabbitMQ.UnSubscribeQueueOutside('legacy.orders');
```

### PublishQueueOutside

Publishes a message to an externally declared queue using the `/amq/queue/name` prefix.

```pascal
procedure PublishQueueOutside(const aQueue, aText: String; const aContentType: String = CS_TEXT_PLAIN; const aTransaction: String = ''; const aHeaders: TStrings = nil);
```

```cpp
void __fastcall PublishQueueOutside(const UnicodeString aQueue, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', TStrings * const aHeaders = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `const String` | Name of an existing AMQP queue declared outside the STOMP gateway. The component builds the destination as `/amq/queue/aQueue`. |
| `aText` | `const String` | Message body to publish. |
| `aContentType` | `const String` | MIME content-type sent as the `content-type` header. Defaults to `text/plain`. |
| `aTransaction` | `const String` | Optional transaction identifier. When supplied, the SEND frame is buffered under the named transaction and only delivered on commit. |
| `aHeaders` | `const TStrings` | Optional application headers appended to the SEND frame; each item must be formatted as `name:value`. |

**Remarks**

Use this method to deliver messages to a queue that was declared through AMQP, the management UI or a policy. The queue must already exist; the STOMP gateway does not declare it on publish.

**Example**

```pascal
sgcRabbitMQ.PublishQueueOutside('legacy.orders', 'order-42');
```

### SubscribeTemporaryQueue

Subscribes to a unique private reply-queue using the `/temp-queue/name` prefix.

```pascal
procedure SubscribeTemporaryQueue(const aQueue, aReplyTo: String; const aDurable: Boolean = True; const aAutoDelete: Boolean = False; const aExclusive: Boolean = False; const aACK: TsgcSTOMPACK = ackAuto; const aOptions: TsgcWSRabbitMQSTOMP_Queue_Options = nil);
```

```cpp
void __fastcall SubscribeTemporaryQueue(const UnicodeString aQueue, const UnicodeString aReplyTo, const bool aDurable = True, const bool aAutoDelete = False, const bool aExclusive = False, const TsgcSTOMPACK aACK = ackAuto, TsgcWSRabbitMQSTOMP_Queue_Options * const aOptions = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `const String` | Logical identifier of the temporary queue (without the `/temp-queue/` prefix). The component builds the destination as `/temp-queue/aQueue`; RabbitMQ maps it to an exclusive, auto-delete queue unique to this connection. |
| `aReplyTo` | `const String` | Reserved for API symmetry with PublishTemporaryQueue. Currently not forwarded on SUBSCRIBE; pass an empty string if not used. |
| `aDurable` | `const Boolean` | Informational flag forwarded as a header; temporary queues are always non-durable. |
| `aAutoDelete` | `const Boolean` | Informational flag forwarded as a header; temporary queues are always auto-delete. |
| `aExclusive` | `const Boolean` | Informational flag forwarded as a header; temporary queues are always exclusive to the current connection. |
| `aACK` | `const TsgcSTOMPACK` | Acknowledgement mode: `ackAuto`, `ackClient` or `ackClient-Individual`. |
| `aOptions` | `const TsgcWSRabbitMQSTOMP_Queue_Options` | Optional RabbitMQ x-arguments. When nil the component Queue property is used. |

**Remarks**

Temporary queues implement the request-response / private-reply pattern: the client creates a queue that is unique to its session and uses it as the `reply-to` destination when publishing requests through PublishTemporaryQueue. The queue is automatically deleted when the connection closes.

**Example**

```pascal
sgcRabbitMQ.SubscribeTemporaryQueue('replies', '');
```

### UnSubscribeTemporaryQueue

Cancels a previous subscription registered with SubscribeTemporaryQueue.

```pascal
procedure UnSubscribeTemporaryQueue(const aQueue: String);
```

```cpp
void __fastcall UnSubscribeTemporaryQueue(const UnicodeString aQueue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `const String` | Temporary queue identifier (without the `/temp-queue/` prefix) passed to the matching SubscribeTemporaryQueue call. |

**Remarks**

Sends an UNSUBSCRIBE frame for destination `/temp-queue/aQueue`. The temporary queue will be auto-deleted by the broker once the connection closes even if UnSubscribeTemporaryQueue is not called.

**Example**

```pascal
sgcRabbitMQ.UnSubscribeTemporaryQueue('replies');
```

### PublishTemporaryQueue

Publishes a message to a queue and sets a `reply-to` header pointing at a `/temp-queue/name` destination.

```pascal
procedure PublishTemporaryQueue(const aQueue, aReplyTo, aText: String; const aContentType: String = CS_TEXT_PLAIN; const aTransaction: String = ''; const aHeaders: TStrings = nil);
```

```cpp
void __fastcall PublishTemporaryQueue(const UnicodeString aQueue, const UnicodeString aReplyTo, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', TStrings * const aHeaders = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `const String` | Target queue name (without the `/queue/` prefix) where the request is published. |
| `aReplyTo` | `const String` | Temporary queue identifier (without the `/temp-queue/` prefix) advertised to the responder; the component writes the full destination `/temp-queue/aReplyTo` to the `reply-to` header. |
| `aText` | `const String` | Request body to publish. |
| `aContentType` | `const String` | MIME content-type sent as the `content-type` header. Defaults to `text/plain`. |
| `aTransaction` | `const String` | Optional transaction identifier. When supplied, the SEND frame is buffered under the named transaction and only delivered on commit. |
| `aHeaders` | `const TStrings` | Optional application headers appended to the SEND frame; each item must be formatted as `name:value`. |

**Remarks**

Implements the request-response pattern: the request is routed to `/queue/aQueue` and the responder is instructed to send its reply to `/temp-queue/aReplyTo`. Combine with SubscribeTemporaryQueue to consume the response on the same connection.

**Example**

```pascal
sgcRabbitMQ.SubscribeTemporaryQueue('replies', '');
sgcRabbitMQ.PublishTemporaryQueue('rpc', 'replies', '{"op":"sum","a":1,"b":2}', 'application/json');
```

### SubscribeExchange

Subscribes directly to an exchange with an optional binding pattern using the `/exchange/name[/pattern]` prefix.

```pascal
procedure SubscribeExchange(const aName, aPattern: String; const aDurable: Boolean = True; const aAutoDelete: Boolean = False; const aExclusive: Boolean = False; const aACK: TsgcSTOMPACK = ackAuto; const aOptions: TsgcWSRabbitMQSTOMP_Queue_Options = nil);
```

```cpp
void __fastcall SubscribeExchange(const UnicodeString aName, const UnicodeString aPattern, const bool aDurable = True, const bool aAutoDelete = False, const bool aExclusive = False, const TsgcSTOMPACK aACK = ackAuto, TsgcWSRabbitMQSTOMP_Queue_Options * const aOptions = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const String` | Name of the target exchange (must already exist in RabbitMQ). |
| `aPattern` | `const String` | Optional binding pattern: a routing key for direct exchanges, a wildcard expression such as `stock.*.eur` for topic exchanges, or empty for fanout. Leave empty to bind to the exchange default. |
| `aDurable` | `const Boolean` | If True (default), declares a durable subscription queue that survives a broker restart. |
| `aAutoDelete` | `const Boolean` | If True, the subscription queue is deleted automatically when the last consumer disconnects. |
| `aExclusive` | `const Boolean` | If True, the subscription queue is restricted to the current connection and deleted on disconnect. |
| `aACK` | `const TsgcSTOMPACK` | Acknowledgement mode: `ackAuto`, `ackClient` or `ackClient-Individual`. |
| `aOptions` | `const TsgcWSRabbitMQSTOMP_Queue_Options` | Optional RabbitMQ x-arguments (MessageTTL, Expires, MaxLength, MaxLengthBytes, DeadLetterExchange, DeadLetterRoutingKey, MaxPriority). When nil the component Queue property is used. |

**Remarks**

The RabbitMQ STOMP plugin creates an anonymous queue and binds it to `aName` using `aPattern` as binding key. This form gives full control over the exchange type and routing semantics, which the topic / queue helpers hide.

**Example**

```pascal
sgcRabbitMQ.SubscribeExchange('amq.topic', 'stock.*.eur');
```

### UnSubscribeExchange

Cancels a previous subscription registered with SubscribeExchange.

```pascal
procedure UnSubscribeExchange(const aName, aPattern: String);
```

```cpp
void __fastcall UnSubscribeExchange(const UnicodeString aName, const UnicodeString aPattern);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const String` | Name of the exchange passed to the matching SubscribeExchange call. |
| `aPattern` | `const String` | Binding pattern used at subscription time. Must match exactly the value passed to SubscribeExchange; leave empty if the subscription used no pattern. |

**Remarks**

Sends an UNSUBSCRIBE frame for destination `/exchange/aName` or `/exchange/aName/aPattern` when a pattern is supplied, removing the binding created at subscription time.

**Example**

```pascal
sgcRabbitMQ.UnSubscribeExchange('amq.topic', 'stock.*.eur');
```

### PublishExchange

Publishes a message directly to an exchange with an optional routing key using the `/exchange/name[/routing-key]` prefix.

```pascal
procedure PublishExchange(const aName, aRoutingKey, aText: String; const aContentType: String = CS_TEXT_PLAIN; const aTransaction: String = ''; const aHeaders: TStrings = nil);
```

```cpp
void __fastcall PublishExchange(const UnicodeString aName, const UnicodeString aRoutingKey, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', TStrings * const aHeaders = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const String` | Name of the target exchange (must already exist in RabbitMQ). |
| `aRoutingKey` | `const String` | Optional routing key appended to the destination. Required for direct and topic exchanges; ignored for fanout. Leave empty to omit the trailing segment. |
| `aText` | `const String` | Message body to publish. |
| `aContentType` | `const String` | MIME content-type sent as the `content-type` header. Defaults to `text/plain`. |
| `aTransaction` | `const String` | Optional transaction identifier. When supplied, the SEND frame is buffered under the named transaction and only delivered on commit. |
| `aHeaders` | `const TStrings` | Optional application headers appended to the SEND frame; each item must be formatted as `name:value`. |

**Remarks**

Sends a SEND frame targeting the exchange directly, which gives full control over routing without going through `/topic` or `/queue` helpers. The exchange must exist; otherwise RabbitMQ returns an ERROR.

**Example**

```pascal
sgcRabbitMQ.PublishExchange('amq.topic', 'stock.apple.eur', '120.50');
```

### BeginTransaction

Starts a named STOMP transaction used to group SEND and ACK frames atomically.

```pascal
procedure BeginTransaction(const aTransaction: String);
```

```cpp
void __fastcall BeginTransaction(const UnicodeString aTransaction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTransaction` | `const String` | Unique identifier used to correlate subsequent SEND, ACK, NACK, COMMIT and ABORT frames that belong to the same transaction. |

**Remarks**

STOMP transactions in RabbitMQ apply to sending and acknowledging frames: every SEND, ACK or NACK carrying the same transaction header is buffered by the broker and only processed when CommitTransaction is received. AbortTransaction discards all buffered frames.

**Example**

```pascal
sgcRabbitMQ.BeginTransaction('tx-1');
sgcRabbitMQ.PublishQueue('orders', 'order-1', CS_TEXT_PLAIN, 'tx-1');
sgcRabbitMQ.PublishQueue('orders', 'order-2', CS_TEXT_PLAIN, 'tx-1');
sgcRabbitMQ.CommitTransaction('tx-1');
```

### CommitTransaction

Commits a transaction started with BeginTransaction.

```pascal
procedure CommitTransaction(const aTransaction: String);
```

```cpp
void __fastcall CommitTransaction(const UnicodeString aTransaction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTransaction` | `const String` | Identifier of the transaction previously opened with BeginTransaction. |

**Remarks**

Sends a COMMIT frame to RabbitMQ. All SEND, ACK and NACK frames previously buffered under `aTransaction` are applied atomically. After commit the transaction identifier must not be reused.

**Example**

```pascal
sgcRabbitMQ.CommitTransaction('tx-1');
```

### AbortTransaction

Rolls back a transaction started with BeginTransaction.

```pascal
procedure AbortTransaction(const aTransaction: String);
```

```cpp
void __fastcall AbortTransaction(const UnicodeString aTransaction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTransaction` | `const String` | Identifier of the transaction previously opened with BeginTransaction. |

**Remarks**

Sends an ABORT frame. Every SEND, ACK and NACK buffered under `aTransaction` is discarded and the broker will redeliver unacknowledged messages according to its redelivery policy.

**Example**

```pascal
sgcRabbitMQ.AbortTransaction('tx-1');
```

### ACK

Acknowledges consumption of a message previously received from a subscription.

```pascal
procedure ACK(const aId: string; const aTransaction: String = '');
```

```cpp
void __fastcall ACK(const UnicodeString aId, const UnicodeString aTransaction = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aId` | `const string` | Value of the `ack` header carried by the incoming MESSAGE frame; identifies the message being acknowledged. |
| `aTransaction` | `const String` | Optional transaction identifier; when supplied, the acknowledgement is included in the named transaction and only takes effect on commit. |

**Remarks**

Call ACK from the OnRabbitMQMessage handler whenever the subscription was registered with `ackClient` or `ackClient-Individual`. The `aId` argument must be the value of the `ack` header of the MESSAGE frame, not the `message-id`. Subscriptions created with `ackAuto` do not require ACK.

**Example**

```pascal
procedure TForm1.sgcRabbitMQMessage(Connection: TsgcWSConnection;
  MessageText: String; Headers: TsgcWSRabbitMQSTOMPHeadersMessage;
  Subscription: TsgcWSBrokerSTOMPSubscriptionItem);
begin
  sgcRabbitMQ.ACK(Headers.Ack);
end;
```

### NACK

Rejects a previously received message so the broker can requeue or dead-letter it.

```pascal
procedure NACK(const aId: string; const aTransaction: String = '');
```

```cpp
void __fastcall NACK(const UnicodeString aId, const UnicodeString aTransaction = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aId` | `const string` | Value of the `ack` header carried by the incoming MESSAGE frame; identifies the message being rejected. |
| `aTransaction` | `const String` | Optional transaction identifier; when supplied, the rejection is included in the named transaction and only takes effect on commit. |

**Remarks**

NACK is the negative counterpart of ACK and tells RabbitMQ the message was not consumed successfully. Depending on the queue configuration the broker will requeue the message for redelivery or route it to the configured dead-letter exchange. Only valid for subscriptions created with `ackClient` or `ackClient-Individual`.

**Example**

```pascal
procedure TForm1.sgcRabbitMQMessage(Connection: TsgcWSConnection;
  MessageText: String; Headers: TsgcWSRabbitMQSTOMPHeadersMessage;
  Subscription: TsgcWSBrokerSTOMPSubscriptionItem);
begin
  if not ProcessMessage(MessageText) then
    sgcRabbitMQ.NACK(Headers.Ack);
end;
```

### Disconnect

Sends a DISCONNECT frame and closes the STOMP session with the RabbitMQ broker.

```pascal
procedure Disconnect(const aGraceful: Boolean = True);
```

```cpp
void __fastcall Disconnect(const bool aGraceful = True);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGraceful` | `const Boolean` | If True (default) a DISCONNECT frame with a receipt header is sent and the component waits for the broker RECEIPT confirming that all previous frames were processed before closing the socket. If False the WebSocket is closed immediately. |

**Remarks**

Use a graceful disconnect to guarantee that any pending SEND or ACK frames have been received by RabbitMQ before the TCP connection is torn down. After Disconnect returns the OnRabbitMQDisconnected event is fired.

**Example**

```pascal
sgcRabbitMQ.Disconnect;
```

### WriteData

Writes raw text or stream data over the underlying WebSocket connection.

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
| `aText` | `const String` | Raw payload to send as a text WebSocket frame. The STOMP layer is bypassed, so the caller is responsible for producing a valid STOMP frame when one is required. |
| `aStream` | `TStream` | Binary source to send. The stream is read starting at its current position. |
| `aSize` | `Integer` | Number of bytes to send from the stream. When 0 (default) the component sends from the current position until the end of the stream. |
| `aStreaming` | `const TwsStreaming` | Fragmentation mode: `stmNone` sends a single binary frame; other values split the payload into a sequence of continuation frames, useful for very large streams. |

**Remarks**

Low-level escape hatch used to send text payloads that the STOMP layer does not model directly (custom frames, diagnostics, etc.). Prefer the Publish* / Subscribe* helpers for regular STOMP traffic.

Binary overload intended for low-level transport scenarios (file transfer, custom binary protocols layered on top of the same WebSocket connection). The STOMP layer is bypassed.

**Example**

```pascal
sgcRabbitMQ.WriteData('custom-frame');
```

```pascal
var
  oStream: TFileStream;
begin
  oStream := TFileStream.Create('payload.bin', fmOpenRead);
  try
    sgcRabbitMQ.WriteData(oStream, 0, stmNone);
  finally
    oStream.Free;
  end;
end;
```

