# TsgcWSPClient_STOMP_ActiveMQ

unit: sgcWebSocket_Protocols
Edition: Standard

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | `__property TsgcWSComponent_WSClient * Client;` | References the TsgcWebSocketClient that carries STOMP frames to the ActiveMQ broker when connecting over WebSockets. |
| `Broker: TsgcWSProtocol_Broker_Client` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | `__property TsgcWSProtocol_Broker_Client * Broker;` | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `Authentication: TsgcWSSTOMPAuthentication_Options` | [TsgcWSSTOMPAuthentication_Options](../types/TsgcWSSTOMPAuthentication_Options.md) | `__property TsgcWSSTOMPAuthentication_Options * Authentication;` | Sends `login` and `passcode` headers in the STOMP CONNECT frame to authenticate the client against the ActiveMQ broker. |
| `HeartBeat: TsgcWSSTOMPHeartBeat_Options` | [TsgcWSSTOMPHeartBeat_Options](../types/TsgcWSSTOMPHeartBeat_Options.md) | `__property TsgcWSSTOMPHeartBeat_Options * HeartBeat;` | Negotiates the STOMP 1.1/1.2 `heart-beat` header so the client and the ActiveMQ broker exchange keep-alive newlines and detect silent drops. |
| `Versions: TsgcWSSTOMPVersion_Options` | [TsgcWSSTOMPVersion_Options](../types/TsgcWSSTOMPVersion_Options.md) | `__property TsgcWSSTOMPVersion_Options * Versions;` | Selects which STOMP wire versions (1.0, 1.1, 1.2) are offered to the ActiveMQ broker in the WebSocket subprotocol list and the CONNECT `accept-version` header. |
| `Options: TsgcWSSTOMP_Options` | [TsgcWSSTOMP_Options](../types/TsgcWSSTOMP_Options.md) | `__property TsgcWSSTOMP_Options * Options;` | Generic STOMP-level settings sent in the CONNECT frame, such as the virtual host header. For ActiveMQ-specific JMS extensions use ActiveMQ_Options. |
| `ActiveMQ_Options: TsgcWSActiveMQSTOMP_Options` | [TsgcWSActiveMQSTOMP_Options](../types/TsgcWSActiveMQSTOMP_Options.md) | `__property TsgcWSActiveMQSTOMP_Options * ActiveMQ_Options;` | ActiveMQ-specific STOMP extensions added to the CONNECT frame, such as the durable `activemq.client-id` required to resume durable topic subscriptions. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Unique identifier that binds this ActiveMQ STOMP subprotocol instance to its WebSocket or broker connection. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets build version of the ActiveMQ STOMP subprotocol component. |
| `Queue: TsgcWSActiveMQSTOMP_Queue_Options` | [TsgcWSActiveMQSTOMP_Queue_Options](../types/TsgcWSActiveMQSTOMP_Queue_Options.md) | `__property TsgcWSActiveMQSTOMP_Queue_Options * Queue;` |  |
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
| `OnActiveMQConnected: TsgcWSActiveMQSTOMPConnectedEvent` | [TsgcWSActiveMQSTOMPConnectedEvent](../types/TsgcWSActiveMQSTOMPConnectedEvent.md) | `__property TsgcWSActiveMQSTOMPConnectedEvent OnActiveMQConnected;` | Fires after the ActiveMQ broker answers the CONNECT frame with a CONNECTED frame; exposes the negotiated session via a typed Headers object. |
| `OnActiveMQMessage: TsgcWSActiveMQSTOMPMessageEvent` | [TsgcWSActiveMQSTOMPMessageEvent](../types/TsgcWSActiveMQSTOMPMessageEvent.md) | `__property TsgcWSActiveMQSTOMPMessageEvent OnActiveMQMessage;` | Fires when a MESSAGE frame is received for an active ActiveMQ subscription; delivers the body, the typed Headers and the originating Subscription item. |
| `OnActiveMQReceipt: TsgcWSActiveMQSTOMPReceiptEvent` | [TsgcWSActiveMQSTOMPReceiptEvent](../types/TsgcWSActiveMQSTOMPReceiptEvent.md) | `__property TsgcWSActiveMQSTOMPReceiptEvent OnActiveMQReceipt;` | Fires when a RECEIPT frame is received, confirming that a prior client frame requesting a receipt has been processed by ActiveMQ. |
| `OnActiveMQError: TsgcWSActiveMQSTOMPErrorEvent` | [TsgcWSActiveMQSTOMPErrorEvent](../types/TsgcWSActiveMQSTOMPErrorEvent.md) | `__property TsgcWSActiveMQSTOMPErrorEvent OnActiveMQError;` | Fires when an ERROR frame is received from the ActiveMQ broker; delivers the error message and the full ERROR Headers. |
| `OnActiveMQDisconnected: TsgcWSActiveMQDisconnectedEvent` | [TsgcWSActiveMQDisconnectedEvent](../types/TsgcWSActiveMQDisconnectedEvent.md) | `__property TsgcWSActiveMQDisconnectedEvent OnActiveMQDisconnected;` | Fires when the ActiveMQ STOMP session is closed; reports the underlying WebSocket close code. |
| `OnActiveMQPing: TsgcWSActiveMQPingEvent` | [TsgcWSActiveMQPingEvent](../types/TsgcWSActiveMQPingEvent.md) | `__property TsgcWSActiveMQPingEvent OnActiveMQPing;` | Fires when a heart-beat (single newline) is exchanged with the ActiveMQ broker; reports direction and timestamps of the last exchange. |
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
procedure SubscribeEx(const aDestination: String; const aDurable: Boolean = True; const aExclusive: Boolean = False; const aACK: TsgcSTOMPACK = ackAuto; const aOptions: TsgcWSActiveMQSTOMP_Queue_Options = nil);
procedure PublishEx(const aDestination, aText: String; const aContentType: String = CS_TEXT_PLAIN; const aTransaction: String = ''; const aOptions: TsgcWSActiveMQSTOMP_Message_Options = nil);
procedure UnSubscribeEx(const aDestination: String);
procedure SubscribeTopic(const aTopic: String; const aDurable: Boolean = True; const aExclusive: Boolean = False; const aACK: TsgcSTOMPACK = ackAuto; const aOptions: TsgcWSActiveMQSTOMP_Queue_Options = nil);
procedure UnSubscribeTopic(const aTopic: String);
procedure PublishTopic(const aTopic, aText: String; const aContentType: String = CS_TEXT_PLAIN; const aTransaction: String = ''; const aOptions: TsgcWSActiveMQSTOMP_Message_Options = nil);
procedure SubscribeQueue(const aQueue: String; const aDurable: Boolean = True; const aExclusive: Boolean = False; const aACK: TsgcSTOMPACK = ackAuto; const aOptions: TsgcWSActiveMQSTOMP_Queue_Options = nil);
procedure UnSubscribeQueue(const aQueue: String);
procedure PublishQueue(const aQueue, aText: String; const aContentType: String = CS_TEXT_PLAIN; const aTransaction: String = ''; const aOptions: TsgcWSActiveMQSTOMP_Message_Options = nil);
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
void __fastcall SubscribeEx(const UnicodeString aDestination, const bool aDurable = True, const bool aExclusive = False, const TsgcSTOMPACK aACK = ackAuto, TsgcWSActiveMQSTOMP_Queue_Options * const aOptions = nil);
void __fastcall PublishEx(const UnicodeString aDestination, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', TsgcWSActiveMQSTOMP_Message_Options * const aOptions = nil);
void __fastcall UnSubscribeEx(const UnicodeString aDestination);
void __fastcall SubscribeTopic(const UnicodeString aTopic, const bool aDurable = True, const bool aExclusive = False, const TsgcSTOMPACK aACK = ackAuto, TsgcWSActiveMQSTOMP_Queue_Options * const aOptions = nil);
void __fastcall UnSubscribeTopic(const UnicodeString aTopic);
void __fastcall PublishTopic(const UnicodeString aTopic, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', TsgcWSActiveMQSTOMP_Message_Options * const aOptions = nil);
void __fastcall SubscribeQueue(const UnicodeString aQueue, const bool aDurable = True, const bool aExclusive = False, const TsgcSTOMPACK aACK = ackAuto, TsgcWSActiveMQSTOMP_Queue_Options * const aOptions = nil);
void __fastcall UnSubscribeQueue(const UnicodeString aQueue);
void __fastcall PublishQueue(const UnicodeString aQueue, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', TsgcWSActiveMQSTOMP_Message_Options * const aOptions = nil);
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
| `SubscribeEx` | Subscribes to an arbitrary STOMP destination using a full ActiveMQ header collection. |
| `PublishEx` | Sends a message to an arbitrary STOMP destination using a full ActiveMQ header collection. |
| `UnSubscribeEx` | Removes a subscription previously opened with SubscribeEx. |
| `SubscribeTopic` | Subscribes to an ActiveMQ topic, prefixing the destination with /topic/. |
| `UnSubscribeTopic` | Removes a previous topic subscription. |
| `PublishTopic` | Publishes a message to an ActiveMQ topic. |
| `SubscribeQueue` | Subscribes to an ActiveMQ queue, prefixing the destination with /queue/. |
| `UnSubscribeQueue` | Removes a previous queue subscription. |
| `PublishQueue` | Publishes a message to an ActiveMQ queue. |
| `BeginTransaction` | Sends a BEGIN frame starting a new transaction identified by the supplied id. |
| `CommitTransaction` | Sends a COMMIT frame committing all sends and acks in the transaction. |
| `AbortTransaction` | Sends an ABORT frame rolling back the transaction in progress. |
| `ACK` | Sends an ACK frame acknowledging the successful consumption of a message. |
| `NACK` | Sends a NACK frame telling the server the message was not consumed. |
| `Disconnect` | Sends a DISCONNECT frame to gracefully shut down the ActiveMQ STOMP session. |
| `WriteData` | Low-level write of a raw STOMP frame or stream over the WebSocket connection. |

## Method details

### SubscribeEx

Subscribes to an arbitrary STOMP destination using a full ActiveMQ header collection.

```pascal
procedure SubscribeEx(const aDestination: String; const aDurable: Boolean = True; const aExclusive: Boolean = False; const aACK: TsgcSTOMPACK = ackAuto; const aOptions: TsgcWSActiveMQSTOMP_Queue_Options = nil);
```

```cpp
void __fastcall SubscribeEx(const UnicodeString aDestination, const bool aDurable = True, const bool aExclusive = False, const TsgcSTOMPACK aACK = ackAuto, TsgcWSActiveMQSTOMP_Queue_Options * const aOptions = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDestination` | `const String` | Fully-qualified ActiveMQ destination written as-is to the destination header (for example /topic/prices, /queue/orders or a composite destination). |
| `aDurable` | `const Boolean` | When True the subscription is registered as durable so ActiveMQ retains messages while the client is offline; requires a stable client-id. |
| `aExclusive` | `const Boolean` | When True requests an ActiveMQ exclusive consumer so only this client receives messages from the destination at a time. |
| `aACK` | `const TsgcSTOMPACK` | Acknowledgement mode (ackAuto, ackClient or ackClientIndividual) used on the SUBSCRIBE frame; governs when ACK/NACK must be issued. |
| `aOptions` | `const TsgcWSActiveMQSTOMP_Queue_Options` | Optional ActiveMQ header collection (selector, prefetch-size, retroactive and custom headers) added to the SUBSCRIBE frame. |

**Remarks**

Low-level subscribe that does not apply any prefix to aDestination and accepts the full ActiveMQ header collection via aOptions. Use this when the destination is already formatted (for example composite destinations, virtual topics or advisory channels) or when SubscribeTopic/SubscribeQueue are not flexible enough.

**Example**

```pascal
oActiveMQ.SubscribeEx('/topic/VirtualTopic.orders');
```

### PublishEx

Sends a message to an arbitrary STOMP destination using a full ActiveMQ header collection.

```pascal
procedure PublishEx(const aDestination, aText: String; const aContentType: String = CS_TEXT_PLAIN; const aTransaction: String = ''; const aOptions: TsgcWSActiveMQSTOMP_Message_Options = nil);
```

```cpp
void __fastcall PublishEx(const UnicodeString aDestination, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', TsgcWSActiveMQSTOMP_Message_Options * const aOptions = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDestination` | `const String` | Fully-qualified ActiveMQ destination written as-is to the destination header (for example /topic/prices, /queue/orders or a composite destination). |
| `aText` | `const String` | Message body written verbatim to the SEND frame. |
| `aContentType` | `const String` | Value of the content-type header; defaults to text/plain. Use application/json, application/octet-stream, etc. for other payloads. |
| `aTransaction` | `const String` | Optional transaction id previously opened with BeginTransaction; when set the SEND is buffered on the broker until CommitTransaction. |
| `aOptions` | `const TsgcWSActiveMQSTOMP_Message_Options` | Optional JMS/ActiveMQ message headers (CorrelationId, Expires, JMSXGroupID, Persistent, Priority, ReplyTo and custom entries) added to the SEND frame. |

**Remarks**

Low-level publish that does not apply any prefix to aDestination and accepts the full ActiveMQ message options via aOptions. Use this when the destination is already formatted (for example composite destinations, virtual topics or advisory channels) or when the richer JMS header semantics of TsgcWSActiveMQSTOMP_Message_Options are required.

**Example**

```pascal
oActiveMQ.PublishEx('/queue/orders', '{"id":42}', 'application/json');
```

### UnSubscribeEx

Removes a subscription previously opened with SubscribeEx.

```pascal
procedure UnSubscribeEx(const aDestination: String);
```

```cpp
void __fastcall UnSubscribeEx(const UnicodeString aDestination);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDestination` | `const String` | Destination string originally supplied to SubscribeEx, written as-is into the UNSUBSCRIBE frame. |

**Remarks**

Sends an UNSUBSCRIBE frame for a destination that was opened with SubscribeEx. No prefix is applied, so the caller must pass the same string used when subscribing. After the broker processes the frame no more MESSAGE frames are delivered on that subscription.

**Example**

```pascal
oActiveMQ.UnSubscribeEx('/topic/VirtualTopic.orders');
```

### SubscribeTopic

Subscribes to an ActiveMQ topic, prefixing the destination with /topic/.

```pascal
procedure SubscribeTopic(const aTopic: String; const aDurable: Boolean = True; const aExclusive: Boolean = False; const aACK: TsgcSTOMPACK = ackAuto; const aOptions: TsgcWSActiveMQSTOMP_Queue_Options = nil);
```

```cpp
void __fastcall SubscribeTopic(const UnicodeString aTopic, const bool aDurable = True, const bool aExclusive = False, const TsgcSTOMPACK aACK = ackAuto, TsgcWSActiveMQSTOMP_Queue_Options * const aOptions = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `const String` | Topic name without the /topic/ prefix; the component prepends it before sending the SUBSCRIBE frame. |
| `aDurable` | `const Boolean` | When True the subscription is registered as durable so ActiveMQ retains messages while the client is offline; requires a stable client-id. |
| `aExclusive` | `const Boolean` | When True requests an ActiveMQ exclusive consumer so only this client receives messages from the topic at a time. |
| `aACK` | `const TsgcSTOMPACK` | Acknowledgement mode (ackAuto, ackClient or ackClientIndividual) used on the SUBSCRIBE frame; governs when ACK/NACK must be issued. |
| `aOptions` | `const TsgcWSActiveMQSTOMP_Queue_Options` | Optional ActiveMQ header collection (selector, prefetch-size, retroactive and custom headers) added to the SUBSCRIBE frame. |

**Remarks**

Helper over SubscribeEx that targets an ActiveMQ topic: the destination header is built as /topic/ + aTopic. Every MESSAGE frame arriving on the subscription is surfaced by the OnActiveMQMessage event. Use UnSubscribeTopic to cancel the subscription with the same topic name.

**Example**

```pascal
oActiveMQ.SubscribeTopic('prices');
```

### UnSubscribeTopic

Removes a previous topic subscription.

```pascal
procedure UnSubscribeTopic(const aTopic: String);
```

```cpp
void __fastcall UnSubscribeTopic(const UnicodeString aTopic);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `const String` | Topic name originally passed to SubscribeTopic (without the /topic/ prefix). |

**Remarks**

Sends an UNSUBSCRIBE frame with destination /topic/ + aTopic so the ActiveMQ broker stops delivering messages for that topic to this client. No additional MESSAGE frames are received on the subscription once the broker has processed the request.

**Example**

```pascal
oActiveMQ.UnSubscribeTopic('prices');
```

### PublishTopic

Publishes a message to an ActiveMQ topic.

```pascal
procedure PublishTopic(const aTopic, aText: String; const aContentType: String = CS_TEXT_PLAIN; const aTransaction: String = ''; const aOptions: TsgcWSActiveMQSTOMP_Message_Options = nil);
```

```cpp
void __fastcall PublishTopic(const UnicodeString aTopic, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', TsgcWSActiveMQSTOMP_Message_Options * const aOptions = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `const String` | Topic name without the /topic/ prefix; the component prepends it before sending the SEND frame. |
| `aText` | `const String` | Message body written verbatim to the SEND frame. |
| `aContentType` | `const String` | Value of the content-type header; defaults to text/plain. Use application/json, application/octet-stream, etc. for other payloads. |
| `aTransaction` | `const String` | Optional transaction id previously opened with BeginTransaction; when set the SEND is buffered on the broker until CommitTransaction. |
| `aOptions` | `const TsgcWSActiveMQSTOMP_Message_Options` | Optional JMS/ActiveMQ message headers (CorrelationId, Expires, JMSXGroupID, Persistent, Priority, ReplyTo and custom entries) added to the SEND frame. |

**Remarks**

Helper over PublishEx that targets an ActiveMQ topic: the destination header is built as /topic/ + aTopic. All connected subscribers of the topic receive the message, with durable subscribers also getting messages that arrived while they were offline.

**Example**

```pascal
oActiveMQ.PublishTopic('prices', 'AAPL 193.42');
```

### SubscribeQueue

Subscribes to an ActiveMQ queue, prefixing the destination with /queue/.

```pascal
procedure SubscribeQueue(const aQueue: String; const aDurable: Boolean = True; const aExclusive: Boolean = False; const aACK: TsgcSTOMPACK = ackAuto; const aOptions: TsgcWSActiveMQSTOMP_Queue_Options = nil);
```

```cpp
void __fastcall SubscribeQueue(const UnicodeString aQueue, const bool aDurable = True, const bool aExclusive = False, const TsgcSTOMPACK aACK = ackAuto, TsgcWSActiveMQSTOMP_Queue_Options * const aOptions = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `const String` | Queue name without the /queue/ prefix; the component prepends it before sending the SUBSCRIBE frame. |
| `aDurable` | `const Boolean` | When True the subscription is registered as durable so ActiveMQ retains messages while the client is offline; requires a stable client-id. |
| `aExclusive` | `const Boolean` | When True requests an ActiveMQ exclusive consumer so only this client receives messages from the queue at a time. |
| `aACK` | `const TsgcSTOMPACK` | Acknowledgement mode (ackAuto, ackClient or ackClientIndividual) used on the SUBSCRIBE frame; governs when ACK/NACK must be issued. |
| `aOptions` | `const TsgcWSActiveMQSTOMP_Queue_Options` | Optional ActiveMQ header collection (selector, prefetch-size, retroactive and custom headers) added to the SUBSCRIBE frame. |

**Remarks**

Helper over SubscribeEx that targets an ActiveMQ queue: the destination header is built as /queue/ + aQueue. Queue semantics mean each message is delivered to a single consumer, so competing-consumer patterns are supported by subscribing multiple clients to the same queue. Use UnSubscribeQueue to cancel the subscription with the same queue name.

**Example**

```pascal
oActiveMQ.SubscribeQueue('orders');
```

### UnSubscribeQueue

Removes a previous queue subscription.

```pascal
procedure UnSubscribeQueue(const aQueue: String);
```

```cpp
void __fastcall UnSubscribeQueue(const UnicodeString aQueue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `const String` | Queue name originally passed to SubscribeQueue (without the /queue/ prefix). |

**Remarks**

Sends an UNSUBSCRIBE frame with destination /queue/ + aQueue so the ActiveMQ broker stops delivering messages for that queue to this client. Any messages still held for the subscription remain in the queue for other consumers.

**Example**

```pascal
oActiveMQ.UnSubscribeQueue('orders');
```

### PublishQueue

Publishes a message to an ActiveMQ queue.

```pascal
procedure PublishQueue(const aQueue, aText: String; const aContentType: String = CS_TEXT_PLAIN; const aTransaction: String = ''; const aOptions: TsgcWSActiveMQSTOMP_Message_Options = nil);
```

```cpp
void __fastcall PublishQueue(const UnicodeString aQueue, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', TsgcWSActiveMQSTOMP_Message_Options * const aOptions = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueue` | `const String` | Queue name without the /queue/ prefix; the component prepends it before sending the SEND frame. |
| `aText` | `const String` | Message body written verbatim to the SEND frame. |
| `aContentType` | `const String` | Value of the content-type header; defaults to text/plain. Use application/json, application/octet-stream, etc. for other payloads. |
| `aTransaction` | `const String` | Optional transaction id previously opened with BeginTransaction; when set the SEND is buffered on the broker until CommitTransaction. |
| `aOptions` | `const TsgcWSActiveMQSTOMP_Message_Options` | Optional JMS/ActiveMQ message headers (CorrelationId, Expires, JMSXGroupID, Persistent, Priority, ReplyTo and custom entries) added to the SEND frame. |

**Remarks**

Helper over PublishEx that targets an ActiveMQ queue: the destination header is built as /queue/ + aQueue. The message is delivered to exactly one connected consumer following ActiveMQ queue semantics; if no consumer is attached the broker stores the message until one becomes available (assuming persistent storage).

**Example**

```pascal
oActiveMQ.PublishQueue('orders', '{"id":42}', 'application/json');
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

STOMP transactions group SEND and ACK/NACK operations so they are processed atomically by the ActiveMQ broker. After BeginTransaction, pass the same id in the aTransaction parameter of PublishEx, PublishTopic, PublishQueue, ACK or NACK; nothing is visible to other subscribers until CommitTransaction is called. Invoke AbortTransaction to discard all buffered operations.

**Example**

```pascal
oActiveMQ.BeginTransaction('tx-1');
oActiveMQ.PublishQueue('orders', 'msg-1', 'text/plain', 'tx-1');
oActiveMQ.PublishQueue('orders', 'msg-2', 'text/plain', 'tx-1');
oActiveMQ.CommitTransaction('tx-1');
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

Finalises a transaction previously opened with BeginTransaction. The ActiveMQ broker applies every SEND, ACK and NACK that carried this transaction id as a single atomic unit; subscribers only see the published messages after the commit succeeds. Once committed the id is consumed and cannot be reused without a new BeginTransaction.

**Example**

```pascal
oActiveMQ.CommitTransaction('tx-1');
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

Discards every SEND, ACK and NACK that carried this transaction id since BeginTransaction was called. The ActiveMQ broker releases any resources held for the transaction and the associated messages are not delivered to other subscribers. Call this when an application error makes the batch of operations invalid.

**Example**

```pascal
oActiveMQ.AbortTransaction('tx-1');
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
procedure TForm1.oActiveMQMessage(Sender: TObject; aConnection: TsgcWSConnection; const aMessage: TsgcSTOMPMessage);
begin
  oActiveMQ.ACK(aMessage.Ack);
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

NACK is the opposite of ACK: it informs the ActiveMQ broker the message could not be processed so it can redeliver or dead-letter it. Only valid on subscriptions opened with ackClient or ackClientIndividual. Broker-specific behaviour (redelivery count, DLQ routing) depends on the ActiveMQ server configuration. When aTransaction is supplied the NACK is deferred until CommitTransaction.

**Example**

```pascal
oActiveMQ.NACK(aMessage.Ack);
```

### Disconnect

Sends a DISCONNECT frame to gracefully shut down the ActiveMQ STOMP session.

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

A graceful DISCONNECT lets ActiveMQ guarantee that all previously sent frames have been processed before the connection is torn down, which is important when the last operation was a SEND that must not be lost. Use aGraceful := False only when an abrupt close is acceptable (for example during application shutdown after a fatal error).

**Example**

```pascal
oActiveMQ.Disconnect;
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

Bypasses the Publish/Subscribe/ACK helpers and writes the supplied text directly to the transport. Use only when ActiveMQ requires a non-standard frame or when replaying a captured frame; no validation is performed on the content.

Stream overload for sending large payloads without loading them into a string first. Useful for relaying pre-built frames or large binary bodies. The aStreaming parameter lets the caller drive a multi-frame WebSocket message manually, which is required by some ActiveMQ configurations when the payload exceeds the negotiated maximum frame size.

**Example**

```pascal
oActiveMQ.WriteData('SEND' + #10 + 'destination:/queue/foo' + #10 + #10 + 'hello' + #0);
```

```pascal
oStream := TFileStream.Create('frame.bin', fmOpenRead);
try
  oActiveMQ.WriteData(oStream);
finally
  oStream.Free;
end;
```

