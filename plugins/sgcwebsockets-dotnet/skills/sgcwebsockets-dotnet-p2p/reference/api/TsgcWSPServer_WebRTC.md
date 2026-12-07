# TsgcWSPServer_WebRTC

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This is the Server Protocol WebRTC Component.

This is the Server Protocol WebRTC Component. You need to drop this component in the form and select a TsgcWebSocketServer Component using Server Property.

WebRTC Protocol requires STUN/TURN server, demos use public STUN/TURN servers for testing purposes. In order to put in a production system, a dedicated STUN/TURN server is required.

**Registered users** can download compiled binaries of **Coturn server for Windows**. Read more about COTURN STUN/TURN.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSProtocol_Broker_Server Broker { get; set; }` | [TsgcWSProtocol_Broker_Server](../types/TsgcWSProtocol_Broker_Server.md) | Optional TsgcWSPServer_Broker that lets several server-side subprotocols share a single WebSocket server instead of each subprotocol owning its own Server. |
| `string Guid { get; set; }` | `string` | Unique identifier that tags subscription channels owned by this WebRTC signalling handler. |
| `string LastError { get; }` | `string` | |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `string Protocol { get; }` | `string` | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | References the TsgcWebSocketServer that delivers the WebRTC signalling subprotocol over WebSocket connections. |
| `TsgcQueueListChannels Subscriptions { get; set; }` | [TsgcQueueListChannels](../types/TsgcQueueListChannels.md) | |
| `bool UseMatchesMask { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only string with the sgcWebSockets build version of the WebRTC signalling server subprotocol component. |
| `TsgcWSWebRTC_Options WebRTC { get; set; }` | [TsgcWSWebRTC_Options](../types/TsgcWSWebRTC_Options.md) | Signalling configuration: the list of STUN/TURN ICE server URIs pushed to joining peers and the hang-up policy for closed sessions. |
| `TsgcThreadSafeStringList WebRTCSubscriptions { get; set; }` | [TsgcThreadSafeStringList](../types/TsgcThreadSafeStringList.md) | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBeforeSubscription` | [TsgcWSBeforeSubscriptionEvent](../types/TsgcWSBeforeSubscriptionEvent.md) | Fires when a peer asks to join a signalling channel, giving the server the chance to accept or reject the subscription. |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | Fires when a peer sends a binary WebSocket frame that is not part of the JSON-text signalling protocol. |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fires on the server once a peer finishes the WebSocket handshake and attaches to the WebRTC signalling subprotocol. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fires on the server when a signalling peer closes its transport or the server drops it. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fires when the server detects a transport or protocol-level error on a signalling connection. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fires when a Delphi exception is raised inside the server's worker threads or user event handlers. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | Fires for each fragment of a multi-frame WebSocket message received from a peer before the payload is reassembled. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | Fires for incoming text frames that the signalling decoder did not route to a dedicated subscription or WebRTC relay event. |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnRawMessage` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | Fires before signalling decoding, letting the server inspect every incoming text frame and optionally suppress further processing. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | Fires after a peer subscription has been accepted and the signalling server has registered the peer on the channel. |
| `OnUnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | Fires when a peer leaves a signalling channel and the server has removed it from the subscriber list. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Broadcast(string aMessage, string aChannel, string Exclude, string Include)` | `void` | Sends a text payload to every peer subscribed to the signalling channel, optionally excluding or targeting specific connections. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void LeaveCS()` | `void` | |
| `void QueueClear()` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `bool WriteData(string aGuid, string aMessage)` | `bool` | Sends a text payload to a single connected peer identified by its connection GUID. |

## Method details

### Broadcast

Sends a text payload to every peer subscribed to the signalling channel, optionally excluding or targeting specific connections.

```csharp
void Broadcast(string aMessage, string aChannel, string Exclude, string Include);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `string` | Text payload delivered to the subscribers; usually a chat line, a room notice or application-specific metadata that sits alongside the SDP/ICE relay. |
| `aChannel` | `string` | Channel (room) the broadcast is scoped to. When empty, the frame is sent to every connected peer regardless of their subscriptions. |
| `Exclude` | `string` | GUID of a connection that must be skipped — typically the sender, so it does not echo its own message back. |
| `Include` | `string` | GUID of a single target connection: when set, only that peer receives the frame, overriding the channel fan-out. |

**Remarks**

Wraps the text in the signalling envelope as a `sgc@broadcast` method on the requested channel and dispatches it through the base subscription server. Unlike the peer-to-peer `sgc@webrtc` relay that carries SDP offers/answers and ICE candidates, `Broadcast` is an application-level chat/control channel shared by every subscriber of a room. Call it from the server whenever you need to push a snapshot, moderation event or out-of-band notice to all peers that joined a specific signalling room.

### WriteData

Sends a text payload to a single connected peer identified by its connection GUID.

```csharp
bool WriteData(string aGuid, string aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGuid` | `string` | GUID of the target connection (the value of `TsgcWSConnection.Guid` captured in `OnConnect` or returned to the peer at handshake time). |
| `aMessage` | `string` | Text payload to deliver; wrapped in the signalling envelope with an empty `Method` and `Channel` before being sent out. |

**Returns:** `True` if a live connection with that GUID was found and the frame was queued for delivery; `False` when no such peer is connected. (`bool`)

**Remarks**

Low-level unicast primitive: targets a specific peer by GUID regardless of channel subscriptions, which makes it the right call for acknowledgments, server-initiated invitations or direct administrative messages. The payload is wrapped in a signalling envelope so the JavaScript shim can deliver it to the browser's application callback; it does not itself carry an SDP offer/answer or ICE candidate — those relays are triggered automatically by the peer-to-peer `sgc@webrtc` flow when clients negotiate.

