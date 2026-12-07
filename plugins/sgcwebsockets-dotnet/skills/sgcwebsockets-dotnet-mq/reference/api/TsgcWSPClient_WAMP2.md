# TsgcWSPClient_WAMP2

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This is the Client Protocol WAMP2 Component.

This is the Client Protocol WAMP2 Component. You need to drop this component in the form and select a TsgcWebSocketClient Component using Client Property.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | References the TsgcWebSocketClient that carries WAMP 2.0 frames over a WebSocket connection. |
| `string Guid { get; set; }` | `string` | |
| `string LastError { get; }` | `string` | |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `string Protocol { get; }` | `string` | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only string with the sgcWebSockets build version of the WAMP 2.0 subprotocol component. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | Fires when the router sends a binary WebSocket frame, typically carrying a MsgPack-serialised WAMP message. |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fires when the underlying WebSocket transport has successfully connected to the router. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fires when the underlying transport closes, ending the current WAMP 2.0 session. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fires when the component detects a transport or protocol-level error condition. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | Fires for each fragment of a multi-frame WebSocket message before reassembly. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | Fires for incoming text frames that the WAMP 2.0 decoder did not route to a higher-level RPC or PubSub handler. |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnRawMessage` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | Fires before WAMP 2.0 decoding, giving the application first look at every incoming text frame with an option to suppress further processing. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnWAMPAbort` | [TsgcWSAbortEvent](../types/TsgcWSAbortEvent.md) | Fires when the router aborts the opening of a WAMP session by sending an `ABORT` message. |
| `OnWAMPChallenge` | [TsgcWSChallengeEvent](../types/TsgcWSChallengeEvent.md) | Fires when the router sends a `CHALLENGE` requesting the client authenticate against the realm. |
| `OnWAMPError` | [TsgcWSErrorEvent](../types/TsgcWSProtocol_WAMP2_Client.TsgcWSErrorEvent.md) | Fires when the router returns an `ERROR` message in response to any outgoing WAMP request. |
| `OnWAMPEvent` | [TsgcWSEventEvent](../types/TsgcWSEventEvent.md) | Fires when the broker delivers a published `EVENT` on a topic the client has subscribed to. |
| `OnWAMPGoodBye` | [TsgcWSGoodByeEvent](../types/TsgcWSGoodByeEvent.md) | Fires when the router closes the WAMP session by sending a `GOODBYE` message. |
| `OnWAMPPublished` | [TsgcWSPublishedEvent](../types/TsgcWSPublishedEvent.md) | Fires when the broker acknowledges an acknowledged publication with a `PUBLISHED` message. |
| `OnWAMPRegistered` | [TsgcWSRegisteredEvent](../types/TsgcWSRegisteredEvent.md) | Fires when the dealer confirms a procedure registration with a `REGISTERED` message. |
| `OnWAMPResult` | [TsgcWSResultEvent](../types/TsgcWSResultEvent.md) | Fires on the caller side when the dealer returns a `RESULT` for a previously issued remote call. |
| `OnWAMPSession` | [TsgcWSSessionEvent](../types/TsgcWSProtocol_WAMP2_Client.TsgcWSSessionEvent.md) | Fires before the client sends the initial `HELLO` message so the application can supply realm and session details. |
| `OnWAMPSubscribed` | [TsgcWSSubscribedEvent](../types/TsgcWSSubscribedEvent.md) | Fires when the broker confirms a subscription with a `SUBSCRIBED` message. |
| `OnWAMPUnRegistered` | [TsgcWSUnRegisteredEvent](../types/TsgcWSUnRegisteredEvent.md) | Fires when the dealer confirms procedure removal with an `UNREGISTERED` message. |
| `OnWAMPUnsubscribed` | [TsgcWSUnsubscribedEvent](../types/TsgcWSUnsubscribedEvent.md) | Fires when the broker acknowledges a successful `UNSUBSCRIBE` with an `UNSUBSCRIBED` message. |
| `OnWAMPWelcome` | [TsgcWSWelcomeEvent](../types/TsgcWSProtocol_WAMP2_Client.TsgcWSWelcomeEvent.md) | Fires when the router confirms the session with a `WELCOME` message carrying the assigned session id. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Abort(string aDetails, string aReason)` | `void` | Aborts a session that is still being opened by sending an ABORT message before the WELCOME handshake completes. |
| `void Call(string aProcedure, string aArguments, string aArgumentsKw, string aOptions, long aRequestId)` | `void` | Invokes a remote procedure by URI, forwarding positional and keyword arguments to the dealer. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void GoodBye(string aDetails, string aReason)` | `void` | Closes an established WAMP session cleanly by emitting a GOODBYE message with a reason URI and optional details dictionary. |
| `void Invocation(long aRegistrationId, string aDetails, string aArguments, string aArgumentsKw, long aRequestId)` | `void` | Returns a successful result (YIELD) to the dealer in response to an INVOCATION dispatched to this callee. |
| `void InvocationError(long aRequestId, string aDetails, string aTopic, string aArguments, string aArgumentsKw)` | `void` | Returns an error URI and details to the dealer when the callee cannot fulfil an INVOCATION. |
| `void LeaveCS()` | `void` | |
| `void Publish(string aTopic, string aArguments, string aArgumentsKw, string aOptions, long aRequestId)` | `void` | Publishes an event to a topic with optional positional and keyword argument payloads. |
| `void QueueClear()` | `void` | |
| `void RegisterCall(string aProcedure, string aOptions, long aRequestId)` | `void` | Announces a callee-side endpoint to the dealer so that matching CALLs are routed back as INVOCATIONs. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Subscribe(string aTopic, string aOptions, long aRequestId)` | `void` | Registers interest in a PubSub topic URI; the broker later replies with a SUBSCRIBED carrying the subscription id. |
| `void UnRegisterCall(long aRegistrationId, long aRequestId)` | `void` | Revokes a previously registered procedure using the registration id issued by the dealer. |
| `void UnSubscribe(long aSubscriptionId, long aRequestId)` | `void` | Cancels a prior subscription identified by the subscription id originally handed out by the broker. |
| `void WriteData(string aText)` | `void` | Low-level escape hatch to emit a pre-built WAMP2 text or binary frame directly over the underlying WebSocket. |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` | Low-level escape hatch to emit a pre-built WAMP2 text or binary frame directly over the underlying WebSocket. |
| `void Yield(string aOptions, string aArguments, string aArgumentsKw, long aRequestId)` | `void` | |

