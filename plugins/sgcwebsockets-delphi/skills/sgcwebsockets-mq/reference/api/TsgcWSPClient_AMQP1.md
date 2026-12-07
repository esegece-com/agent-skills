# TsgcWSPClient_AMQP1

unit: sgcWebSocket_Protocols
Edition: Standard

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `AMQPOptions: TsgcAMQP1Options` | [TsgcAMQP1Options](../types/TsgcAMQP1Options.md) | `__property TsgcAMQP1Options * AMQPOptions;` | Container-level parameters negotiated with the peer during the AMQP 1.0 Open frame (container-id, channel-max, max-frame-size, idle-timeout and SASL/link windowing). |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | `__property TsgcWSComponent_WSClient * Client;` | References the TsgcWebSocketClient that carries AMQP 1.0 frames when tunnelling the protocol over WebSockets. |
| `Broker: TsgcWSProtocol_Broker_Client` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | `__property TsgcWSProtocol_Broker_Client * Broker;` | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Unique identifier that binds this subprotocol instance to its WebSocket or broker connection. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets build version of the AMQP 1.0 subprotocol component. |
| `ConnectionState: TsgcAMQP1ConnectionState (read-only)` | [TsgcAMQP1ConnectionState](../types/TsgcAMQP1ConnectionState.md) | `__property TsgcAMQP1ConnectionState ConnectionState /* read-only */;` |  |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnAMQPBeforeReadFrame: TsgcAMQP1BeforeReadFrameEvent` | [TsgcAMQP1BeforeReadFrameEvent](../types/TsgcAMQP1BeforeReadFrameEvent.md) | `__property TsgcAMQP1BeforeReadFrameEvent OnAMQPBeforeReadFrame;` | Fires for every AMQP 1.0 frame received from the peer before the component dispatches it, allowing inspection or suppression. |
| `OnAMQPBeforeWriteFrame: TsgcAMQP1BeforeWriteFrameEvent` | [TsgcAMQP1BeforeWriteFrameEvent](../types/TsgcAMQP1BeforeWriteFrameEvent.md) | `__property TsgcAMQP1BeforeWriteFrameEvent OnAMQPBeforeWriteFrame;` | Fires for every AMQP 1.0 frame the client is about to emit, allowing inspection, last-moment edits or suppression. |
| `OnAMQPConnect: TsgcAMQP1ConnectEvent` | [TsgcAMQP1ConnectEvent](../types/TsgcAMQP1ConnectEvent.md) | `__property TsgcAMQP1ConnectEvent OnAMQPConnect;` | Fires after the peer answers with its Open frame, i.e. when the AMQP 1.0 container-level handshake has completed. |
| `OnAMQPSASLAuthentication: TsgcAMQP1SASLAuthenticationEvent` | [TsgcAMQP1SASLAuthenticationEvent](../types/TsgcAMQP1SASLAuthenticationEvent.md) | `__property TsgcAMQP1SASLAuthenticationEvent OnAMQPSASLAuthentication;` | Fires with the SASL outcome returned by the peer during the AMQP 1.0 SASL layer, letting the handler decide whether to swallow a failure. |
| `OnAMQPMessage: TsgcAMQP1MessagenEvent` | [TsgcAMQP1MessagenEvent](../types/TsgcAMQP1MessagenEvent.md) | `__property TsgcAMQP1MessagenEvent OnAMQPMessage;` | Fires when a complete message arrives on a receiver link; the handler chooses the terminal delivery state that is sent back to the peer. |
| `OnAMQPMessageSent: TsgcAMQP1MessageSentEvent` | [TsgcAMQP1MessageSentEvent](../types/TsgcAMQP1MessageSentEvent.md) | `__property TsgcAMQP1MessageSentEvent OnAMQPMessageSent;` | Fires after the last Transfer frame of a message has been written to the transport on a sender link. |
| `OnAMQPMessageSentAck: TsgcAMQP1MessageSentAckEvent` | [TsgcAMQP1MessageSentAckEvent](../types/TsgcAMQP1MessageSentAckEvent.md) | `__property TsgcAMQP1MessageSentAckEvent OnAMQPMessageSentAck;` | Fires when the peer returns the Disposition frame that settles a previously sent message, reporting its terminal delivery state. |
| `OnAMQPSessionOpen: TsgcAMQP1SessionOpenEvent` | [TsgcAMQP1SessionOpenEvent](../types/TsgcAMQP1SessionOpenEvent.md) | `__property TsgcAMQP1SessionOpenEvent OnAMQPSessionOpen;` | Fires when the peer answers a session Begin frame, confirming the session has been opened on its channel. |
| `OnAMQPSessionClose: TsgcAMQP1SessionCloseEvent` | [TsgcAMQP1SessionCloseEvent](../types/TsgcAMQP1SessionCloseEvent.md) | `__property TsgcAMQP1SessionCloseEvent OnAMQPSessionClose;` | Fires when the peer answers with an End frame, terminating an AMQP 1.0 session. |
| `OnAMQPLinkOpen: TsgcAMQP1LinkOpenEvent` | [TsgcAMQP1LinkOpenEvent](../types/TsgcAMQP1LinkOpenEvent.md) | `__property TsgcAMQP1LinkOpenEvent OnAMQPLinkOpen;` | Fires when the peer answers with an Attach frame, confirming that a sender or receiver link is fully established. |
| `OnAMQPLinkClose: TsgcAMQP1LinkCloseEvent` | [TsgcAMQP1LinkCloseEvent](../types/TsgcAMQP1LinkCloseEvent.md) | `__property TsgcAMQP1LinkCloseEvent OnAMQPLinkClose;` | Fires when the peer answers with a Detach frame, releasing a sender or receiver link. |
| `OnAMQPClose: TsgcAMQP1CloseEvent` | [TsgcAMQP1CloseEvent](../types/TsgcAMQP1CloseEvent.md) | `__property TsgcAMQP1CloseEvent OnAMQPClose;` | Fires when an AMQP 1.0 Close frame is received from the peer, carrying the optional error that terminated the container. |
| `OnAMQPException: TsgcAMQP1ExceptionEvent` | [TsgcAMQP1ExceptionEvent](../types/TsgcAMQP1ExceptionEvent.md) | `__property TsgcAMQP1ExceptionEvent OnAMQPException;` | Fires when an unhandled exception is raised while processing AMQP 1.0 frames. |
| `OnAMQPDisconnect: TsgcAMQP1DisconnectEvent` | [TsgcAMQP1DisconnectEvent](../types/TsgcAMQP1DisconnectEvent.md) | `__property TsgcAMQP1DisconnectEvent OnAMQPDisconnect;` | Fires after the underlying transport (WebSocket or TCP) has closed, reporting the close code. |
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
function CreateSession(const aName: string = ''; const aOptions: TsgcAMQP1MethodOptions_SessionOpen = nil) : TsgcAMQP1Session;
function CloseSession(const aName: string; const aOptions: TsgcAMQP1MethodOptions_SessionClose = nil): Boolean;
function PutCBSToken(const aLink: TsgcAMQP1SenderLink; const aName, aTokenType, aToken: string; const aExpiration: Integer = 3600; aTimeout: Integer = 10000): Boolean;
function CreateCBSLink(const aName: string; const aSession: string = '') : TsgcAMQP1SenderLink;
function CreateAzureCbsSasToken(const aName, aNameSpace, aEntityName, aKeyName, aKeyValue: string; const aExpiration: Integer = 3600; aTimeout: Integer = 10000; aRaiseIfError: Boolean = False): Boolean;
function CreateAzureCbsJWT(const aName, aNameSpace, aEntityName, aTenant, aApplicationId, aSecret: string; aListeningPort: Integer = 8080; const aExpiration: Integer = 3600; aTimeout: Integer = 10000; aRaiseIfError: Boolean = False): Boolean;
function CreateSenderLink(const aSession: string; const aName: string = ''; const aTarget: string = ''; const aOptions: TsgcAMQP1MethodOptions_CreateSenderLink = nil) : TsgcAMQP1SenderLink;
function CreateReceiverLink(const aSession: string; const aName: string = ''; const aSource: string = ''; const aOptions: TsgcAMQP1MethodOptions_CreateReceiverLink = nil) : TsgcAMQP1ReceiverLink;
function CloseLink(const aSession, aName: string; const aOptions: TsgcAMQP1MethodOptions_CloseLink = nil): Boolean;
function GetMessage(const aSession, aLink: string; aTimeout: Integer = 10000): Boolean;
procedure Ping;
procedure Close(const aOptions: TsgcAMQP1MethodOptions_Close = nil);
procedure DoAMQPBeforeReadFrameEvent(const aFrame: TsgcAMQP1Frame; var Handled: Boolean);
procedure DoAMQPBeforeWriteFrameEvent(const aFrame: TsgcAMQP1Frame; var Handled: Boolean);
procedure DoAMQPConnectEvent(const aOpen: TsgcAMQP1FrameOpen);
procedure DoAMQPCloseEvent(const aError: TsgcAMQP1FrameError);
procedure DoAMQPSASLAuthenticationEvent(aCode: TsgcAMQP1SaslCode; const aDescription: string; var Handled: Boolean);
procedure DoAMQPExceptionEvent(E: Exception);
procedure DoAMQPSessionOpenEvent(const aSession: TsgcAMQP1Session; const aBegin: TsgcAMQP1FrameBegin);
procedure DoAMQPSessionCloseEvent(const aSession: TsgcAMQP1Session; const aEnd: TsgcAMQP1FrameEnd);
procedure DoAMQPMessageEvent(const aSession: TsgcAMQP1Session; const aLink: TsgcAMQP1ReceiverLink; const aMessage: TsgcAMQP1Message; var DeliveryState: TsgcAMQP1MessageDeliveryState);
procedure DoAMQPMessageSentEvent(const aSession: TsgcAMQP1Session; const aLink: TsgcAMQP1SenderLink; const aMessageId: string);
procedure DoAMQPMessageSentAckEvent(const aSession: TsgcAMQP1Session; const aLink: TsgcAMQP1SenderLink; const aMessageId: string; const aDeliveryState: TsgcAMQP1FrameDeliveryStates; const aDisposition: TsgcAMQP1FrameDisposition);
procedure DoAMQPLinkCloseEvent(const aSession: TsgcAMQP1Session; const aLink: TsgcAMQP1Link; const aDetach: TsgcAMQP1FrameDetach);
procedure DoAMQPLinkOpenEvent(const aSession: TsgcAMQP1Session; const aLink: TsgcAMQP1Link; const aAttach: TsgcAMQP1FrameAttach);
procedure DoAMQPDisconnectEvent(aCode: Integer);
procedure WriteData(const aText: String);
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
procedure QueueClear;
```

