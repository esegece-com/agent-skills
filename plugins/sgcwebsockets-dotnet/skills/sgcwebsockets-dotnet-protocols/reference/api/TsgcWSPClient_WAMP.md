# TsgcWSPClient_WAMP

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This is the Client Protocol WAMP Component.

This is the Client Protocol WAMP Component. You need to drop this component in the form and select a TsgcWebSocketClient Component using Client Property.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | References the TsgcWebSocketClient that carries WAMP v1 frames over a WebSocket connection. |
| `string Guid { get; set; }` | `string` | |
| `string LastError { get; }` | `string` | |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `string Protocol { get; }` | `string` | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only string with the sgcWebSockets build version of the WAMP subprotocol component. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | Fires when the server sends a binary WebSocket frame that is not part of the standard WAMP v1 text protocol. |
| `OnCallError` | [TsgcWSCallErrorEvent](../types/TsgcWSCallErrorEvent.md) | Fires when a remote procedure invoked by Call fails on the server or is rejected. |
| `OnCallProgressResult` | [TsgcWSCallProgresslResultEvent](../types/TsgcWSCallProgresslResultEvent.md) | Fires for each interim chunk of a streaming RPC before the final result arrives via OnCallResult. |
| `OnCallResult` | [TsgcWSCallResultEvent](../types/TsgcWSCallResultEvent.md) | Fires once per successful RPC to deliver the final result of a Call invocation. |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fires when the underlying WebSocket (or raw TCP) transport has successfully connected to the server. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fires when the underlying transport closes, ending the current WAMP session. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fires when the component detects a transport or protocol-level error condition. |
| `OnEvent` | [TsgcWSEvent](../types/TsgcWSEvent.md) | Fires when a published event arrives on a topic this client has previously subscribed to. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fires when a Delphi exception is raised inside one of the component's worker threads or event handlers. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | Fires for each fragment of a multi-frame WebSocket message before reassembly. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | Fires for incoming text frames that the WAMP decoder did not route to a higher-level RPC or PubSub handler. |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnRawMessage` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | Fires before WAMP decoding, giving the application first look at every incoming text frame with an option to suppress further processing. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnWelcome` | [TsgcWSWelcomeEvent](../types/TsgcWSProtocol_WAMP_Client.TsgcWSWelcomeEvent.md) | Fires when the server's WELCOME frame has been received, signalling that the WAMP session is fully open and ready for RPC and PubSub calls. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Call(string aCallId, string aProcURI, string aArguments)` | `void` | Invokes a remote procedure identified by its URI and correlates the eventual result or error to the supplied call id. |
| `void CancelCall(string aCallId)` | `void` | Requests cancellation of an in-flight RPC previously started with Call. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void LeaveCS()` | `void` | |
| `void Prefix(string aPrefix, string aURI)` | `void` | Registers a short label that expands to a full URI, letting later Call, Subscribe and Publish frames use a compact notation. |
| `void Publish(string aTopicURI, string aEvent, string aExclude, string aEligible)` | `void` | Broadcasts an event payload to every subscriber of the given topic, with optional exclude/eligible session lists. |
| `void QueueClear()` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Subscribe(string aTopicURI)` | `void` | Registers interest in a PubSub topic so that matching events are delivered to the OnEvent handler. |
| `void UnSubscribe(string aTopicURI)` | `void` | Cancels a prior subscription so that further events on the topic no longer reach this client. |
| `void WriteData(string aText)` | `void` | Sends a pre-built text or binary WAMP frame directly over the underlying WebSocket transport. |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` | Sends a pre-built text or binary WAMP frame directly over the underlying WebSocket transport. |

## Method details

### Call

Invokes a remote procedure identified by its URI and correlates the eventual result or error to the supplied call id.

```csharp
void Call(string aCallId, string aProcURI, string aArguments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCallId` | `string` | Caller-generated unique identifier echoed back in `OnCallResult`, `OnCallProgressResult` or `OnCallError`; typically a GUID so that concurrent calls can be routed to their continuations. |
| `aProcURI` | `string` | Fully-qualified URI of the remote procedure, or a shortcut of the form `prefix:name` resolved through a prior `Prefix` registration. |
| `aArguments` | `string` | Optional JSON payload with the call arguments. Pass a JSON array for positional arguments or a JSON object for named arguments; leave empty when the procedure takes none. |

**Remarks**

Sends a WAMP v1 `CALL` message (type id 2) over the active transport. The call is asynchronous: the method returns as soon as the frame is queued and the outcome is delivered later through one of the RPC events. The server may stream interim results via `OnCallProgressResult` before firing the final `OnCallResult` or `OnCallError`. To abort an in-flight call, invoke `CancelCall` with the same `aCallId`.

### CancelCall

Requests cancellation of an in-flight RPC previously started with Call.

```csharp
void CancelCall(string aCallId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCallId` | `string` | Identifier of the outstanding call to abort. Must match the `aCallId` passed to a previous `Call` that has not yet completed. |

**Remarks**

Sends a WAMP v1 `CALL_CANCEL` frame for the given id. Cancellation is advisory: the server may still deliver a final `OnCallResult` if processing has already completed, or fire `OnCallError` with a cancellation error URI. The client must continue to accept the next event for that id so that local bookkeeping (pending-call dictionaries, timers) can be cleared deterministically.

