# TsgcWSPClient_AMQP1

unit: sgcWebSocket_Protocols
Edition: Standard

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

The AMQP 1.

The **TsgcWSClient_AMQP1** client implements the **AMQP 1.0.0** protocol following the OASIS specification. The client supports Plain TCP and WebSocket connections, TLS (secure) connections are supported too.

### Configuration

The AMQP 1.0.0 client has the property AMQPOptions where you can configure the connection.

- **ChannelMax:** The channel-max value is the highest channel number that can be used on the connection. This value plus one is the maximum number of sessions that can be simultaneously active on the connection
- **ContainerId:** (optional) is the name of the source container, identifies uniquely the connection in the server.
- **CreditSize:** default size of the credit flow.
- **IdleTimeout:** The timeout is triggered by a local peer when no frames are received after a threshold value is exceeded. The idle timeout is measured in milliseconds, and starts from the time the last frame is received.
- **MaxFrameSize:** the max accepted frame size.
- **MaxLinksPerSession:** the max number of links per session.
- **WindowSize:** the default window size.

The AMQP Authentication must be configured in the Authentication property.

- **AuthType:** type of authentication
  - **amqp1authNone:** not configured.
  - **amqp1authSASLAnonymous:** anonymous authentication
  - **amqp1authSASLPlain:** user/password authentication. This type of authentication requires to fill the following properties:
    - Username
    - Password
  - **amqp1authSASLExternal:** external authentication

### Connection

The connection starts with the client (usually a messaging application or service) initiating a TCP connection to the server (the message broker). The client connects to the server's port, typically 5672 for non-TLS connections and 5671 for TLS-secured connections. Once the TCP connection is established, the client and server negotiate the AMQP protocol version they will use. AMQP 1.0.0 supports various versions, and during negotiation, both parties agree on using version 1.0.0.

After protocol negotiation, the client may need to authenticate itself to the server, depending on the server's configuration. Authentication mechanisms can include SASL (Simple Authentication and Security Layer) mechanisms like PLAIN, EXTERNAL, or others supported by the server.

**Example:** connect to AMQP server listening on secure port 5671 and using SASL credentials

```pascal
    // Creating AMQP client
    oAMQP := TsgcWSPClient_AMQP1.Create(nil);
    // Setting AMQP authentication options
    oAMQP.AMQPOptions.Authentication.AuthType := amqp1authSASLPlain;
    oAMQP.AMQPOptions.Authentication.Username := 'sgc';
    oAMQP.AMQPOptions.Authentication.Password := 'sgc';
    // Creating WebSocket client
    oClient := TsgcWebSocketClient.Create(nil);
    // Setting WebSocket specifications
    oClient.Specifications.RFC6455 := False;
    // Setting WebSocket client properties
    oClient.Host := 'www.esegece.com';
    oClient.Port := 5671;
    oClient.TLS := True;
    // Assigning WebSocket client to AMQP client
    oAMQP.Client := oClient;
    // Activating WebSocket client
    oClient.Active := True;
```

```cpp
    // Creating AMQP client
    oAMQP = new TsgcWSPClient_AMQP1(this);
    // Setting AMQP authentication options
    oAMQP->AMQPOptions->Authentication->AuthType = amqp1authSASLPlain;
    oAMQP->AMQPOptions->Authentication->Username = L"sgc";
    oAMQP->AMQPOptions->Authentication->Password = L"sgc";
    // Creating WebSocket client
    oClient = new TsgcWebSocketClient(this);
    // Setting WebSocket specifications
    oClient->Specifications->RFC6455 = false;
    // Setting WebSocket client properties
    oClient->Host = L"www.esegece.com";
    oClient->Port = 5671;
    oClient->TLS = true;
    // Assigning WebSocket client to AMQP client
    oAMQP->Client = oClient;
    // Activating WebSocket client
    oClient->Active = true;
```

### Sessions

