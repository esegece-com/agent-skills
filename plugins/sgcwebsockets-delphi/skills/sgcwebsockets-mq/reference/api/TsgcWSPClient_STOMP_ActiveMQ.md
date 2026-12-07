# TsgcWSPClient_STOMP_ActiveMQ

unit: sgcWebSocket_Protocols
Edition: Standard

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
function GetSubscriptionByName(const aName: String) : TsgcWSBrokerSTOMPSubscriptionItem;
function GetSubscriptionById(const aId: String) : TsgcWSBrokerSTOMPSubscriptionItem;
procedure BeginTransaction(const aTransaction: String);
procedure CommitTransaction(const aTransaction: String);
procedure AbortTransaction(const aTransaction: String);
procedure ACK(const aId: string; const aTransaction: String = '');
procedure NACK(const aId: string; const aTransaction: String = '');
procedure Disconnect(const aGraceful: Boolean = True);
procedure ACKEx(const aId, aSubscription: string; const aTransaction: String = '');
procedure NACKEx(const aId, aSubscription: string; const aTransaction: String = '');
procedure WriteData(const aText: String);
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

