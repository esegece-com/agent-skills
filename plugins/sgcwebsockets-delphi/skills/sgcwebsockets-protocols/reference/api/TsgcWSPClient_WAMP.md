# TsgcWSPClient_WAMP

unit: sgcWebSocket_Protocols
Edition: Professional

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

This is the Client Protocol WAMP Component.

This is the Client Protocol WAMP Component. You need to drop this component in the form and select a TsgcWebSocketClient Component using Client Property.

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
procedure WriteData(aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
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
void __fastcall WriteData(TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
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

## Method details

### Prefix

Registers a short label that expands to a full URI, letting later Call, Subscribe and Publish frames use a compact notation.

```pascal
procedure Prefix(const aPrefix, aURI: String);
```

```cpp
void __fastcall Prefix(const UnicodeString aPrefix, const UnicodeString aURI);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPrefix` | `const String` | Short label used in subsequent CURIEs (for example `calc`). The label is local to this WAMP session only. |
| `aURI` | `const String` | Fully-qualified URI the prefix expands to (for example `http://example.com/simple/calc#`). Usually ends with `#` or `/` so the suffix concatenates cleanly. |

**Remarks**

Sends a WAMP v1 `PREFIX` frame (type id 1). Conceptually similar to an XML-namespace alias: once registered, any `Call`, `Subscribe`, `UnSubscribe` or `Publish` can reference `prefix:name` instead of the full URI, which shortens payloads on busy sessions. Prefixes persist only for the lifetime of the current session; re-register them after reconnect. The server maintains the mapping per-client, so different clients can use the same short label for different URIs.

**Example**

```pascal
WAMP.Prefix('calc', 'http://example.com/simple/calc#');
// subsequent calls may use the shortcut
WAMP.Call(vCallId, 'calc:add', '[23, 19]');
```

### Subscribe

Registers interest in a PubSub topic so that matching events are delivered to the OnEvent handler.

```pascal
procedure Subscribe(const aTopicURI: String);
```

```cpp
void __fastcall Subscribe(const UnicodeString aTopicURI);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopicURI` | `const String` | Fully-qualified URI of the topic, or a `prefix:name` CURIE previously registered with `Prefix`. Matching is literal — WAMP v1 does not support wildcards. |

**Remarks**

Sends a WAMP v1 `SUBSCRIBE` frame (type id 5). The server silently accepts the subscription; no acknowledgement event is raised. From that moment on, any `PUBLISH` whose topic matches `aTopicURI` fires `OnEvent` on this client. Subscriptions last until the session ends or `UnSubscribe` is called; they do not survive reconnects, so re-subscribe from `OnWelcome` when a new session is established.

**Example**

```pascal
WAMP.Subscribe('http://example.com/chat#lobby');
```

### UnSubscribe

Cancels a prior subscription so that further events on the topic no longer reach this client.

```pascal
procedure UnSubscribe(const aTopicURI: String);
```

```cpp
void __fastcall UnSubscribe(const UnicodeString aTopicURI);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopicURI` | `const String` | Fully-qualified URI (or prefixed CURIE) of the topic to cancel. Must match the URI used in the original `Subscribe` call exactly. |

**Remarks**

Sends a WAMP v1 `UNSUBSCRIBE` frame (type id 6). Like `Subscribe`, the server performs the operation silently; there is no acknowledgement callback. After unsubscribing, in-flight events already queued on the wire may still surface one more time in `OnEvent`, so handlers should tolerate late deliveries. Closing the WebSocket also clears every subscription, removing the need to call this method on shutdown.

**Example**

```pascal
WAMP.UnSubscribe('http://example.com/chat#lobby');
```

### Call

Invokes a remote procedure identified by its URI and correlates the eventual result or error to the supplied call id.

```pascal
procedure Call(const aCallId, aProcURI: String; aArguments: String = '');
```

```cpp
void __fastcall Call(const UnicodeString aCallId, const UnicodeString aProcURI, UnicodeString aArguments = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCallId` | `const String` | Caller-generated unique identifier echoed back in `OnCallResult`, `OnCallProgressResult` or `OnCallError`; typically a GUID so that concurrent calls can be routed to their continuations. |
| `aProcURI` | `const String` | Fully-qualified URI of the remote procedure, or a shortcut of the form `prefix:name` resolved through a prior `Prefix` registration. |
| `aArguments` | `String` | Optional JSON payload with the call arguments. Pass a JSON array for positional arguments or a JSON object for named arguments; leave empty when the procedure takes none. |

**Remarks**

Sends a WAMP v1 `CALL` message (type id 2) over the active transport. The call is asynchronous: the method returns as soon as the frame is queued and the outcome is delivered later through one of the RPC events. The server may stream interim results via `OnCallProgressResult` before firing the final `OnCallResult` or `OnCallError`. To abort an in-flight call, invoke `CancelCall` with the same `aCallId`.

**Example**

```pascal
var
  vCallId: string;
begin
  vCallId := TGuid.NewGuid.ToString;
  WAMP.Call(vCallId, 'http://example.com/simple#add', '[23, 19]');
end;
```

### CancelCall

Requests cancellation of an in-flight RPC previously started with Call.

```pascal
procedure CancelCall(const aCallId: string);
```

```cpp
void __fastcall CancelCall(const UnicodeString aCallId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCallId` | `const string` | Identifier of the outstanding call to abort. Must match the `aCallId` passed to a previous `Call` that has not yet completed. |

**Remarks**

Sends a WAMP v1 `CALL_CANCEL` frame for the given id. Cancellation is advisory: the server may still deliver a final `OnCallResult` if processing has already completed, or fire `OnCallError` with a cancellation error URI. The client must continue to accept the next event for that id so that local bookkeeping (pending-call dictionaries, timers) can be cleared deterministically.

**Example**

```pascal
WAMP.CancelCall(vCallId);
```

### Publish

Broadcasts an event payload to every subscriber of the given topic, with optional exclude/eligible session lists.

```pascal
procedure Publish(const aTopicURI, aEvent: string; const aExclude: string = ''; const aEligible: String = '');
```

```cpp
void __fastcall Publish(const UnicodeString aTopicURI, const UnicodeString aEvent, const UnicodeString aExclude = '', const UnicodeString aEligible = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopicURI` | `const string` | Fully-qualified URI of the topic, or a `prefix:name` CURIE previously registered with `Prefix`. |
| `aEvent` | `const string` | Event payload, typically JSON. Delivered verbatim to every subscriber in the `Event` argument of `OnEvent`. |
| `aExclude` | `const string` | Optional JSON array of session ids that must NOT receive the event (blacklist). Pass `"true"` to exclude the publisher itself when the server supports the eligible/excludeMe extension. |
| `aEligible` | `const String` | Optional JSON array of session ids that are the only recipients allowed (whitelist). Leave empty to broadcast to all subscribers not covered by `aExclude`. |

**Remarks**

Sends a WAMP v1 `PUBLISH` frame (type id 7). PubSub is fire-and-forget: there is no acknowledgement from the server and no delivery confirmation to the publisher. The event fans out to every session whose `Subscribe` URI matches `aTopicURI` exactly (WAMP v1 does not support wildcard topics). Use `aExclude` and `aEligible` together to implement private rooms or to prevent echo-back to the sender.

**Example**

```pascal
WAMP.Publish('http://example.com/chat#lobby',
  '{"user":"alice","text":"hello"}');
```

### WriteData

Sends a pre-built text or binary WAMP frame directly over the underlying WebSocket transport.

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
| `aText` | `const String` | Ready-to-send WAMP JSON text frame (for example `[2,"id","proc"]` for a CALL). Transmitted verbatim as a WebSocket text frame. |
| `aStream` | `TStream` | Source stream whose bytes are sent as a binary WebSocket frame. The current position is respected and the stream is read forward. |
| `aSize` | `Integer` | Number of bytes to send from the current position. Pass `0` to transmit from the current position to the end of the stream. |
| `aStreaming` | `const TwsStreaming` | Fragmentation mode: `stmNone` sends the payload as a single frame; `stmStart`, `stmContinue` and `stmEnd` emit WebSocket continuation frames when the payload is split into chunks. |

**Remarks**

Low-level escape hatch for emitting experimental or server-specific WAMP messages that the high-level API (`Call`, `Subscribe`, `Publish`, etc.) does not expose. The text is written verbatim, so the caller is responsible for producing a well-formed WAMP array payload. Misuse can desynchronise the session or cause the server to disconnect the client.

Binary companion of the text overload. WAMP v1 is a JSON-over-text protocol, so this form is intended for companion payloads (for example hand-crafted ping frames, out-of-band file transfers or experimental extensions) rather than standard RPC/PubSub traffic. Bypasses all WAMP bookkeeping — no `OnCallResult`, `OnCallError` or `OnEvent` correlation is performed for data sent this way.

**Example**

```pascal
// send a hand-crafted WAMP PREFIX frame
WAMP.WriteData('[1,"calc","http://example.com/simple/calc#"]');
```

```pascal
var
  oStream: TFileStream;
begin
  oStream := TFileStream.Create('payload.bin', fmOpenRead);
  try
    WAMP.WriteData(oStream);
  finally
    oStream.Free;
  end;
end;
```