## Method details

### Abort

Aborts a session that is still being opened by sending an ABORT message before the WELCOME handshake completes.

```csharp
void Abort(string aDetails, string aReason);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDetails` | `string` | JSON object (may be empty `{}`) with additional optional closing information forwarded to the router. |
| `aReason` | `string` | URI describing why the session is being aborted, for example `wamp.error.no_such_realm` or `wamp.error.authentication_failed`. |

**Remarks**

Sends a WAMP2 `ABORT` message (type id 3). Either the router or the client may abort the opening of a session, so this method is valid only between the HELLO and WELCOME messages — once the session is established, use `GoodBye` instead. No reply is expected and the underlying transport is closed after the frame is flushed.

### Call

Invokes a remote procedure by URI, forwarding positional and keyword arguments to the dealer.

```csharp
void Call(string aProcedure, string aArguments, string aArgumentsKw, string aOptions, long aRequestId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aProcedure` | `string` | URI of the remote procedure to invoke. A callee must have previously registered the URI with `RegisterCall` for the dealer to route the call. |
| `aArguments` | `string` | JSON array of positional call arguments (each of arbitrary type). Leave empty when the procedure takes no positional arguments. |
| `aArgumentsKw` | `string` | JSON object of keyword call arguments (each of arbitrary type). Leave empty when the procedure takes no named arguments. |
| `aOptions` | `string` | JSON object with additional call options, for example `{"receive_progress":true}` or `{"timeout":30000}`. Defaults to `{}`. |
| `aRequestId` | `long` | Ephemeral id used to correlate the dealer's `RESULT` or `ERROR` reply with this request. Pass `0` to let the component auto-generate it. |

**Remarks**

Sends a WAMP2 `CALL` message (type id 48). The call is asynchronous: the method returns as soon as the frame is queued and the outcome is delivered later through `OnWAMPResult` (success, including progressive results when `receive_progress` was negotiated) or `OnWAMPError` (failure). The dealer routes the call to a registered callee, which responds with `Invocation` or `InvocationError`.

### GoodBye

Closes an established WAMP session cleanly by emitting a GOODBYE message with a reason URI and optional details dictionary.

```csharp
void GoodBye(string aDetails, string aReason);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDetails` | `string` | JSON object (may be empty `{}`) providing additional optional closing information, for example an explanatory `message` key. |
| `aReason` | `string` | URI describing why the session is being closed, for example `wamp.close.normal` or `wamp.close.system_shutdown`. |

**Remarks**

Sends a WAMP2 `GOODBYE` message (type id 6). A graceful close is a two-step handshake: the initiator sends `GOODBYE` and the peer is expected to answer with its own `GOODBYE`, which surfaces on this client through `OnWAMPGoodBye`. Only call this method once the session is established (after `OnWAMPWelcome`); during session establishment use `Abort` instead.

### Invocation

