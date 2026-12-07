# TsgcWSPServer_WAMP

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This is the Server Protocol WAMP Component.

This is the Server Protocol WAMP Component. You need to drop this component in the form and select a TsgcWebSocketServer Component using Server Property.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSProtocol_Broker_Server Broker { get; set; }` | [TsgcWSProtocol_Broker_Server](../types/TsgcWSProtocol_Broker_Server.md) | Optional TsgcWSPServer_Broker that lets several server-side subprotocols share a single WebSocket server instead of each subprotocol owning its own Server. |
| `string Guid { get; set; }` | `string` | Unique identifier that distinguishes this WAMP protocol handler inside the hosting server. |
| `string LastError { get; }` | `string` | |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `string Protocol { get; }` | `string` | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | References the TsgcWebSocketServer that carries WAMP v1 frames over accepted WebSocket connections. |
| `TsgcQueueListChannels Subscriptions { get; set; }` | [TsgcQueueListChannels](../types/TsgcQueueListChannels.md) | |
| `bool UseMatchesMask { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only string with the sgcWebSockets build version of the WAMP server subprotocol component. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBeforeCancelCall` | [TsgcWSBeforeCancelCallEvent](../types/TsgcWSBeforeCancelCallEvent.md) | Fires when a client asks to cancel an in-flight RPC, giving the server the chance to honour or refuse the request. |
| `OnBeforeSubscription` | [TsgcWSBeforeSubscriptionEvent](../types/TsgcWSBeforeSubscriptionEvent.md) | Fires when a client sends a SUBSCRIBE frame, giving the server the chance to accept or reject the subscription. |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | Fires when a client sends a binary WebSocket frame that is not part of the standard WAMP v1 text protocol. |
| `OnCall` | [TsgcWSCallEvent](../types/TsgcWSCallEvent.md) | Fires when a client invokes a remote procedure; the handler must respond through CallResult, CallProgressResult or CallError. |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fires on the server side when a WebSocket client finishes the handshake and attaches to the WAMP sub-protocol. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fires on the server when a WAMP client closes its WebSocket transport or the server drops it. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fires when the server detects a transport or protocol-level error on a WAMP client connection. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fires when a Delphi exception is raised inside the server's worker threads or user event handlers. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | Fires for each fragment of a multi-frame WebSocket message received from a client before the payload is reassembled. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | Fires for incoming text frames from a client that the WAMP decoder did not route to a dedicated RPC or PubSub event. |
| `OnPrefix` | [TsgcWSPrefixEvent](../types/TsgcWSPrefixEvent.md) | Fires when a client sends a PREFIX frame, registering a shortcut (CURIE) that expands to a full URI. |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnRawMessage` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | Fires before WAMP decoding, letting the server inspect every incoming text frame and optionally suppress further processing. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | Fires after a client subscription has been accepted and the broker has registered the client against the topic. |
| `OnUnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | Fires when a client sends an UNSUBSCRIBE frame and the broker has removed it from the topic. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void CallError(string aCallId, string aErrorURI, string aErrorDesc, string aErrorDetails)` | `void` | Sends a CALLERROR reply (message type 4) to the caller when the remote procedure could not be executed or finished unsuccessfully. |
| `void CallProgressResult(string aCallId, string aResult)` | `void` | Sends an intermediate (progressive) result chunk to the caller while the RPC is still running; subsequent chunks or a final CallResult are expected. |
| `void CallResult(string aCallId, string aResult)` | `void` | Sends a CALLRESULT reply (message type 3) to the caller with the successful outcome of a previously received RPC. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void Event(string aTopicURI, string aEvent)` | `void` | Publishes an EVENT message (type 8) to every client currently subscribed to the given topic URI. |
| `void LeaveCS()` | `void` | |
| `void QueueClear()` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |

## Method details

### CallError

Sends a CALLERROR reply (message type 4) to the caller when the remote procedure could not be executed or finished unsuccessfully.

```csharp
void CallError(string aCallId, string aErrorURI, string aErrorDesc, string aErrorDetails);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCallId` | `string` | Identifier generated by the client when it originally invoked the remote procedure; used to correlate the error reply with the pending call. |
| `aErrorURI` | `string` | URI (or CURIE) that uniquely identifies the error class, for example `http://example.com/error#not_authorized`. |
| `aErrorDesc` | `string` | Human-readable description of the error, useful for logging and debugging. |
| `aErrorDetails` | `string` | Optional application-specific error payload (for example a JSON object with extra context). Pass an empty string when not needed. |

**Remarks**

Invoke `CallError` from inside an `OnCall` handler (typically from the `except` branch) when the RPC cannot be fulfilled: invalid arguments, missing authorization, internal exception, timeout, etc. The server writes a WAMP `CALLERROR` frame `[4, CallID, ErrorURI, ErrorDesc, ErrorDetails]` to the caller and removes the call from the pending list, which means no further CallResult or CallProgressResult can be sent for the same `aCallId`. If `aCallId` is unknown (already replied to, cancelled or never registered) the method does nothing.

### CallProgressResult

Sends an intermediate (progressive) result chunk to the caller while the RPC is still running; subsequent chunks or a final CallResult are expected.

```csharp
void CallProgressResult(string aCallId, string aResult);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCallId` | `string` | Identifier generated by the client when the remote procedure was invoked. The call remains pending after sending a progress chunk, so the same `aCallId` is reused for every additional chunk and for the final CallResult. |
| `aResult` | `string` | Partial payload for this chunk. Any string value is allowed (number, text, JSON fragment, etc.); the caller receives the chunks in the same order they are sent. |

**Remarks**

Use this method when a single RPC produces more than one piece of data (streaming responses, paged results, long-running calculations, etc.). Each invocation writes a WAMP `CALL_PROGRESS_RESULT` frame to the caller but, unlike CallResult, it does not remove the call from the pending list: the server must eventually finish the exchange by calling CallResult (success) or CallError (failure) with the same `aCallId`. If `aCallId` does not correspond to a pending call the method silently does nothing. Example: for a procedure that yields 20 items, send items 1..19 with `CallProgressResult` and item 20 with `CallResult`.

### CallResult

Sends a CALLRESULT reply (message type 3) to the caller with the successful outcome of a previously received RPC.

```csharp
void CallResult(string aCallId, string aResult);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCallId` | `string` | Identifier generated by the client when it originally invoked the remote procedure; used to correlate the reply with the pending call. |
| `aResult` | `string` | Outcome payload returned to the caller. Can be any value serialized as a String (number, quoted text, JSON object, JSON array, etc.). |

**Remarks**

Call this method from inside an `OnCall` handler (or later, asynchronously) once the execution of the remote procedure has finished successfully. The server looks up the connection associated with `aCallId`, serializes a WAMP `CALLRESULT` frame `[3, CallID, Result]`, dispatches it to the caller and removes the call from the pending list. If `aCallId` is not found (the call was never registered, or was already replied to/cancelled), the method does nothing. For RPCs that produce several chunks, use CallProgressResult for the intermediate pieces and `CallResult` for the final one; to report a failure use CallError instead.

### Event

Publishes an EVENT message (type 8) to every client currently subscribed to the given topic URI.

```csharp
void Event(string aTopicURI, string aEvent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopicURI` | `string` | URI (or CURIE) of the PubSub channel whose subscribers will receive the event, for example `http://example.com/simple`. |
| `aEvent` | `string` | Event payload delivered to each subscriber. Any serialized value is allowed (plain text, number, JSON object, JSON array, etc.). |

**Remarks**

This is the server-side broadcast entry point for WAMP v1 PubSub. The broker walks the list of connections subscribed to `aTopicURI` and writes a WAMP `EVENT` frame `[8, TopicURI, Event]` to each of them; connections that are not subscribed to the topic are skipped. If no client is currently subscribed, the event is simply discarded. The topic URI used here must match the one clients passed to `Subscribe` (or be covered by a known prefix registered through `OnPrefix`). Use this method to push server-originated notifications; client-originated publishes arrive through the normal PUBLISH pipeline and are re-dispatched by the broker automatically.