Once authenticated, the client opens an AMQP session. A session is a logical context for communication between the client and server. Sessions are used to group related messaging operations together. Use the method **CreateSession** to create a new session, the method allows you to set the session name or leave empty and the component will assign automatically one.

If the session has been created successfully, the event **OnAMQPSessionOpen** will be fired with the details of the session.

```pascal
    oAMQP.CreateSession('MySession');
    procedure AMQP1AMQPSessionOpen(Sender: TObject; const aSession: TsgcAMQP1Session; const aBegin: TsgcAMQP1FrameBegin);
    begin
      ShowMessage('#session-open: ' + aSession.Id);
    end;
```

```cpp
    oAMQP->CreateSession("MySession");
    oAMQP->OnAMQPSessionOpen = AMQP1AMQPSessionOpen;
    void __fastcall TMyClass::AMQP1AMQPSessionOpen(TObject *Sender, TsgcAMQP1Session *const aSession, TsgcAMQP1FrameBegin *const aBegin)
    {
        ShowMessage("#session-open: " + aSession->Id);
    }
```

### Links

Within a session, the client creates links to communicate with specific entities like queues, topics, or other resources provided by the server. Links are bidirectional communication channels used for sending and receiving messages.

The component can work as a sender and receiver node. Allows to create any number of links for each session, up to the limit set in the **MaxLinksPerSession** property.

**Sender Links**

To create a new sender link, use the method **CreateSenderLink** and pass the name of the session and optionally the name of the sender link. If the link is created successfully, the event **OnAMQPLinkOpen** is raised.

```pascal
    oAMQP.CreateSenderLink('MySession', 'MySenderLink');
    procedure procedure TfrmClientAMQP1.AMQP1AMQPLinkOpen(Sender: TObject; const aSession: TsgcAMQP1Session; const aLink: TsgcAMQP1Link; const aAttach: TsgcAMQP1FrameAttach);
    begin
      ShowMessage('#link-open: ' + aLink.Name);
    end;
```

```cpp
    oAMQP->CreateSenderLink("MySession", "MySenderLink");
    oAMQP->OnAMQPLinkOpen = AMQP1AMQPLinkOpen;
    void __fastcall TMyForm::AMQP1AMQPLinkOpen(TObject *Sender, TsgcAMQP1Session *const aSession, TsgcAMQP1Link *const aLink, TsgcAMQP1FrameAttach *const aAttach)
    {
        ShowMessage("#link-open: " + aLink->Name);
    }
```

**Receiver Links**

To create a new receiver link, use the method **CreateReceiverLink** and pass the name of the session and optionally the name of the receiver link. If the link is created successfully, the event **OnAMQPLinkOpen** is raised.

```pascal
oAMQP.CreateReceiverLink('MySession', 'MyReceiverLink');
    procedure procedure TfrmClientAMQP1.AMQP1AMQPLinkOpen(Sender: TObject; const aSession: TsgcAMQP1Session; const aLink: TsgcAMQP1Link; const aAttach: TsgcAMQP1FrameAttach);
    begin
      ShowMessage('#link-open: ' + aLink.Name);
    end;
```

```cpp
    oAMQP->CreateSenderLink("MySession", "MySenderLink");
    oAMQP->OnAMQPLinkOpen = AMQP1AMQPLinkOpen;
    void __fastcall TMyForm::AMQP1AMQPLinkOpen(TObject *Sender, TsgcAMQP1Session *const aSession, TsgcAMQP1Link *const aLink, TsgcAMQP1FrameAttach *const aAttach)
    {
        ShowMessage("#link-open: " + aLink->Name);
    }
```

### Sending Messages

With the session established and links created, the client can start performing message operations such as sending messages to a destination. Use the method SendMessage to send a message using a sender link.

```pascal
    oAMQP.SendMessage('MySession', 'MySenderLink', 'My first AMQP Message');
```

```cpp
    oAMQP->SendMessage("MySession", "MySenderLink", "My first AMQP Message");
```

### Receiving Messages

By default, the Receiver Links are created in **Automatic mode**, which means that every time a new message arrives, it will be delivered to the client.