Returns a successful result (YIELD) to the dealer in response to an INVOCATION dispatched to this callee.

```csharp
void Invocation(long aRegistrationId, string aDetails, string aArguments, string aArgumentsKw, long aRequestId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aRegistrationId` | `long` | Registration id under which the procedure was registered at the dealer — the value received in the original `OnWAMPInvocation` event. |
| `aDetails` | `string` | JSON object with additional YIELD options, for example `{"progress":true}` to emit a progressive result instead of the final one. Defaults to empty. |
| `aArguments` | `string` | JSON array of positional result elements (each of arbitrary type) returned to the caller. Leave empty when the procedure has no positional return payload. |
| `aArgumentsKw` | `string` | JSON object of keyword result elements (each of arbitrary type) returned to the caller. Leave empty when the procedure has no named return payload. |
| `aRequestId` | `long` | Request id from the original `INVOCATION` frame received from the dealer (the `Request` value surfaced in `OnWAMPInvocation`). The dealer uses it to correlate this reply with the originating `CALL`. |

**Remarks**

Sends a WAMP2 `YIELD` message (type id 70). This is the success path of the callee: the dealer receives the YIELD, repackages it as a `RESULT` frame and delivers it to the original caller through `OnWAMPResult`. When the procedure streams interim values, emit multiple YIELDs with `{"progress":true}` in `aDetails` and a final YIELD without that flag. For error outcomes use `InvocationError` instead.

### InvocationError

Returns an error URI and details to the dealer when the callee cannot fulfil an INVOCATION.

```csharp
void InvocationError(long aRequestId, string aDetails, string aTopic, string aArguments, string aArgumentsKw);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aRequestId` | `long` | Request id from the original `INVOCATION` frame received from the dealer. The dealer uses it to correlate the error with the originating `CALL`. |
| `aDetails` | `string` | JSON object with additional error details. Defaults to `{}`. |
| `aTopic` | `string` | Error URI describing the failure, for example `wamp.error.invalid_argument`, `wamp.error.not_authorized` or an application-defined URI. |
| `aArguments` | `string` | Optional JSON array of positional error payload elements (for example a human-readable message). Leave empty when no payload is needed. |
| `aArgumentsKw` | `string` | Optional JSON object of keyword error payload elements. Leave empty when no payload is needed. |

**Remarks**

Sends a WAMP2 `ERROR` frame (type id 8) with the `INVOCATION` request type. The dealer relays the error to the original caller, where it surfaces through `OnWAMPError`. Use this method from within `OnWAMPInvocation` when the callee cannot honour the call — for validation failures, authorisation issues, or application-level exceptions. Successful outcomes must be returned with `Invocation` instead.

### Publish

Publishes an event to a topic with optional positional and keyword argument payloads.

