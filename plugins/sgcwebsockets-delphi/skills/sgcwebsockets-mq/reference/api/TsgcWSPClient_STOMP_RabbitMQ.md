# TsgcWSPClient_STOMP_RabbitMQ

unit: sgcWebSocket_Protocols
Edition: Standard

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Client` |  | `__property Client;` | References the TsgcWebSocketClient that carries STOMP frames to RabbitMQ's Web-STOMP plugin on port 15674. |
| `Broker` |  | `__property Broker;` | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `Authentication` |  | `__property Authentication;` | Sends `login` and `passcode` headers in the STOMP CONNECT frame to authenticate the client against the RabbitMQ Web-STOMP plugin. |
| `HeartBeat` |  | `__property HeartBeat;` | Negotiates the STOMP 1.1/1.2 `heart-beat` header so the client and RabbitMQ exchange keep-alive newlines and detect silent drops. |
| `Versions: TsgcWSSTOMPVersion_Options` | [TsgcWSSTOMPVersion_Options](../types/TsgcWSSTOMPVersion_Options.md) | `__property TsgcWSSTOMPVersion_Options * Versions;` | Selects which STOMP wire versions (1.0, 1.1, 1.2) are offered to RabbitMQ in the WebSocket subprotocol list and the CONNECT `accept-version` header. |
| `Options` |  | `__property Options;` | Extra STOMP-level settings sent in the CONNECT frame, such as the RabbitMQ virtual host used to select the broker logical namespace. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Unique identifier that binds this STOMP RabbitMQ subprotocol instance to its WebSocket or broker connection. |
| `Version` |  | `__property Version;` | Read-only string with the sgcWebSockets build version of the STOMP RabbitMQ subprotocol component. |
| `Queue: TsgcWSRabbitMQSTOMP_Queue_Options` | [TsgcWSRabbitMQSTOMP_Queue_Options](../types/TsgcWSRabbitMQSTOMP_Queue_Options.md) | `__property TsgcWSRabbitMQSTOMP_Queue_Options * Queue;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnRabbitMQConnected: TsgcWSRabbitMQSTOMPConnectedEvent` | [TsgcWSRabbitMQSTOMPConnectedEvent](../types/TsgcWSRabbitMQSTOMPConnectedEvent.md) | `__property TsgcWSRabbitMQSTOMPConnectedEvent OnRabbitMQConnected;` | Fires after the RabbitMQ broker answers the CONNECT frame with a CONNECTED frame; exposes the negotiated session via a typed Headers object. |
| `OnRabbitMQMessage: TsgcWSRabbitMQSTOMPMessageEvent` | [TsgcWSRabbitMQSTOMPMessageEvent](../types/TsgcWSRabbitMQSTOMPMessageEvent.md) | `__property TsgcWSRabbitMQSTOMPMessageEvent OnRabbitMQMessage;` | Fires when a MESSAGE frame is received for an active RabbitMQ subscription; delivers the body, the typed Headers and the originating Subscription item. |
| `OnRabbitMQReceipt: TsgcWSRabbitMQSTOMPReceiptEvent` | [TsgcWSRabbitMQSTOMPReceiptEvent](../types/TsgcWSRabbitMQSTOMPReceiptEvent.md) | `__property TsgcWSRabbitMQSTOMPReceiptEvent OnRabbitMQReceipt;` | Fires when a RECEIPT frame is received, confirming that a prior client frame requesting a receipt has been processed by RabbitMQ. |
| `OnRabbitMQError: TsgcWSRabbitMQSTOMPErrorEvent` | [TsgcWSRabbitMQSTOMPErrorEvent](../types/TsgcWSRabbitMQSTOMPErrorEvent.md) | `__property TsgcWSRabbitMQSTOMPErrorEvent OnRabbitMQError;` | Fires when an ERROR frame is received from the RabbitMQ broker; delivers the error message and the full ERROR Headers. |
| `OnRabbitMQDisconnected: TsgcWSRabbitMQDisconnectedEvent` | [TsgcWSRabbitMQDisconnectedEvent](../types/TsgcWSRabbitMQDisconnectedEvent.md) | `__property TsgcWSRabbitMQDisconnectedEvent OnRabbitMQDisconnected;` | Fires when the RabbitMQ STOMP session is closed; reports the underlying WebSocket close code. |
| `OnRabbitMQPing: TsgcWSRabbitMQPingEvent` | [TsgcWSRabbitMQPingEvent](../types/TsgcWSRabbitMQPingEvent.md) | `__property TsgcWSRabbitMQPingEvent OnRabbitMQPing;` | Fires when a heart-beat (single newline) is exchanged with the RabbitMQ broker; reports direction and timestamps of the last exchange. |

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
```

