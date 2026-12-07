# TsgcWSPServer_WebRTC

unit: sgcWebSocket_Protocols
Edition: Professional

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Server: TsgcWSComponent_Server` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | `__property TsgcWSComponent_Server * Server;` | References the TsgcWebSocketServer that delivers the WebRTC signalling subprotocol over WebSocket connections. |
| `Broker: TsgcWSProtocol_Broker_Server` | [TsgcWSProtocol_Broker_Server](../types/TsgcWSProtocol_Broker_Server.md) | `__property TsgcWSProtocol_Broker_Server * Broker;` | Optional TsgcWSPServer_Broker that lets several server-side subprotocols share a single WebSocket server instead of each subprotocol owning its own Server. |
| `WebRTC: TsgcWSWebRTC_Options` | [TsgcWSWebRTC_Options](../types/TsgcWSWebRTC_Options.md) | `__property TsgcWSWebRTC_Options * WebRTC;` | Signalling configuration: the list of STUN/TURN ICE server URIs pushed to joining peers and the hang-up policy for closed sessions. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Unique identifier that tags subscription channels owned by this WebRTC signalling handler. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets build version of the WebRTC signalling server subprotocol component. |
| `WebRTCSubscriptions: TsgcThreadSafeStringList` | [TsgcThreadSafeStringList](../types/TsgcThreadSafeStringList.md) | `__property TsgcThreadSafeStringList * WebRTCSubscriptions;` |  |
| `Subscriptions: TsgcQueueListChannels` | [TsgcQueueListChannels](../types/TsgcQueueListChannels.md) | `__property TsgcQueueListChannels * Subscriptions;` |  |
| `UseMatchesMask: Boolean` | `Boolean` | `__property bool UseMatchesMask;` |  |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires on the server once a peer finishes the WebSocket handshake and attaches to the WebRTC signalling subprotocol. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires on the server when a signalling peer closes its transport or the server drops it. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` | Fires for incoming text frames that the signalling decoder did not route to a dedicated subscription or WebRTC relay event. |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` | Fires when a peer sends a binary WebSocket frame that is not part of the JSON-text signalling protocol. |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` | Fires for each fragment of a multi-frame WebSocket message received from a peer before the payload is reassembled. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires when the server detects a transport or protocol-level error on a signalling connection. |
| `OnBeforeSubscription: TsgcWSBeforeSubscriptionEvent` | [TsgcWSBeforeSubscriptionEvent](../types/TsgcWSBeforeSubscriptionEvent.md) | `__property TsgcWSBeforeSubscriptionEvent OnBeforeSubscription;` | Fires when a peer asks to join a signalling channel, giving the server the chance to accept or reject the subscription. |
| `OnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | `__property TsgcWSSubscriptionEvent OnSubscription;` | Fires after a peer subscription has been accepted and the signalling server has registered the peer on the channel. |
| `OnUnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | `__property TsgcWSSubscriptionEvent OnUnSubscription;` | Fires when a peer leaves a signalling channel and the server has removed it from the subscriber list. |
| `OnRawMessage: TsgcWSRawMessageEvent` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | `__property TsgcWSRawMessageEvent OnRawMessage;` | Fires before signalling decoding, letting the server inspect every incoming text frame and optionally suppress further processing. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fires when a Delphi exception is raised inside the server's worker threads or user event handlers. |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure Broadcast(aMessage: string; aChannel: string = ''; Exclude: String = ''; Include: String = '');
function WriteData(aGuid, aMessage: string): Boolean;
procedure EnterCS;
procedure LeaveCS;
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall Broadcast(UnicodeString aMessage, UnicodeString aChannel = '', UnicodeString Exclude = '', UnicodeString Include = '');
bool __fastcall WriteData(UnicodeString aGuid, UnicodeString aMessage);
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall BeforeDestruction();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `Broadcast` | Sends a text payload to every peer subscribed to the signalling channel, optionally excluding or targeting specific connections. |
| `WriteData` | Sends a text payload to a single connected peer identified by its connection GUID. |