```csharp
void Publish(string aTopic, string aArguments, string aArgumentsKw, string aOptions, long aRequestId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `string` | URI of the topic the event is published to. The broker delivers the event to every matching subscription. |
| `aArguments` | `string` | JSON array of positional event payload elements (each of arbitrary type). Leave empty when the event has no positional payload. |
| `aArgumentsKw` | `string` | JSON object of keyword event payload arguments. Leave empty when the event has no named payload. |
| `aOptions` | `string` | JSON object with additional publication options, for example `{"acknowledge":true}` to request a `PUBLISHED` reply, or `{"exclude_me":false}`. Defaults to `{}`. |
| `aRequestId` | `long` | Ephemeral id used to correlate the broker's optional `PUBLISHED`/`ERROR` reply. Pass `0` to let the component auto-generate it. |

**Remarks**

Sends a WAMP2 `PUBLISH` message (type id 16). Publications are fire-and-forget by default: the broker does not acknowledge unless `aOptions` contains `"acknowledge":true`, in which case `OnWAMPPublished` fires on success or `OnWAMPError` on failure. The publisher never receives its own event unless the broker supports and is configured with `exclude_me=false`.

### RegisterCall

Announces a callee-side endpoint to the dealer so that matching CALLs are routed back as INVOCATIONs.

```csharp
void RegisterCall(string aProcedure, string aOptions, long aRequestId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aProcedure` | `string` | URI of the procedure being registered. Callers invoke this URI through `Call` and the dealer forwards matching requests to this callee as `INVOCATION` messages. |
| `aOptions` | `string` | JSON object with additional registration options, for example `{"match":"prefix"}` or `{"invoke":"roundrobin"}`. Defaults to `{}`. |
| `aRequestId` | `long` | Ephemeral id used to correlate the dealer's `REGISTERED` reply with this request. Pass `0` to let the component auto-generate it. |

**Remarks**

Sends a WAMP2 `REGISTER` message (type id 64). On success the dealer answers with a `REGISTERED` frame surfaced through `OnWAMPRegistered`, carrying the **registration id** needed later to call `UnRegisterCall`. Each incoming call for this procedure subsequently fires `OnWAMPInvocation`, which the callee must answer with either `Invocation` (success) or `InvocationError` (failure).

### Subscribe

Registers interest in a PubSub topic URI; the broker later replies with a SUBSCRIBED carrying the subscription id.

```csharp
void Subscribe(string aTopic, string aOptions, long aRequestId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `string` | Topic URI the subscriber wants to attach to. Must be a valid WAMP URI; advanced profile matching modes (`prefix`, `wildcard`) are selected through `aOptions`. |
| `aOptions` | `string` | JSON object with additional subscription details in an extensible way, for example `{"match":"prefix"}`. Defaults to `{}`. |
| `aRequestId` | `long` | Ephemeral id used to correlate the broker's SUBSCRIBED reply with this request. Pass `0` to let the component generate a unique id automatically. |

**Remarks**

Sends a WAMP2 `SUBSCRIBE` message (type id 32). The broker answers asynchronously with a `SUBSCRIBED` frame surfaced through `OnWAMPSubscribed`, carrying the **subscription id** needed later to call `UnSubscribe`. Thereafter every matching `PUBLISH` fires `OnWAMPEvent`. Subscriptions do not survive reconnects — re-subscribe from `OnWAMPWelcome` when a new session is established.

### UnRegisterCall

Revokes a previously registered procedure using the registration id issued by the dealer.

```csharp
void UnRegisterCall(long aRegistrationId, long aRequestId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aRegistrationId` | `long` | Registration id to revoke — the value originally handed out by the dealer inside the `REGISTERED` reply (captured via `OnWAMPRegistered`). |
| `aRequestId` | `long` | Ephemeral id used to correlate the dealer's `UNREGISTERED` reply with this request. Pass `0` to let the component auto-generate it. |

**Remarks**

Sends a WAMP2 `UNREGISTER` message (type id 66). After the dealer acknowledges with an `UNREGISTERED` frame (surfaced via `OnWAMPUnRegistered`), further calls to the procedure URI are rejected with `wamp.error.no_such_procedure` unless another callee has it registered. Closing the session automatically releases every registration held by this client.

### UnSubscribe

Cancels a prior subscription identified by the subscription id originally handed out by the broker.

```csharp
void UnSubscribe(long aSubscriptionId, long aRequestId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSubscriptionId` | `long` | Subscription id to revoke — the value originally handed out by the broker inside the `SUBSCRIBED` reply (captured via `OnWAMPSubscribed`). |
| `aRequestId` | `long` | Ephemeral id used to correlate the broker's `UNSUBSCRIBED` reply with this request. Pass `0` to let the component auto-generate it. |

**Remarks**

Sends a WAMP2 `UNSUBSCRIBE` message (type id 34). The broker acknowledges by emitting an `UNSUBSCRIBED` frame which surfaces through `OnWAMPUnsubscribed`. Events already in flight on the wire may still be delivered once more through `OnWAMPEvent`, so handlers should tolerate late arrivals. Closing the session also clears every subscription automatically.

### WriteData

Low-level escape hatch to emit a pre-built WAMP2 text or binary frame directly over the underlying WebSocket.

```csharp
void WriteData(string aText);
void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Ready-to-send WAMP2 JSON text frame, for example `[48,1,{},"com.example.add",[23,19]]` for a CALL. Transmitted verbatim as a WebSocket text frame. |
| `aStream` | `Stream` | Source stream whose bytes are sent as a binary WebSocket frame. The current position is respected and the stream is read forward. |
| `aSize` | `int` | Number of bytes to send from the current position. Pass `0` to transmit from the current position to the end of the stream. |
| `aStreaming` | `TwsStreaming` | Fragmentation mode: `stmNone` sends the payload as a single frame; `stmStart`, `stmContinue` and `stmEnd` emit WebSocket continuation frames when the payload is split into chunks. |

**Remarks**

Low-level escape hatch for emitting experimental or server-specific WAMP2 messages that the high-level API (`Call`, `Subscribe`, `Publish`, `RegisterCall`, etc.) does not expose. The text is written verbatim, so the caller is responsible for producing a well-formed WAMP2 array payload beginning with the correct message type id. Misuse can desynchronise the session or cause the router to disconnect the client.

Binary companion of the text overload, intended for serialisers that encode WAMP2 in a binary format (MsgPack, CBOR) or for experimental extensions. Bypasses all WAMP bookkeeping — no `OnWAMPResult`, `OnWAMPError` or `OnWAMPEvent` correlation is performed for data sent this way.