C++Builder

```cpp
void __fastcall SubscribeEx(const UnicodeString aDestination, const bool aDurable = True, const bool aAutoDelete = False, const bool aExclusive = False, const TsgcSTOMPACK * aACK = ackAuto, const TsgcWSRabbitMQSTOMP_Queue_Options * aOptions = nil);
void __fastcall PublishEx(const UnicodeString aDestination, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', const TStrings * aHeaders = nil);
void __fastcall UnSubscribeEx(const UnicodeString aDestination);
void __fastcall SubscribeTopic(const UnicodeString aTopic, const bool aDurable = True, const bool aAutoDelete = False, const bool aExclusive = False, const TsgcSTOMPACK * aACK = ackAuto, const TsgcWSRabbitMQSTOMP_Queue_Options * aOptions = nil);
void __fastcall UnSubscribeTopic(const UnicodeString aTopic);
void __fastcall PublishTopic(const UnicodeString aTopic, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', const TStrings * aHeaders = nil);
void __fastcall SubscribeQueue(const UnicodeString aQueue, const bool aDurable = True, const bool aAutoDelete = False, const bool aExclusive = False, const TsgcSTOMPACK * aACK = ackAuto, const TsgcWSRabbitMQSTOMP_Queue_Options * aOptions = nil);
void __fastcall UnSubscribeQueue(const UnicodeString aQueue);
void __fastcall PublishQueue(const UnicodeString aQueue, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', const TStrings * aHeaders = nil);
void __fastcall SubscribeQueueOutside(const UnicodeString aQueue, const bool aDurable = True, const bool aAutoDelete = False, const bool aExclusive = False, const TsgcSTOMPACK * aACK = ackAuto, const TsgcWSRabbitMQSTOMP_Queue_Options * aOptions = nil);
void __fastcall UnSubscribeQueueOutside(const UnicodeString aQueue);
void __fastcall PublishQueueOutside(const UnicodeString aQueue, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', const TStrings * aHeaders = nil);
void __fastcall SubscribeTemporaryQueue(const UnicodeString aQueue, const UnicodeString aReplyTo, const bool aDurable = True, const bool aAutoDelete = False, const bool aExclusive = False, const TsgcSTOMPACK * aACK = ackAuto, const TsgcWSRabbitMQSTOMP_Queue_Options * aOptions = nil);
void __fastcall UnSubscribeTemporaryQueue(const UnicodeString aQueue);
void __fastcall PublishTemporaryQueue(const UnicodeString aQueue, const UnicodeString aReplyTo, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', const TStrings * aHeaders = nil);
void __fastcall SubscribeExchange(const UnicodeString aName, const UnicodeString aPattern, const bool aDurable = True, const bool aAutoDelete = False, const bool aExclusive = False, const TsgcSTOMPACK * aACK = ackAuto, const TsgcWSRabbitMQSTOMP_Queue_Options * aOptions = nil);
void __fastcall UnSubscribeExchange(const UnicodeString aName, const UnicodeString aPattern);
void __fastcall PublishExchange(const UnicodeString aName, const UnicodeString aRoutingKey, const UnicodeString aText, const UnicodeString aContentType = CS_TEXT_PLAIN, const UnicodeString aTransaction = '', const TStrings * aHeaders = nil);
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