### Prefix

Registers a short label that expands to a full URI, letting later Call, Subscribe and Publish frames use a compact notation.

```csharp
void Prefix(string aPrefix, string aURI);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPrefix` | `string` | Short label used in subsequent CURIEs (for example `calc`). The label is local to this WAMP session only. |
| `aURI` | `string` | Fully-qualified URI the prefix expands to (for example `http://example.com/simple/calc#`). Usually ends with `#` or `/` so the suffix concatenates cleanly. |

**Remarks**

Sends a WAMP v1 `PREFIX` frame (type id 1). Conceptually similar to an XML-namespace alias: once registered, any `Call`, `Subscribe`, `UnSubscribe` or `Publish` can reference `prefix:name` instead of the full URI, which shortens payloads on busy sessions. Prefixes persist only for the lifetime of the current session; re-register them after reconnect. The server maintains the mapping per-client, so different clients can use the same short label for different URIs.

### Publish

Broadcasts an event payload to every subscriber of the given topic, with optional exclude/eligible session lists.

```csharp
void Publish(string aTopicURI, string aEvent, string aExclude, string aEligible);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopicURI` | `string` | Fully-qualified URI of the topic, or a `prefix:name` CURIE previously registered with `Prefix`. |
| `aEvent` | `string` | Event payload, typically JSON. Delivered verbatim to every subscriber in the `Event` argument of `OnEvent`. |
| `aExclude` | `string` | Optional JSON array of session ids that must NOT receive the event (blacklist). Pass `"true"` to exclude the publisher itself when the server supports the eligible/excludeMe extension. |
| `aEligible` | `string` | Optional JSON array of session ids that are the only recipients allowed (whitelist). Leave empty to broadcast to all subscribers not covered by `aExclude`. |

**Remarks**

Sends a WAMP v1 `PUBLISH` frame (type id 7). PubSub is fire-and-forget: there is no acknowledgement from the server and no delivery confirmation to the publisher. The event fans out to every session whose `Subscribe` URI matches `aTopicURI` exactly (WAMP v1 does not support wildcard topics). Use `aExclude` and `aEligible` together to implement private rooms or to prevent echo-back to the sender.

### Subscribe

Registers interest in a PubSub topic so that matching events are delivered to the OnEvent handler.

```csharp
void Subscribe(string aTopicURI);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopicURI` | `string` | Fully-qualified URI of the topic, or a `prefix:name` CURIE previously registered with `Prefix`. Matching is literal — WAMP v1 does not support wildcards. |

**Remarks**

Sends a WAMP v1 `SUBSCRIBE` frame (type id 5). The server silently accepts the subscription; no acknowledgement event is raised. From that moment on, any `PUBLISH` whose topic matches `aTopicURI` fires `OnEvent` on this client. Subscriptions last until the session ends or `UnSubscribe` is called; they do not survive reconnects, so re-subscribe from `OnWelcome` when a new session is established.

### UnSubscribe

Cancels a prior subscription so that further events on the topic no longer reach this client.

```csharp
void UnSubscribe(string aTopicURI);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopicURI` | `string` | Fully-qualified URI (or prefixed CURIE) of the topic to cancel. Must match the URI used in the original `Subscribe` call exactly. |

**Remarks**

Sends a WAMP v1 `UNSUBSCRIBE` frame (type id 6). Like `Subscribe`, the server performs the operation silently; there is no acknowledgement callback. After unsubscribing, in-flight events already queued on the wire may still surface one more time in `OnEvent`, so handlers should tolerate late deliveries. Closing the WebSocket also clears every subscription, removing the need to call this method on shutdown.

### WriteData

Sends a pre-built text or binary WAMP frame directly over the underlying WebSocket transport.

```csharp
void WriteData(string aText);
void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Ready-to-send WAMP JSON text frame (for example `[2,"id","proc"]` for a CALL). Transmitted verbatim as a WebSocket text frame. |
| `aStream` | `Stream` | Source stream whose bytes are sent as a binary WebSocket frame. The current position is respected and the stream is read forward. |
| `aSize` | `int` | Number of bytes to send from the current position. Pass `0` to transmit from the current position to the end of the stream. |
| `aStreaming` | `TwsStreaming` | Fragmentation mode: `stmNone` sends the payload as a single frame; `stmStart`, `stmContinue` and `stmEnd` emit WebSocket continuation frames when the payload is split into chunks. |

**Remarks**

Low-level escape hatch for emitting experimental or server-specific WAMP messages that the high-level API (`Call`, `Subscribe`, `Publish`, etc.) does not expose. The text is written verbatim, so the caller is responsible for producing a well-formed WAMP array payload. Misuse can desynchronise the session or cause the server to disconnect the client.

Binary companion of the text overload. WAMP v1 is a JSON-over-text protocol, so this form is intended for companion payloads (for example hand-crafted ping frames, out-of-band file transfers or experimental extensions) rather than standard RPC/PubSub traffic. Bypasses all WAMP bookkeeping — no `OnCallResult`, `OnCallError` or `OnEvent` correlation is performed for data sent this way.

