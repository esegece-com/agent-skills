# TsgcWSPClient_WAMP2

unit: sgcWebSocket_Protocols
Edition: Standard

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | `__property TsgcWSComponent_WSClient * Client;` | References the TsgcWebSocketClient that carries WAMP 2.0 frames over a WebSocket connection. |
| `Broker: TsgcWSProtocol_Broker_Client` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | `__property TsgcWSProtocol_Broker_Client * Broker;` | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets build version of the WAMP 2.0 subprotocol component. |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `Guid: String` | `String` | `__property UnicodeString Guid;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires when the underlying WebSocket transport has successfully connected to the router. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires when the underlying transport closes, ending the current WAMP 2.0 session. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` | Fires for incoming text frames that the WAMP 2.0 decoder did not route to a higher-level RPC or PubSub handler. |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` | Fires when the router sends a binary WebSocket frame, typically carrying a MsgPack-serialised WAMP message. |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` | Fires for each fragment of a multi-frame WebSocket message before reassembly. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires when the component detects a transport or protocol-level error condition. |
| `OnRawMessage: TsgcWSRawMessageEvent` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | `__property TsgcWSRawMessageEvent OnRawMessage;` | Fires before WAMP 2.0 decoding, giving the application first look at every incoming text frame with an option to suppress further processing. |
| `OnWAMPSession: TsgcWSSessionEvent` | [TsgcWSSessionEvent](../types/TsgcWSSessionEvent.md) | `__property TsgcWSSessionEvent OnWAMPSession;` | Fires before the client sends the initial `HELLO` message so the application can supply realm and session details. |
| `OnWAMPWelcome: TsgcWSWelcomeEvent` | [TsgcWSWelcomeEvent](../types/TsgcWSWelcomeEvent.md) | `__property TsgcWSWelcomeEvent OnWAMPWelcome;` | Fires when the router confirms the session with a `WELCOME` message carrying the assigned session id. |
| `OnWAMPAbort: TsgcWSAbortEvent` | [TsgcWSAbortEvent](../types/TsgcWSAbortEvent.md) | `__property TsgcWSAbortEvent OnWAMPAbort;` | Fires when the router aborts the opening of a WAMP session by sending an `ABORT` message. |
| `OnWAMPChallenge: TsgcWSChallengeEvent` | [TsgcWSChallengeEvent](../types/TsgcWSChallengeEvent.md) | `__property TsgcWSChallengeEvent OnWAMPChallenge;` | Fires when the router sends a `CHALLENGE` requesting the client authenticate against the realm. |
| `OnWAMPGoodBye: TsgcWSGoodByeEvent` | [TsgcWSGoodByeEvent](../types/TsgcWSGoodByeEvent.md) | `__property TsgcWSGoodByeEvent OnWAMPGoodBye;` | Fires when the router closes the WAMP session by sending a `GOODBYE` message. |
| `OnWAMPSubscribed: TsgcWSSubscribedEvent` | [TsgcWSSubscribedEvent](../types/TsgcWSSubscribedEvent.md) | `__property TsgcWSSubscribedEvent OnWAMPSubscribed;` | Fires when the broker confirms a subscription with a `SUBSCRIBED` message. |
| `OnWAMPUnsubscribed: TsgcWSUnsubscribedEvent` | [TsgcWSUnsubscribedEvent](../types/TsgcWSUnsubscribedEvent.md) | `__property TsgcWSUnsubscribedEvent OnWAMPUnsubscribed;` | Fires when the broker acknowledges a successful `UNSUBSCRIBE` with an `UNSUBSCRIBED` message. |
| `OnWAMPPublished: TsgcWSPublishedEvent` | [TsgcWSPublishedEvent](../types/TsgcWSPublishedEvent.md) | `__property TsgcWSPublishedEvent OnWAMPPublished;` | Fires when the broker acknowledges an acknowledged publication with a `PUBLISHED` message. |
| `OnWAMPEvent: TsgcWSEventEvent` | [TsgcWSEventEvent](../types/TsgcWSEventEvent.md) | `__property TsgcWSEventEvent OnWAMPEvent;` | Fires when the broker delivers a published `EVENT` on a topic the client has subscribed to. |
| `OnWAMPRegistered: TsgcWSRegisteredEvent` | [TsgcWSRegisteredEvent](../types/TsgcWSRegisteredEvent.md) | `__property TsgcWSRegisteredEvent OnWAMPRegistered;` | Fires when the dealer confirms a procedure registration with a `REGISTERED` message. |
| `OnWAMPUnRegistered: TsgcWSUnRegisteredEvent` | [TsgcWSUnRegisteredEvent](../types/TsgcWSUnRegisteredEvent.md) | `__property TsgcWSUnRegisteredEvent OnWAMPUnRegistered;` | Fires when the dealer confirms procedure removal with an `UNREGISTERED` message. |
| `OnWAMPResult: TsgcWSResultEvent` | [TsgcWSResultEvent](../types/TsgcWSResultEvent.md) | `__property TsgcWSResultEvent OnWAMPResult;` | Fires on the caller side when the dealer returns a `RESULT` for a previously issued remote call. |
| `OnWAMPError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnWAMPError;` | Fires when the router returns an `ERROR` message in response to any outgoing WAMP request. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` |  |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure Subscribe(const aTopic: String; const aOptions: String = '{}'; const aRequestId: Int64 = 0);
procedure UnSubscribe(const aSubscriptionId: Int64; const aRequestId: Int64 = 0);
procedure Abort(const aDetails: String; const aReason: String);
procedure GoodBye(const aDetails: String; const aReason: String);
procedure Publish(const aTopic: String; const aArguments: String = ''; const aArgumentsKw: String = ''; const aOptions: String = '{}'; const aRequestId: Int64 = 0);
procedure Call(const aProcedure: String; const aArguments: String = ''; const aArgumentsKw: String = ''; const aOptions: String = '{}'; const aRequestId: Int64 = 0);
procedure RegisterCall(const aProcedure: String; const aOptions: String = '{}'; const aRequestId: Int64 = 0);
procedure UnRegisterCall(const aRegistrationId: Int64; const aRequestId: Int64 = 0);
procedure Invocation(const aRegistrationId: Int64; const aDetails: String = ''; const aArguments: String = ''; const aArgumentsKw: String = ''; const aRequestId: Int64 = 0);
procedure InvocationError(const aRequestId: Int64; const aDetails: String = '{}'; const aTopic: String = ''; const aArguments: String = ''; const aArgumentsKw: String = '');
procedure WriteData(const aText: String);
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall Subscribe(const UnicodeString aTopic, const UnicodeString aOptions = '{}', const long long aRequestId = 0);
void __fastcall UnSubscribe(const long long aSubscriptionId, const long long aRequestId = 0);
void __fastcall Abort(const UnicodeString aDetails, const UnicodeString aReason);
void __fastcall GoodBye(const UnicodeString aDetails, const UnicodeString aReason);
void __fastcall Publish(const UnicodeString aTopic, const UnicodeString aArguments = '', const UnicodeString aArgumentsKw = '', const UnicodeString aOptions = '{}', const long long aRequestId = 0);
void __fastcall Call(const UnicodeString aProcedure, const UnicodeString aArguments = '', const UnicodeString aArgumentsKw = '', const UnicodeString aOptions = '{}', const long long aRequestId = 0);
void __fastcall RegisterCall(const UnicodeString aProcedure, const UnicodeString aOptions = '{}', const long long aRequestId = 0);
void __fastcall UnRegisterCall(const long long aRegistrationId, const long long aRequestId = 0);
void __fastcall Invocation(const long long aRegistrationId, const UnicodeString aDetails = '', const UnicodeString aArguments = '', const UnicodeString aArgumentsKw = '', const long long aRequestId = 0);
void __fastcall InvocationError(const long long aRequestId, const UnicodeString aDetails = '{}', const UnicodeString aTopic = '', const UnicodeString aArguments = '', const UnicodeString aArgumentsKw = '');
void __fastcall WriteData(const UnicodeString aText);
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `Subscribe` | Registers interest in a PubSub topic URI; the broker later replies with a SUBSCRIBED carrying the subscription id. |
| `UnSubscribe` | Cancels a prior subscription identified by the subscription id originally handed out by the broker. |
| `Abort` | Aborts a session that is still being opened by sending an ABORT message before the WELCOME handshake completes. |
| `GoodBye` | Closes an established WAMP session cleanly by emitting a GOODBYE message with a reason URI and optional details dictionary. |
| `Publish` | Publishes an event to a topic with optional positional and keyword argument payloads. |
| `Call` | Invokes a remote procedure by URI, forwarding positional and keyword arguments to the dealer. |
| `RegisterCall` | Announces a callee-side endpoint to the dealer so that matching CALLs are routed back as INVOCATIONs. |
| `UnRegisterCall` | Revokes a previously registered procedure using the registration id issued by the dealer. |
| `Invocation` | Returns a successful result (YIELD) to the dealer in response to an INVOCATION dispatched to this callee. |
| `InvocationError` | Returns an error URI and details to the dealer when the callee cannot fulfil an INVOCATION. |
| `WriteData` | Low-level escape hatch to emit a pre-built WAMP2 text or binary frame directly over the underlying WebSocket. |

