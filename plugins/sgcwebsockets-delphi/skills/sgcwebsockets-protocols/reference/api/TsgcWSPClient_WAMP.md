# TsgcWSPClient_WAMP

unit: sgcWebSocket_Protocols
Edition: Professional

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | `__property TsgcWSComponent_WSClient * Client;` | References the TsgcWebSocketClient that carries WAMP v1 frames over a WebSocket connection. |
| `Broker: TsgcWSProtocol_Broker_Client` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | `__property TsgcWSProtocol_Broker_Client * Broker;` | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets build version of the WAMP subprotocol component. |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `Guid: String` | `String` | `__property UnicodeString Guid;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires when the underlying WebSocket (or raw TCP) transport has successfully connected to the server. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires when the underlying transport closes, ending the current WAMP session. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` | Fires for incoming text frames that the WAMP decoder did not route to a higher-level RPC or PubSub handler. |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` | Fires when the server sends a binary WebSocket frame that is not part of the standard WAMP v1 text protocol. |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` | Fires for each fragment of a multi-frame WebSocket message before reassembly. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires when the component detects a transport or protocol-level error condition. |
| `OnRawMessage: TsgcWSRawMessageEvent` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | `__property TsgcWSRawMessageEvent OnRawMessage;` | Fires before WAMP decoding, giving the application first look at every incoming text frame with an option to suppress further processing. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fires when a Delphi exception is raised inside one of the component's worker threads or event handlers. |
| `OnWelcome: TsgcWSWelcomeEvent` | [TsgcWSWelcomeEvent](../types/TsgcWSWelcomeEvent.md) | `__property TsgcWSWelcomeEvent OnWelcome;` | Fires when the server's WELCOME frame has been received, signalling that the WAMP session is fully open and ready for RPC and PubSub calls. |
| `OnCallResult: TsgcWSCallResultEvent` | [TsgcWSCallResultEvent](../types/TsgcWSCallResultEvent.md) | `__property TsgcWSCallResultEvent OnCallResult;` | Fires once per successful RPC to deliver the final result of a Call invocation. |
| `OnCallProgressResult: TsgcWSCallProgresslResultEvent` | [TsgcWSCallProgresslResultEvent](../types/TsgcWSCallProgresslResultEvent.md) | `__property TsgcWSCallProgresslResultEvent OnCallProgressResult;` | Fires for each interim chunk of a streaming RPC before the final result arrives via OnCallResult. |
| `OnCallError: TsgcWSCallErrorEvent` | [TsgcWSCallErrorEvent](../types/TsgcWSCallErrorEvent.md) | `__property TsgcWSCallErrorEvent OnCallError;` | Fires when a remote procedure invoked by Call fails on the server or is rejected. |
| `OnEvent: TsgcWSEvent` | [TsgcWSEvent](../types/TsgcWSEvent.md) | `__property TsgcWSEvent OnEvent;` | Fires when a published event arrives on a topic this client has previously subscribed to. |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure Prefix(const aPrefix, aURI: String);
procedure Subscribe(const aTopicURI: String);
procedure UnSubscribe(const aTopicURI: String);
procedure Call(const aCallId, aProcURI: String; aArguments: String = '');
procedure CancelCall(const aCallId: string);
procedure Publish(const aTopicURI, aEvent: string; const aExclude: string = ''; const aEligible: String = '');
procedure WriteData(const aText: String);
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall Prefix(const UnicodeString aPrefix, const UnicodeString aURI);
void __fastcall Subscribe(const UnicodeString aTopicURI);
void __fastcall UnSubscribe(const UnicodeString aTopicURI);
void __fastcall Call(const UnicodeString aCallId, const UnicodeString aProcURI, UnicodeString aArguments = '');
void __fastcall CancelCall(const UnicodeString aCallId);
void __fastcall Publish(const UnicodeString aTopicURI, const UnicodeString aEvent, const UnicodeString aExclude = '', const UnicodeString aEligible = '');
void __fastcall WriteData(const UnicodeString aText);
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `Prefix` | Registers a short label that expands to a full URI, letting later Call, Subscribe and Publish frames use a compact notation. |
| `Subscribe` | Registers interest in a PubSub topic so that matching events are delivered to the OnEvent handler. |
| `UnSubscribe` | Cancels a prior subscription so that further events on the topic no longer reach this client. |
| `Call` | Invokes a remote procedure identified by its URI and correlates the eventual result or error to the supplied call id. |
| `CancelCall` | Requests cancellation of an in-flight RPC previously started with Call. |
| `Publish` | Broadcasts an event payload to every subscriber of the given topic, with optional exclude/eligible session lists. |
| `WriteData` | Sends a pre-built text or binary WAMP frame directly over the underlying WebSocket transport. |

