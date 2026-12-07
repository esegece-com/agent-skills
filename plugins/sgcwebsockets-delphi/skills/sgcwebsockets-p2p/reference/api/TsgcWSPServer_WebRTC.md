# TsgcWSPServer_WebRTC

unit: sgcWebSocket_Protocols
Edition: Professional

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

This is the Server Protocol WebRTC Component.

This is the Server Protocol WebRTC Component. You need to drop this component in the form and select a TsgcWebSocketServer Component using Server Property.

WebRTC Protocol requires STUN/TURN server, demos use public STUN/TURN servers for testing purposes. In order to put in a production system, a dedicated STUN/TURN server is required.

**Registered users** can download compiled binaries of **Coturn server for Windows**. Read more about COTURN STUN/TURN.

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

## Method details

### Broadcast

Sends a text payload to every peer subscribed to the signalling channel, optionally excluding or targeting specific connections.

```pascal
procedure Broadcast(aMessage: string; aChannel: string = ''; Exclude: String = ''; Include: String = '');
```

```cpp
void __fastcall Broadcast(UnicodeString aMessage, UnicodeString aChannel = '', UnicodeString Exclude = '', UnicodeString Include = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `string` | Text payload delivered to the subscribers; usually a chat line, a room notice or application-specific metadata that sits alongside the SDP/ICE relay. |
| `aChannel` | `string` | Channel (room) the broadcast is scoped to. When empty, the frame is sent to every connected peer regardless of their subscriptions. |
| `Exclude` | `String` | GUID of a connection that must be skipped — typically the sender, so it does not echo its own message back. |
| `Include` | `String` | GUID of a single target connection: when set, only that peer receives the frame, overriding the channel fan-out. |

**Remarks**

Wraps the text in the signalling envelope as a `sgc@broadcast` method on the requested channel and dispatches it through the base subscription server. Unlike the peer-to-peer `sgc@webrtc` relay that carries SDP offers/answers and ICE candidates, `Broadcast` is an application-level chat/control channel shared by every subscriber of a room. Call it from the server whenever you need to push a snapshot, moderation event or out-of-band notice to all peers that joined a specific signalling room.

**Example**

```pascal
// push a room notice to every peer in channel "room-42"
WebRTCSrv.Broadcast('{"type":"notice","text":"recording started"}',
  'room-42');
```

### WriteData

Sends a text payload to a single connected peer identified by its connection GUID.

```pascal
function WriteData(aGuid, aMessage: string): Boolean;
```

```cpp
bool __fastcall WriteData(UnicodeString aGuid, UnicodeString aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGuid` | `string` | GUID of the target connection (the value of `TsgcWSConnection.Guid` captured in `OnConnect` or returned to the peer at handshake time). |
| `aMessage` | `string` | Text payload to deliver; wrapped in the signalling envelope with an empty `Method` and `Channel` before being sent out. |

**Returns:** `True` if a live connection with that GUID was found and the frame was queued for delivery; `False` when no such peer is connected. (`Boolean`)

**Remarks**

Low-level unicast primitive: targets a specific peer by GUID regardless of channel subscriptions, which makes it the right call for acknowledgments, server-initiated invitations or direct administrative messages. The payload is wrapped in a signalling envelope so the JavaScript shim can deliver it to the browser's application callback; it does not itself carry an SDP offer/answer or ICE candidate — those relays are triggered automatically by the peer-to-peer `sgc@webrtc` flow when clients negotiate.

**Example**

```pascal
// greet the peer that just joined with a welcome payload
procedure TForm1.WebRTCConnect(Connection: TsgcWSConnection);
begin
  WebRTCSrv.WriteData(Connection.Guid, '{"type":"welcome"}');
end;
```