If the Receiver Links has been created in **manual mode**, use the Sync Method **GetMessage** to fetch and wait till a new message arrives.

In Automatic and Manual mode, every time a new message arrives, the event **OnAMQPMessage** is fired.

```pascal
    procedure OnAMQPMessageEvent(Sender: TObject; const aSession:
        TsgcAMQP1Session; const aLink: TsgcAMQP1ReceiverLink; const aMessage:
        TsgcAMQP1Message; var DeliveryState: TsgcAMQP1MessageDeliveryState);
    begin
      ShowMessage(aMessage.ApplicationData.AMQPValue.Value);
    end;
```

```cpp
    void __fastcall OnAMQPMessageEvent(TObject *Sender, TsgcAMQP1Session *const aSession,
        TsgcAMQP1ReceiverLink *const aLink, TsgcAMQP1Message *const aMessage,
        TsgcAMQP1MessageDeliveryState &DeliveryState)
    {
        ShowMessage(aMessage->ApplicationData->AMQPValue->Value);
    }
```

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
function CreateSession(const aName: string = ''; const aOptions: TsgcAMQP1MethodOptions_SessionOpen = nil): TsgcAMQP1Session;
function CloseSession(const aName: string; const aOptions: TsgcAMQP1MethodOptions_SessionClose = nil): Boolean;
function PutCBSToken(const aLink: TsgcAMQP1SenderLink; const aName, aTokenType, aToken: string; const aExpiration: Integer = 3600; aTimeout: Integer = 10000): Boolean;
function CreateCBSLink(const aName: string; const aSession: string = ''): TsgcAMQP1SenderLink;
function CreateAzureCbsSasToken(const aName, aNameSpace, aEntityName, aKeyName, aKeyValue: string; const aExpiration: Integer = 3600; aTimeout: Integer = 10000; aRaiseIfError: Boolean = False): Boolean;
function CreateAzureCbsJWT(const aName, aNameSpace, aEntityName, aTenant, aApplicationId, aSecret: string; aListeningPort: Integer = 8080; const aExpiration: Integer = 3600; aTimeout: Integer = 10000; aRaiseIfError: Boolean = False): Boolean;
function CreateSenderLink(const aSession: string; const aName: string = ''; const aTarget: string = ''; const aOptions: TsgcAMQP1MethodOptions_CreateSenderLink = nil): TsgcAMQP1SenderLink;
function CreateReceiverLink(const aSession: string; const aName: string = ''; const aSource: string = ''; const aOptions: TsgcAMQP1MethodOptions_CreateReceiverLink = nil): TsgcAMQP1ReceiverLink;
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
procedure WriteData(aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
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
void __fastcall WriteData(TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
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

## Method details

### CreateSession

Begins an AMQP 1.0 session on the container by sending a Begin frame and returns the resulting session object.

```pascal
function CreateSession(const aName: string = ''; const aOptions: TsgcAMQP1MethodOptions_SessionOpen = nil): TsgcAMQP1Session;
```

```cpp
TsgcAMQP1Session * __fastcall CreateSession(const UnicodeString aName = '', TsgcAMQP1MethodOptions_SessionOpen * const aOptions = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const string` | Local identifier for the session. Used as the lookup key by CloseSession, CreateSenderLink and CreateReceiverLink. Leave blank to let the component generate one. |
| `aOptions` | `const TsgcAMQP1MethodOptions_SessionOpen` | Optional per-session tuning (next-outgoing-id, incoming/outgoing windows, handle-max, desired/offered capabilities). Pass `nil` to use the defaults from AMQPOptions. |

**Returns:** The newly created `TsgcAMQP1Session` instance once the peer has replied with Begin. (`TsgcAMQP1Session`)

**Remarks**

An AMQP 1.0 connection carries one or more independently flow-controlled sessions, each identified by its channel number. This method allocates a free channel, sends a `begin` performative and stores the returned session under `aName`. When the broker responds with its own Begin the OnAMQPSessionOpen event fires and sender/receiver links can then be attached to the session. The session object returned is the same instance later passed to the Session/Link/Message events.

**Example**

```pascal
oSession := oAMQP1.CreateSession('session_1');
```

### CloseSession

Ends an AMQP 1.0 session by sending the End frame on its channel and releasing all links attached to it.

```pascal
function CloseSession(const aName: string; const aOptions: TsgcAMQP1MethodOptions_SessionClose = nil): Boolean;
```

```cpp
bool __fastcall CloseSession(const UnicodeString aName, TsgcAMQP1MethodOptions_SessionClose * const aOptions = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const string` | Identifier of the session previously returned by CreateSession. |
| `aOptions` | `const TsgcAMQP1MethodOptions_SessionClose` | Optional options record carrying the error condition attached to the End frame. Pass `nil` for a clean end. |

**Returns:** `True` when the End frame was written, `False` when the session is unknown or already closed. (`Boolean`)

**Remarks**

Writes an `end` performative on the session's channel, which detaches any sender/receiver links still attached before freeing the channel number for reuse. After the peer mirrors the End frame OnAMQPSessionClose fires. Use `aOptions.Error` to report a protocol or application error back to the broker; otherwise a clean end is sent. The AMQP 1.0 connection itself stays up — use Close to terminate the container.

**Example**

```pascal
oAMQP1.CloseSession('session_1');
```

### PutCBSToken

Sends a Claims-Based Security (CBS) put-token request to the $cbs management link, authorising the given audience with the supplied token.

```pascal
function PutCBSToken(const aLink: TsgcAMQP1SenderLink; const aName, aTokenType, aToken: string; const aExpiration: Integer = 3600; aTimeout: Integer = 10000): Boolean;
```

```cpp
bool __fastcall PutCBSToken(TsgcAMQP1SenderLink * const aLink, const UnicodeString aName, const UnicodeString aTokenType, const UnicodeString aToken, const int aExpiration = 3600, int aTimeout = 10000);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aLink` | `const TsgcAMQP1SenderLink` | The $cbs sender link previously returned by CreateCBSLink. |
| `aName` | `const string` | Audience / resource URI the token authorises (for Azure Service Bus: `sb://ns.servicebus.windows.net/entity`). |
| `aTokenType` | `const string` | Token format advertised in the message `type` application-property — typically `servicebus.windows.net:sastoken` or `servicebus.windows.net:jwt`. |
| `aToken` | `const string` | The actual token string (SAS signature or JWT) carried in the message body. |
| `aExpiration` | `const Integer` | Token lifetime in seconds used to compute the `expiration` application-property and to schedule renewal. Default 3600. |
| `aTimeout` | `Integer` | How long to wait (ms) for the $cbs management peer to reply with status-code 200 before returning false. Default 10000. |

**Returns:** `True` when $cbs returned status-code 200 (token accepted), `False` on timeout or any other reply status. (`Boolean`)

**Remarks**

CBS is the authorisation mechanism Azure Service Bus and Event Hubs layer on top of AMQP 1.0: instead of embedding credentials in the SASL handshake, the client attaches a pair of links to the reserved `$cbs` management node and pushes a "put-token" message containing a SAS signature or AAD JWT. The broker answers with a reply message whose `status-code` application-property is 200 on success. Call this method once per audience before attaching working links to the same entity — the token must be renewed before `aExpiration` elapses or future operations on that audience will be rejected.

**Example**

```pascal
oCbs := oAMQP1.CreateCBSLink('cbs_1', 'session_1');
oAMQP1.PutCBSToken(oCbs,
  'sb://contoso.servicebus.windows.net/orders',
  'servicebus.windows.net:sastoken',
  sSasToken, 3600, 10000);
```

### CreateCBSLink

Attaches the pair of links to the reserved $cbs management node used by Azure Service Bus / Event Hubs for Claims-Based Security.

```pascal
function CreateCBSLink(const aName: string; const aSession: string = ''): TsgcAMQP1SenderLink;
```

```cpp
TsgcAMQP1SenderLink * __fastcall CreateCBSLink(const UnicodeString aName, const UnicodeString aSession = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const string` | Local identifier stored for the pair of links. Pass the same value later to PutCBSToken / CloseLink. |
| `aSession` | `const string` | Session to attach the $cbs links to. Leave blank to use (or lazily create) the default CBS session. |

**Returns:** The sender half of the CBS link pair; the receiver is created implicitly and fed into the reply correlation used by PutCBSToken. (`TsgcAMQP1SenderLink`)

**Remarks**

Azure Service Bus and Event Hubs (and any AMQP 1.0 broker that implements the OASIS "AMQP Claims-Based Security 1.0" draft) expose a reserved management node at address `$cbs`. Authorisation works by attaching a sender link to `$cbs` to push put-token messages and a receiver link to read the responses. This method attaches both, using a generated reply-to for correlation, and returns the sender so the caller can invoke PutCBSToken against it. It must be called *once* per AMQP 1.0 connection, before creating any working sender/receiver links that rely on the tokens.

**Example**

```pascal
oCbs := oAMQP1.CreateCBSLink('cbs_1', 'session_1');
```

### CreateAzureCbsSasToken

Builds an Azure Service Bus SAS token from the given SAS key and pushes it via CBS to authorise the specified entity.

```pascal
function CreateAzureCbsSasToken(const aName, aNameSpace, aEntityName, aKeyName, aKeyValue: string; const aExpiration: Integer = 3600; aTimeout: Integer = 10000; aRaiseIfError: Boolean = False): Boolean;
```

```cpp
bool __fastcall CreateAzureCbsSasToken(const UnicodeString aName, const UnicodeString aNameSpace, const UnicodeString aEntityName, const UnicodeString aKeyName, const UnicodeString aKeyValue, const int aExpiration = 3600, int aTimeout = 10000, bool aRaiseIfError = False);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const string` | Identifier of the $cbs link previously attached with CreateCBSLink. |
| `aNameSpace` | `const string` | Service Bus namespace host, e.g. `contoso.servicebus.windows.net` (no `sb://` prefix). |
| `aEntityName` | `const string` | Entity path the token should authorise (queue, topic or Event Hub name); may be blank to authorise the whole namespace. |
| `aKeyName` | `const string` | Name of the Shared Access Policy used to sign the token (for example `RootManageSharedAccessKey`). |
| `aKeyValue` | `const string` | Primary or secondary SAS key value (base64) associated with `aKeyName`. |
| `aExpiration` | `const Integer` | Token lifetime in seconds. Also used as the `expiration` application-property pushed to $cbs. Default 3600. |
| `aTimeout` | `Integer` | Milliseconds to wait for the $cbs put-token reply. Default 10000. |
| `aRaiseIfError` | `Boolean` | When `True` the method raises an exception if $cbs does not answer with status-code 200; when `False` the failure is reported only via the `Boolean` return. |

**Returns:** `True` when $cbs accepted the generated SAS token (status-code 200), `False` when it was rejected or the call timed out. (`Boolean`)

**Remarks**

Convenience wrapper around PutCBSToken: the method builds the canonical Azure Service Bus SAS signature (URL-encoded audience `sb://NameSpace/EntityName`, expiration as unix-timestamp, HMAC-SHA256 of `audience + "\n" + expiry` signed with the SAS key, base64-encoded) and sends it to the $cbs node with token-type `servicebus.windows.net:sastoken`. Call this once per entity immediately after the Open/Begin/Attach handshake and before creating working sender/receiver links to that entity; re-invoke before the token expires to rotate credentials.

**Example**

```pascal
oAMQP1.CreateCBSLink('cbs_1', 'session_1');
oAMQP1.CreateAzureCbsSasToken('cbs_1',
  'contoso.servicebus.windows.net',
  'orders',
  'RootManageSharedAccessKey',
  'AbCdEf1234567890/Shared=',
  3600, 10000, True);
```

### CreateAzureCbsJWT

Performs an Azure Active Directory OAuth 2.0 authorisation-code flow and pushes the resulting JWT bearer token to $cbs.

```pascal
function CreateAzureCbsJWT(const aName, aNameSpace, aEntityName, aTenant, aApplicationId, aSecret: string; aListeningPort: Integer = 8080; const aExpiration: Integer = 3600; aTimeout: Integer = 10000; aRaiseIfError: Boolean = False): Boolean;
```

```cpp
bool __fastcall CreateAzureCbsJWT(const UnicodeString aName, const UnicodeString aNameSpace, const UnicodeString aEntityName, const UnicodeString aTenant, const UnicodeString aApplicationId, const UnicodeString aSecret, int aListeningPort = 8080, const int aExpiration = 3600, int aTimeout = 10000, bool aRaiseIfError = False);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const string` | Identifier of the $cbs link previously attached with CreateCBSLink. |
| `aNameSpace` | `const string` | Service Bus namespace host, e.g. `contoso.servicebus.windows.net`, used as the AAD resource / audience. |
| `aEntityName` | `const string` | Entity path the bearer token should authorise (queue, topic or Event Hub); may be blank for namespace-wide tokens. |
| `aTenant` | `const string` | Azure AD tenant id (GUID) or verified domain name the authority endpoint is targeted at. |
| `aApplicationId` | `const string` | Client id of the registered Azure AD application (`appId`). |
| `aSecret` | `const string` | Client secret configured on the registered application, used to exchange the authorisation code for a token. |
| `aListeningPort` | `Integer` | Local TCP port the method opens to receive the OAuth 2.0 redirect that carries the authorisation code. Default 8080; must match the redirect URI registered in AAD (`http://localhost:<port>`). |
| `aExpiration` | `const Integer` | Expiration (seconds) pushed to $cbs with the token. Default 3600; AAD also stamps its own `exp` claim. |
| `aTimeout` | `Integer` | Milliseconds to wait for both the AAD round-trip and the $cbs put-token reply. Default 10000. |
| `aRaiseIfError` | `Boolean` | When `True` the method raises if AAD or $cbs return an error; when `False` only the `Boolean` return reports failure. |

**Returns:** `True` when AAD issued a bearer token and $cbs accepted it with status-code 200, `False` on any failure. (`Boolean`)

**Remarks**

This method wraps the interactive AAD flow: it opens the default browser at `https://login.microsoftonline.com/<tenant>/oauth2/v2.0/authorize` for the `https://servicebus.azure.net/.default` scope, spins up a tiny HTTP listener on `aListeningPort` to capture the authorisation code, exchanges the code at the token endpoint using `aApplicationId`/`aSecret`, then pushes the returned JWT to the $cbs management node with token-type `servicebus.windows.net:jwt` against the `sb://NameSpace/EntityName` audience. Use this variant when the Service Bus namespace is configured for Azure AD role-based authorisation instead of SAS keys — for pure SAS authorisation use CreateAzureCbsSasToken.

**Example**

```pascal
oAMQP1.CreateCBSLink('cbs_1', 'session_1');
oAMQP1.CreateAzureCbsJWT('cbs_1',
  'contoso.servicebus.windows.net',
  'orders',
  '11111111-2222-3333-4444-555555555555',
  'aaaa-bbbb-cccc-dddd',
  'your-app-secret',
  8080, 3600, 10000, True);
```

### CreateSenderLink

Attaches an AMQP 1.0 sender link to an existing session and returns it, ready to publish messages to the supplied target address.

```pascal
function CreateSenderLink(const aSession: string; const aName: string = ''; const aTarget: string = ''; const aOptions: TsgcAMQP1MethodOptions_CreateSenderLink = nil): TsgcAMQP1SenderLink;
```

```cpp
TsgcAMQP1SenderLink * __fastcall CreateSenderLink(const UnicodeString aSession, const UnicodeString aName = '', const UnicodeString aTarget = '', TsgcAMQP1MethodOptions_CreateSenderLink * const aOptions = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSession` | `const string` | Name of the session previously returned by CreateSession. The link is attached to this session's channel. |
| `aName` | `const string` | Link name advertised in the Attach frame. Must be unique within the session for a given role. Blank generates one automatically. |
| `aTarget` | `const string` | Target node address messages will be sent to — for example a queue or topic name, or an Azure Service Bus entity path. |
| `aOptions` | `const TsgcAMQP1MethodOptions_CreateSenderLink` | Optional Attach options (snd-settle-mode, rcv-settle-mode, durable/expiry-policy/timeout, source address, desired-capabilities, link credit). |

**Returns:** The newly attached `TsgcAMQP1SenderLink` instance, usable with `SendMessage` once the peer confirms the Attach. (`TsgcAMQP1SenderLink`)

**Remarks**

In AMQP 1.0 data flows over unidirectional links attached to a session. A sender link has role `false` (sender) and transfers messages from this container to the peer node addressed by `aTarget`. The method writes an `attach` performative with the supplied name, target and options, and when the peer mirrors it the link becomes *attached*. OnAMQPLinkOpen fires at that point and OnAMQPMessageSentAck afterwards reports delivery outcomes. Use CloseLink to detach.

**Example**

```pascal
oSender := oAMQP1.CreateSenderLink('session_1', 'sender_1', 'queue-orders');
```

### CreateReceiverLink

Attaches an AMQP 1.0 receiver link to an existing session and returns it, ready to consume messages from the supplied source address.

```pascal
function CreateReceiverLink(const aSession: string; const aName: string = ''; const aSource: string = ''; const aOptions: TsgcAMQP1MethodOptions_CreateReceiverLink = nil): TsgcAMQP1ReceiverLink;
```

```cpp
TsgcAMQP1ReceiverLink * __fastcall CreateReceiverLink(const UnicodeString aSession, const UnicodeString aName = '', const UnicodeString aSource = '', TsgcAMQP1MethodOptions_CreateReceiverLink * const aOptions = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSession` | `const string` | Name of the session previously returned by CreateSession. The link is attached to this session's channel. |
| `aName` | `const string` | Link name advertised in the Attach frame. Must be unique within the session for a given role. Blank generates one automatically. |
| `aSource` | `const string` | Source node address messages will be read from — for example a queue or topic subscription, or an Azure Service Bus entity path. |
| `aOptions` | `const TsgcAMQP1MethodOptions_CreateReceiverLink` | Optional Attach options (snd-settle-mode, rcv-settle-mode, initial credit, durable/expiry-policy, filter map, distribution-mode, desired-capabilities). |

**Returns:** The newly attached `TsgcAMQP1ReceiverLink` instance which will deliver messages through OnAMQPMessage. (`TsgcAMQP1ReceiverLink`)

**Remarks**

A receiver link has role `true` (receiver) and transfers messages from the peer's `aSource` node to this container. The method writes an `attach` performative with the given name, source and options, grants initial link credit and, when the peer mirrors the Attach, OnAMQPLinkOpen fires. Every subsequent Transfer from the broker is surfaced via OnAMQPMessage together with a `DeliveryState` var parameter so the handler can accept, reject, release or modify the delivery. Use CloseLink to detach.

**Example**

```pascal
oReceiver := oAMQP1.CreateReceiverLink('session_1', 'receiver_1', 'queue-orders');
```

### CloseLink

Detaches an AMQP 1.0 link (sender or receiver) from its session by sending the Detach frame.

```pascal
function CloseLink(const aSession, aName: string; const aOptions: TsgcAMQP1MethodOptions_CloseLink = nil): Boolean;
```

```cpp
bool __fastcall CloseLink(const UnicodeString aSession, const UnicodeString aName, TsgcAMQP1MethodOptions_CloseLink * const aOptions = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSession` | `const string` | Name of the session the link is attached to. |
| `aName` | `const string` | Link name used when it was attached via CreateSenderLink or CreateReceiverLink. |
| `aOptions` | `const TsgcAMQP1MethodOptions_CloseLink` | Optional options record. Set `Closed=True` for a clean detach that frees the link name on the peer; attach an `Error` to report a condition. Pass `nil` for the default clean detach. |

**Returns:** `True` when the Detach frame was written, `False` when the session or link is unknown. (`Boolean`)

**Remarks**

Writes a `detach` performative with `closed=true` (by default) so the link handle is fully released on both peers. The broker mirrors the Detach which surfaces as OnAMQPLinkClose. Links can be detached temporarily (without `closed`) to drain credit and reattached later; to force-remove state use this method with the default options. Pending unsettled deliveries on the link are lost unless they were settled first.

**Example**

```pascal
oAMQP1.CloseLink('session_1', 'sender_1');
```

### Ping

Sends an empty AMQP 1.0 frame as a keep-alive so the peer does not trip its idle-timeout.

```pascal
procedure Ping;
```

```cpp
void __fastcall Ping();
```

**Remarks**

AMQP 1.0 uses a zero-length "empty frame" as its heartbeat: a frame header with no body. When `AMQPOptions.IdleTimeout` is greater than zero the component enables the WebSocket/broker heartbeat timer at half that interval and calls `Ping` automatically. You can also call it manually from application code when you need to preemptively prove liveness to the peer — for example before issuing a long-running request over a link. It is a no-op when the connection is not yet open.

**Example**

```pascal
oAMQP1.Ping;
```

### Close

Sends the AMQP 1.0 Close frame to the peer, ending the connection at the container level.

```pascal
procedure Close(const aOptions: TsgcAMQP1MethodOptions_Close = nil);
```

```cpp
void __fastcall Close(TsgcAMQP1MethodOptions_Close * const aOptions = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aOptions` | `const TsgcAMQP1MethodOptions_Close` | Optional options record carrying the error condition, description and info map attached to the Close frame. Pass `nil` for a clean close without error. |

**Remarks**

Writes an AMQP 1.0 `close` performative on channel 0 to end the connection. The peer normally mirrors the frame, at which point OnAMQPClose fires with the returned `error` (or `nil` for a clean close) and the underlying WebSocket/TCP connection is then torn down. This is the orderly way to shut down: any sessions and links still attached are detached first. If `aOptions.Error` is filled the supplied condition, description and info are sent back to the broker to report why the client is closing.

**Example**

```pascal
oAMQP1.Close;
```

### WriteData

Low-level method that writes raw bytes straight onto the underlying WebSocket / broker transport, bypassing the AMQP 1.0 codec. Overloaded for string or stream input.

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
| `aText` | `const String` | Raw text pushed onto the transport without any AMQP 1.0 framing. |
| `aStream` | `TStream` | Stream whose bytes are written directly as one or more binary WebSocket frames. This is the path the internal codec uses to emit Open / Begin / Attach / Transfer / Detach / End / Close frames. |
| `aSize` | `Integer` | Number of bytes to read from `aStream`; 0 means the full stream. |
| `aStreaming` | `const TwsStreaming` | WebSocket streaming mode used when a large payload must be split across multiple frames (`stmNone` writes a single frame). |

**Remarks**

String overload. The text is written as a single WebSocket text frame (or a raw TCP write when using the Broker transport) without passing through the AMQP 1.0 frame codec — no Open/Begin/Attach/Transfer wrapper is added. Intended for diagnostics, testing of malformed frames and advanced integration only; regular messaging should use the link-level methods.

Stream overload. Sends the stream content as binary frames without re-encoding it at the AMQP 1.0 layer, so the buffer must already be a valid sequence of framed AMQP 1.0 performatives. This is the primitive the component itself uses internally after encoding a frame; application code normally only needs it for manual injection tests or to forward captured traffic.

**Example**

```pascal
oAMQP1.WriteData('raw diagnostic frame');
```

```pascal
oAMQP1.WriteData(vStream, 0, stmNone);
```

