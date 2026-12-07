# TsgcWSPServer_WAMP

unit: sgcWebSocket_Protocols
Edition: Professional

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

This is the Server Protocol WAMP Component.

This is the Server Protocol WAMP Component. You need to drop this component in the form and select a TsgcWebSocketServer Component using Server Property.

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

## Method details

### CallResult

Sends a CALLRESULT reply (message type 3) to the caller with the successful outcome of a previously received RPC.

```pascal
procedure CallResult(const aCallId: String; const aResult: String = '');
```

```cpp
void __fastcall CallResult(const UnicodeString aCallId, const UnicodeString aResult = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCallId` | `const String` | Identifier generated by the client when it originally invoked the remote procedure; used to correlate the reply with the pending call. |
| `aResult` | `const String` | Outcome payload returned to the caller. Can be any value serialized as a String (number, quoted text, JSON object, JSON array, etc.). |

**Remarks**

Call this method from inside an `OnCall` handler (or later, asynchronously) once the execution of the remote procedure has finished successfully. The server looks up the connection associated with `aCallId`, serializes a WAMP `CALLRESULT` frame `[3, CallID, Result]`, dispatches it to the caller and removes the call from the pending list. If `aCallId` is not found (the call was never registered, or was already replied to/cancelled), the method does nothing. For RPCs that produce several chunks, use CallProgressResult for the intermediate pieces and `CallResult` for the final one; to report a failure use CallError instead.

**Example**

```pascal
procedure TForm1.sgcWSPServer_WAMP1Call(Connection: TsgcWSConnection;
  const CallId, ProcURI: string; Arguments: TStringList);
begin
  if ProcURI = 'com.example.add' then
    sgcWSPServer_WAMP1.CallResult(CallId, '42');
end;
```

### CallProgressResult

Sends an intermediate (progressive) result chunk to the caller while the RPC is still running; subsequent chunks or a final CallResult are expected.

```pascal
procedure CallProgressResult(const aCallId: String; const aResult: String = '');
```

```cpp
void __fastcall CallProgressResult(const UnicodeString aCallId, const UnicodeString aResult = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCallId` | `const String` | Identifier generated by the client when the remote procedure was invoked. The call remains pending after sending a progress chunk, so the same `aCallId` is reused for every additional chunk and for the final CallResult. |
| `aResult` | `const String` | Partial payload for this chunk. Any string value is allowed (number, text, JSON fragment, etc.); the caller receives the chunks in the same order they are sent. |

**Remarks**

Use this method when a single RPC produces more than one piece of data (streaming responses, paged results, long-running calculations, etc.). Each invocation writes a WAMP `CALL_PROGRESS_RESULT` frame to the caller but, unlike CallResult, it does *not* remove the call from the pending list: the server must eventually finish the exchange by calling CallResult (success) or CallError (failure) with the same `aCallId`. If `aCallId` does not correspond to a pending call the method silently does nothing. Example: for a procedure that yields 20 items, send items 1..19 with `CallProgressResult` and item 20 with `CallResult`.

**Example**

```pascal
procedure TForm1.sgcWSPServer_WAMP1Call(Connection: TsgcWSConnection;
  const CallId, ProcURI: string; Arguments: TStringList);
var
  i: Integer;
begin
  if ProcURI = 'com.example.stream' then
  begin
    for i := 1 to 19 do
      sgcWSPServer_WAMP1.CallProgressResult(CallId, IntToStr(i));
    sgcWSPServer_WAMP1.CallResult(CallId, '20');
  end;
end;
```

### CallError

Sends a CALLERROR reply (message type 4) to the caller when the remote procedure could not be executed or finished unsuccessfully.

```pascal
procedure CallError(const aCallId, aErrorURI, aErrorDesc: String; const aErrorDetails: String = '');
```

```cpp
void __fastcall CallError(const UnicodeString aCallId, const UnicodeString aErrorURI, const UnicodeString aErrorDesc, const UnicodeString aErrorDetails = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCallId` | `const String` | Identifier generated by the client when it originally invoked the remote procedure; used to correlate the error reply with the pending call. |
| `aErrorURI` | `const String` | URI (or CURIE) that uniquely identifies the error class, for example `http://example.com/error#not_authorized`. |
| `aErrorDesc` | `const String` | Human-readable description of the error, useful for logging and debugging. |
| `aErrorDetails` | `const String` | Optional application-specific error payload (for example a JSON object with extra context). Pass an empty string when not needed. |

**Remarks**

Invoke `CallError` from inside an `OnCall` handler (typically from the `except` branch) when the RPC cannot be fulfilled: invalid arguments, missing authorization, internal exception, timeout, etc. The server writes a WAMP `CALLERROR` frame `[4, CallID, ErrorURI, ErrorDesc, ErrorDetails]` to the caller and removes the call from the pending list, which means no further CallResult or CallProgressResult can be sent for the same `aCallId`. If `aCallId` is unknown (already replied to, cancelled or never registered) the method does nothing.

**Example**

```pascal
procedure TForm1.sgcWSPServer_WAMP1Call(Connection: TsgcWSConnection;
  const CallId, ProcURI: string; Arguments: TStringList);
begin
  try
    if ProcURI = 'com.example.divide' then
      sgcWSPServer_WAMP1.CallResult(CallId, IntToStr(10 div StrToInt(Arguments[0])));
  except
    on E: Exception do
      sgcWSPServer_WAMP1.CallError(CallId,
        'http://example.com/error#invalid_argument', E.Message, '');
  end;
end;
```

### Event

Publishes an EVENT message (type 8) to every client currently subscribed to the given topic URI.

```pascal
procedure Event(const aTopicURI: String; const aEvent: String = '');
```

```cpp
void __fastcall Event(const UnicodeString aTopicURI, const UnicodeString aEvent = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopicURI` | `const String` | URI (or CURIE) of the PubSub channel whose subscribers will receive the event, for example `http://example.com/simple`. |
| `aEvent` | `const String` | Event payload delivered to each subscriber. Any serialized value is allowed (plain text, number, JSON object, JSON array, etc.). |

**Remarks**

This is the server-side broadcast entry point for WAMP v1 PubSub. The broker walks the list of connections subscribed to `aTopicURI` and writes a WAMP `EVENT` frame `[8, TopicURI, Event]` to each of them; connections that are not subscribed to the topic are skipped. If no client is currently subscribed, the event is simply discarded. The topic URI used here must match the one clients passed to `Subscribe` (or be covered by a known prefix registered through `OnPrefix`). Use this method to push server-originated notifications; client-originated publishes arrive through the normal PUBLISH pipeline and are re-dispatched by the broker automatically.

**Example**

```pascal
procedure TForm1.BroadcastTemperature(aValue: Double);
begin
  sgcWSPServer_WAMP1.Event('http://example.com/sensors/temperature',
    Format('{"value":%.2f}', [aValue]));
end;
```