C++Builder

```cpp
TsgcAMQP1Session * __fastcall CreateSession(const UnicodeString aName = '', TsgcAMQP1MethodOptions_SessionOpen * const aOptions = nil);
bool __fastcall CloseSession(const UnicodeString aName, TsgcAMQP1MethodOptions_SessionClose * const aOptions = nil);
bool __fastcall PutCBSToken(TsgcAMQP1SenderLink * const aLink, const UnicodeString aName, const UnicodeString aTokenType, const UnicodeString aToken, const int aExpiration = 3600, int aTimeout = 10000);
TsgcAMQP1SenderLink * __fastcall CreateCBSLink(const UnicodeString aName, const UnicodeString aSession = '');
bool __fastcall CreateAzureCbsSasToken(const UnicodeString aName, const UnicodeString aNameSpace, const UnicodeString aEntityName, const UnicodeString aKeyName, const UnicodeString aKeyValue, const int aExpiration = 3600, int aTimeout = 10000, bool aRaiseIfError = False);
bool __fastcall CreateAzureCbsJWT(const UnicodeString aName, const UnicodeString aNameSpace, const UnicodeString aEntityName, const UnicodeString aTenant, const UnicodeString aApplicationId, const UnicodeString aSecret, int aListeningPort = 8080, const int aExpiration = 3600, int aTimeout = 10000, bool aRaiseIfError = False);
TsgcAMQP1SenderLink * __fastcall CreateSenderLink(const UnicodeString aSession, const UnicodeString aName = '', const UnicodeString aTarget = '', TsgcAMQP1MethodOptions_CreateSenderLink * const aOptions = nil);
TsgcAMQP1ReceiverLink * __fastcall CreateReceiverLink(const UnicodeString aSession, const UnicodeString aName = '', const UnicodeString aSource = '', TsgcAMQP1MethodOptions_CreateReceiverLink * const aOptions = nil);
bool __fastcall CloseLink(const UnicodeString aSession, const UnicodeString aName, TsgcAMQP1MethodOptions_CloseLink * const aOptions = nil);
bool __fastcall GetMessage(const UnicodeString aSession, const UnicodeString aLink, int aTimeout = 10000);
void __fastcall Ping();
void __fastcall Close(TsgcAMQP1MethodOptions_Close * const aOptions = nil);
void __fastcall DoAMQPBeforeReadFrameEvent(TsgcAMQP1Frame * const aFrame, bool &Handled);
void __fastcall DoAMQPBeforeWriteFrameEvent(TsgcAMQP1Frame * const aFrame, bool &Handled);
void __fastcall DoAMQPConnectEvent(TsgcAMQP1FrameOpen * const aOpen);
void __fastcall DoAMQPCloseEvent(TsgcAMQP1FrameError * const aError);
void __fastcall DoAMQPSASLAuthenticationEvent(TsgcAMQP1SaslCode aCode, const UnicodeString aDescription, bool &Handled);
void __fastcall DoAMQPExceptionEvent(Exception E);
void __fastcall DoAMQPSessionOpenEvent(TsgcAMQP1Session * const aSession, TsgcAMQP1FrameBegin * const aBegin);
void __fastcall DoAMQPSessionCloseEvent(TsgcAMQP1Session * const aSession, TsgcAMQP1FrameEnd * const aEnd);
void __fastcall DoAMQPMessageEvent(TsgcAMQP1Session * const aSession, TsgcAMQP1ReceiverLink * const aLink, TsgcAMQP1Message * const aMessage, TsgcAMQP1MessageDeliveryState * &DeliveryState);
void __fastcall DoAMQPMessageSentEvent(TsgcAMQP1Session * const aSession, TsgcAMQP1SenderLink * const aLink, const UnicodeString aMessageId);
void __fastcall DoAMQPMessageSentAckEvent(TsgcAMQP1Session * const aSession, TsgcAMQP1SenderLink * const aLink, const UnicodeString aMessageId, const TsgcAMQP1FrameDeliveryStates aDeliveryState, TsgcAMQP1FrameDisposition * const aDisposition);
void __fastcall DoAMQPLinkCloseEvent(TsgcAMQP1Session * const aSession, TsgcAMQP1Link * const aLink, TsgcAMQP1FrameDetach * const aDetach);
void __fastcall DoAMQPLinkOpenEvent(TsgcAMQP1Session * const aSession, TsgcAMQP1Link * const aLink, TsgcAMQP1FrameAttach * const aAttach);
void __fastcall DoAMQPDisconnectEvent(int aCode);
void __fastcall WriteData(const UnicodeString aText);
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `CreateSession` | Begins an AMQP 1.0 session on the container by sending a Begin frame and returns the resulting session object. |
| `CloseSession` | Ends an AMQP 1.0 session by sending the End frame on its channel and releasing all links attached to it. |
| `PutCBSToken` | Sends a Claims-Based Security (CBS) put-token request to the $cbs management link, authorising the given audience with the supplied token. |
| `CreateCBSLink` | Attaches the pair of links to the reserved $cbs management node used by Azure Service Bus / Event Hubs for Claims-Based Security. |
| `CreateAzureCbsSasToken` | Builds an Azure Service Bus SAS token from the given SAS key and pushes it via CBS to authorise the specified entity. |
| `CreateAzureCbsJWT` | Performs an Azure Active Directory OAuth 2.0 authorisation-code flow and pushes the resulting JWT bearer token to $cbs. |
| `CreateSenderLink` | Attaches an AMQP 1.0 sender link to an existing session and returns it, ready to publish messages to the supplied target address. |
| `CreateReceiverLink` | Attaches an AMQP 1.0 receiver link to an existing session and returns it, ready to consume messages from the supplied source address. |
| `CloseLink` | Detaches an AMQP 1.0 link (sender or receiver) from its session by sending the Detach frame. |
| `Ping` | Sends an empty AMQP 1.0 frame as a keep-alive so the peer does not trip its idle-timeout. |
| `Close` | Sends the AMQP 1.0 Close frame to the peer, ending the connection at the container level. |
| `WriteData` | Low-level method that writes raw bytes straight onto the underlying WebSocket / broker transport, bypassing the AMQP 1.0 codec. Overloaded for string or stream input. |

