# TsgcWSPServer_WAMP

unit: sgcWebSocket_Protocols
Edition: Professional

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Server: TsgcWSComponent_Server` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | `__property TsgcWSComponent_Server * Server;` | References the TsgcWebSocketServer that carries WAMP v1 frames over accepted WebSocket connections. |
| `Broker: TsgcWSProtocol_Broker_Server` | [TsgcWSProtocol_Broker_Server](../types/TsgcWSProtocol_Broker_Server.md) | `__property TsgcWSProtocol_Broker_Server * Broker;` | Optional TsgcWSPServer_Broker that lets several server-side subprotocols share a single WebSocket server instead of each subprotocol owning its own Server. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Unique identifier that distinguishes this WAMP protocol handler inside the hosting server. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets build version of the WAMP server subprotocol component. |
| `Subscriptions: TsgcQueueListChannels` | [TsgcQueueListChannels](../types/TsgcQueueListChannels.md) | `__property TsgcQueueListChannels * Subscriptions;` |  |
| `UseMatchesMask: Boolean` | `Boolean` | `__property bool UseMatchesMask;` |  |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires on the server side when a WebSocket client finishes the handshake and attaches to the WAMP sub-protocol. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires on the server when a WAMP client closes its WebSocket transport or the server drops it. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` | Fires for incoming text frames from a client that the WAMP decoder did not route to a dedicated RPC or PubSub event. |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` | Fires when a client sends a binary WebSocket frame that is not part of the standard WAMP v1 text protocol. |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` | Fires for each fragment of a multi-frame WebSocket message received from a client before the payload is reassembled. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires when the server detects a transport or protocol-level error on a WAMP client connection. |
| `OnRawMessage: TsgcWSRawMessageEvent` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | `__property TsgcWSRawMessageEvent OnRawMessage;` | Fires before WAMP decoding, letting the server inspect every incoming text frame and optionally suppress further processing. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fires when a Delphi exception is raised inside the server's worker threads or user event handlers. |
| `OnBeforeSubscription: TsgcWSBeforeSubscriptionEvent` | [TsgcWSBeforeSubscriptionEvent](../types/TsgcWSBeforeSubscriptionEvent.md) | `__property TsgcWSBeforeSubscriptionEvent OnBeforeSubscription;` | Fires when a client sends a SUBSCRIBE frame, giving the server the chance to accept or reject the subscription. |
| `OnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | `__property TsgcWSSubscriptionEvent OnSubscription;` | Fires after a client subscription has been accepted and the broker has registered the client against the topic. |
| `OnUnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | `__property TsgcWSSubscriptionEvent OnUnSubscription;` | Fires when a client sends an UNSUBSCRIBE frame and the broker has removed it from the topic. |
| `OnCall: TsgcWSCallEvent` | [TsgcWSCallEvent](../types/TsgcWSCallEvent.md) | `__property TsgcWSCallEvent OnCall;` | Fires when a client invokes a remote procedure; the handler must respond through CallResult, CallProgressResult or CallError. |
| `OnBeforeCancelCall: TsgcWSBeforeCancelCallEvent` | [TsgcWSBeforeCancelCallEvent](../types/TsgcWSBeforeCancelCallEvent.md) | `__property TsgcWSBeforeCancelCallEvent OnBeforeCancelCall;` | Fires when a client asks to cancel an in-flight RPC, giving the server the chance to honour or refuse the request. |
| `OnPrefix: TsgcWSPrefixEvent` | [TsgcWSPrefixEvent](../types/TsgcWSPrefixEvent.md) | `__property TsgcWSPrefixEvent OnPrefix;` | Fires when a client sends a PREFIX frame, registering a shortcut (CURIE) that expands to a full URI. |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure CallResult(const aCallId: String; const aResult: String = '');
procedure CallProgressResult(const aCallId: String; const aResult: String = '');
procedure CallError(const aCallId, aErrorURI, aErrorDesc: String; const aErrorDetails: String = '');
procedure Event(const aTopicURI: String; const aEvent: String = '');
procedure EnterCS;
procedure LeaveCS;
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall CallResult(const UnicodeString aCallId, const UnicodeString aResult = '');
void __fastcall CallProgressResult(const UnicodeString aCallId, const UnicodeString aResult = '');
void __fastcall CallError(const UnicodeString aCallId, const UnicodeString aErrorURI, const UnicodeString aErrorDesc, const UnicodeString aErrorDetails = '');
void __fastcall Event(const UnicodeString aTopicURI, const UnicodeString aEvent = '');
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall BeforeDestruction();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `CallResult` | Sends a CALLRESULT reply (message type 3) to the caller with the successful outcome of a previously received RPC. |
| `CallProgressResult` | Sends an intermediate (progressive) result chunk to the caller while the RPC is still running; subsequent chunks or a final CallResult are expected. |
| `CallError` | Sends a CALLERROR reply (message type 4) to the caller when the remote procedure could not be executed or finished unsuccessfully. |
| `Event` | Publishes an EVENT message (type 8) to every client currently subscribed to the given topic URI. |

