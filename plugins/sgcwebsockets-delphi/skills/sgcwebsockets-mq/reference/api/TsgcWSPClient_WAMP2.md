# TsgcWSPClient_WAMP2

unit: sgcWebSocket_Protocols
Edition: Standard

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

This is the Client Protocol WAMP2 Component.

This is the Client Protocol WAMP2 Component. You need to drop this component in the form and select a TsgcWebSocketClient Component using Client Property.

### Session Methods

- **ABORT:** Both the Router and the Client may abort the opening of a WAMP session by sending an ABORT message.

**Reason** MUST be an URI.

**Details** MUST be a dictionary that allows you to provide additional, optional closing information (see below).

No response to an ABORT message is expected.

- **GOODBYE:** A WAMP session starts its lifetime with the Router sending a WELCOME message to the Client and ends when the underlying transport disappears or when the WAMP session is closed explicitly by a GOODBYE message sent by one Peer and a GOODBYE message sent from the other Peer in response.

**Reason** MUST be a URI.

**Details** MUST be a dictionary that allows providing additional, optional closing information.

### Publish/Subscribe Methods

- **PUBLISH:** When a Publisher requests to publish an event to some topic, it sends a PUBLISH message to a Broker:

**Request** is a random, ephemeral ID chosen by the Publisher and used to correlate the Broker's response with the request.

**Options** is a dictionary that allows you to provide additional publication request details in an extensible way. This is described further below.

**Topic** is the topic published to.

**Arguments** is a list of application-level event payload elements. The list may be of zero length.

**ArgumentsKw** is an optional dictionary containing application-level event payload, provided as keyword arguments. The dictionary may be empty.

If the Broker is able to fulfil and allowing the publication, the Broker will send the event to all current Subscribers of the topic of the published event.

By default, publications are unacknowledged, and the Broker will not respond, whether the publication was successful indeed or not.

- **SUBSCRIBE:** A Subscriber communicates its interest in a topic to a Broker by sending a SUBSCRIBE message:

**Request** MUST be a random, ephemeral ID chosen by the Subscriber and used to correlate the Broker's response with the request.

**Options** MUST be a dictionary that allows providing additional subscription request details in an extensible way.

**Topic** is the topic the Subscriber wants to subscribe to and MUST be a URI.

- **UNSUBSCRIBE:** When a Subscriber is no longer interested in receiving events for a subscription it sends an UNSUBSCRIBE message

**Request** MUST be a random, ephemeral ID chosen by the Subscriber and used to correlate the Broker's response with the request.

**SUBSCRIBED.Subscription** MUST be the ID for the subscription to unsubscribe from, originally handed out by the Broker to the Subscriber.

### RPC Methods

- **CALL:** When a Caller wishes to call a remote procedure, it sends a CALL message to a Dealer:

**Request** is a random, ephemeral ID chosen by the Caller and used to correlate the Dealer's response with the request.

**Options** is a dictionary that allows you to provide additional call request details in an extensible way. This is described further below.

**Procedure** is the URI of the procedure to be called.

**Arguments** is a list of positional call arguments (each of arbitrary type). The list may be of zero length.

**ArgumentsKw** is a dictionary of keyword call arguments (each of arbitrary type). The dictionary may be empty.

- **REGISTERCALL:** A Callee announces the availability of an endpoint implementing a procedure with a Dealer by sending a REGISTER message:

**Request** is a random, ephemeral ID chosen by the Callee and used to correlate the Dealer's response with the request.

**Options** is a dictionary that allows providing additional registration request details in an extensible way. This is described further below.

**Procedure** is the procedure the Callee wants to register

- **UNREGISTERCALL:** When a Callee is no longer willing to provide an implementation of the registered procedure, it sends an UNREGISTER message to the Dealer:

**Request** is a random, ephemeral ID chosen by the Callee and used to correlate the Dealer's response with the request.

**REGISTERED.Registration** is the ID for the registration to revoke, originally handed out by the Dealer to the Callee.

- **INVOCATION:** If the Dealer is able to fulfil (mediate) the call and it allows the call, it sends a INVOCATION message to the respective Callee implementing the procedure:

**Request** is a random, ephemeral ID chosen by the Dealer and used to correlate the Callee's response with the request.

**REGISTERED.Registration** is the registration ID under which the procedure was registered at the Dealer.

**Details** is a dictionary that allows you to provide additional invocation request details in an extensible way. This is described further below.

**CALL.Arguments** is the original list of positional call arguments as provided by the Caller.

**CALL.ArgumentsKw** is the original dictionary of keyword call arguments as provided by the Caller.

- **YIELD:** If the Callee is able to successfully process and finish the execution of the call, it answers by sending a YIELD message to the Dealer:

**INVOCATION.Request** is the ID from the original invocation request.

**Options** is a dictionary that allows providing additional options.

**Arguments** is a list of positional result elements (each of arbitrary type). The list may be of zero length.

**ArgumentsKw** is a dictionary of keyword result elements (each of arbitrary type). The dictionary may be empty.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | `__property TsgcWSComponent_WSClient * Client;` | References the TsgcWebSocketClient that carries WAMP 2.0 frames over a WebSocket connection. |
| `Broker: TsgcWSProtocol_Broker_Client` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | `__property TsgcWSProtocol_Broker_Client * Broker;` | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets build version of the WAMP 2.0 subprotocol component. |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `Guid: String` | `String` | `__property UnicodeString Guid;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires when the underlying WebSocket transport has successfully connected to the router. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires when the underlying transport closes, ending the current WAMP 2.0 session. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` | Fires for incoming text frames that the WAMP 2.0 decoder did not route to a higher-level RPC or PubSub handler. |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` | Fires when the router sends a binary WebSocket frame, typically carrying a MsgPack-serialised WAMP message. |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` | Fires for each fragment of a multi-frame WebSocket message before reassembly. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires when the component detects a transport or protocol-level error condition. |
| `OnRawMessage: TsgcWSRawMessageEvent` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | `__property TsgcWSRawMessageEvent OnRawMessage;` | Fires before WAMP 2.0 decoding, giving the application first look at every incoming text frame with an option to suppress further processing. |
| `OnWAMPSession: TsgcWSSessionEvent` | [TsgcWSSessionEvent](../types/TsgcWSSessionEvent.md) | `__property TsgcWSSessionEvent OnWAMPSession;` | Fires before the client sends the initial `HELLO` message so the application can supply realm and session details. |
| `OnWAMPWelcome: TsgcWSWelcomeEvent` | [TsgcWSWelcomeEvent](../types/TsgcWSWelcomeEvent.md) | `__property TsgcWSWelcomeEvent OnWAMPWelcome;` | Fires when the router confirms the session with a `WELCOME` message carrying the assigned session id. |
| `OnWAMPAbort: TsgcWSAbortEvent` | [TsgcWSAbortEvent](../types/TsgcWSAbortEvent.md) | `__property TsgcWSAbortEvent OnWAMPAbort;` | Fires when the router aborts the opening of a WAMP session by sending an `ABORT` message. |
| `OnWAMPChallenge: TsgcWSChallengeEvent` | [TsgcWSChallengeEvent](../types/TsgcWSChallengeEvent.md) | `__property TsgcWSChallengeEvent OnWAMPChallenge;` | Fires when the router sends a `CHALLENGE` requesting the client authenticate against the realm. |
| `OnWAMPGoodBye: TsgcWSGoodByeEvent` | [TsgcWSGoodByeEvent](../types/TsgcWSGoodByeEvent.md) | `__property TsgcWSGoodByeEvent OnWAMPGoodBye;` | Fires when the router closes the WAMP session by sending a `GOODBYE` message. |
| `OnWAMPSubscribed: TsgcWSSubscribedEvent` | [TsgcWSSubscribedEvent](../types/TsgcWSSubscribedEvent.md) | `__property TsgcWSSubscribedEvent OnWAMPSubscribed;` | Fires when the broker confirms a subscription with a `SUBSCRIBED` message. |
| `OnWAMPUnsubscribed: TsgcWSUnsubscribedEvent` | [TsgcWSUnsubscribedEvent](../types/TsgcWSUnsubscribedEvent.md) | `__property TsgcWSUnsubscribedEvent OnWAMPUnsubscribed;` | Fires when the broker acknowledges a successful `UNSUBSCRIBE` with an `UNSUBSCRIBED` message. |
| `OnWAMPPublished: TsgcWSPublishedEvent` | [TsgcWSPublishedEvent](../types/TsgcWSPublishedEvent.md) | `__property TsgcWSPublishedEvent OnWAMPPublished;` | Fires when the broker acknowledges an acknowledged publication with a `PUBLISHED` message. |
| `OnWAMPEvent: TsgcWSEventEvent` | [TsgcWSEventEvent](../types/TsgcWSEventEvent.md) | `__property TsgcWSEventEvent OnWAMPEvent;` | Fires when the broker delivers a published `EVENT` on a topic the client has subscribed to. |
| `OnWAMPRegistered: TsgcWSRegisteredEvent` | [TsgcWSRegisteredEvent](../types/TsgcWSRegisteredEvent.md) | `__property TsgcWSRegisteredEvent OnWAMPRegistered;` | Fires when the dealer confirms a procedure registration with a `REGISTERED` message. |
| `OnWAMPUnRegistered: TsgcWSUnRegisteredEvent` | [TsgcWSUnRegisteredEvent](../types/TsgcWSUnRegisteredEvent.md) | `__property TsgcWSUnRegisteredEvent OnWAMPUnRegistered;` | Fires when the dealer confirms procedure removal with an `UNREGISTERED` message. |
| `OnWAMPResult: TsgcWSResultEvent` | [TsgcWSResultEvent](../types/TsgcWSResultEvent.md) | `__property TsgcWSResultEvent OnWAMPResult;` | Fires on the caller side when the dealer returns a `RESULT` for a previously issued remote call. |
| `OnWAMPError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnWAMPError;` | Fires when the router returns an `ERROR` message in response to any outgoing WAMP request. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` |  |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure Subscribe(const aTopic: String; const aOptions: String = '{}'; const aRequestId: Int64 = 0);
procedure UnSubscribe(const aSubscriptionId: Int64; const aRequestId: Int64 = 0);
procedure Abort(const aDetails: String; const aReason: String);
procedure GoodBye(const aDetails: String; const aReason: String);
procedure Publish(const aTopic: String; const aArguments: String = ''; const aArgumentsKw: String = ''; const aOptions: String = '{}'; const aRequestId: Int64 = 0);
procedure Call(const aProcedure: String; const aArguments: String = ''; const aArgumentsKw: String = ''; const aOptions: String = '{}'; const aRequestId: Int64 = 0);
procedure RegisterCall(const aProcedure: String; const aOptions: String = '{}'; const aRequestId: Int64 = 0);
procedure UnRegisterCall(const aRegistrationId: Int64; const aRequestId: Int64 = 0);
procedure Invocation(const aRegistrationId: Int64; const aDetails: String = ''; const aArguments: String = ''; const aArgumentsKw: String = ''; const aRequestId: Int64 = 0);
procedure InvocationError(const aRequestId: Int64; const aDetails: String = '{}'; const aTopic: String = ''; const aArguments: String = ''; const aArgumentsKw: String = '');
procedure WriteData(const aText: String);
procedure WriteData(aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall Subscribe(const UnicodeString aTopic, const UnicodeString aOptions = '{}', const long long aRequestId = 0);
void __fastcall UnSubscribe(const long long aSubscriptionId, const long long aRequestId = 0);
void __fastcall Abort(const UnicodeString aDetails, const UnicodeString aReason);
void __fastcall GoodBye(const UnicodeString aDetails, const UnicodeString aReason);
void __fastcall Publish(const UnicodeString aTopic, const UnicodeString aArguments = '', const UnicodeString aArgumentsKw = '', const UnicodeString aOptions = '{}', const long long aRequestId = 0);
void __fastcall Call(const UnicodeString aProcedure, const UnicodeString aArguments = '', const UnicodeString aArgumentsKw = '', const UnicodeString aOptions = '{}', const long long aRequestId = 0);
void __fastcall RegisterCall(const UnicodeString aProcedure, const UnicodeString aOptions = '{}', const long long aRequestId = 0);
void __fastcall UnRegisterCall(const long long aRegistrationId, const long long aRequestId = 0);
void __fastcall Invocation(const long long aRegistrationId, const UnicodeString aDetails = '', const UnicodeString aArguments = '', const UnicodeString aArgumentsKw = '', const long long aRequestId = 0);
void __fastcall InvocationError(const long long aRequestId, const UnicodeString aDetails = '{}', const UnicodeString aTopic = '', const UnicodeString aArguments = '', const UnicodeString aArgumentsKw = '');
void __fastcall WriteData(const UnicodeString aText);
void __fastcall WriteData(TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `Subscribe` | Registers interest in a PubSub topic URI; the broker later replies with a SUBSCRIBED carrying the subscription id. |
| `UnSubscribe` | Cancels a prior subscription identified by the subscription id originally handed out by the broker. |
| `Abort` | Aborts a session that is still being opened by sending an ABORT message before the WELCOME handshake completes. |
| `GoodBye` | Closes an established WAMP session cleanly by emitting a GOODBYE message with a reason URI and optional details dictionary. |
| `Publish` | Publishes an event to a topic with optional positional and keyword argument payloads. |
| `Call` | Invokes a remote procedure by URI, forwarding positional and keyword arguments to the dealer. |
| `RegisterCall` | Announces a callee-side endpoint to the dealer so that matching CALLs are routed back as INVOCATIONs. |
| `UnRegisterCall` | Revokes a previously registered procedure using the registration id issued by the dealer. |
| `Invocation` | Returns a successful result (YIELD) to the dealer in response to an INVOCATION dispatched to this callee. |
| `InvocationError` | Returns an error URI and details to the dealer when the callee cannot fulfil an INVOCATION. |
| `WriteData` | Low-level escape hatch to emit a pre-built WAMP2 text or binary frame directly over the underlying WebSocket. |

## Method details

### Subscribe

Registers interest in a PubSub topic URI; the broker later replies with a SUBSCRIBED carrying the subscription id.

```pascal
procedure Subscribe(const aTopic: String; const aOptions: String = '{}'; const aRequestId: Int64 = 0);
```

```cpp
void __fastcall Subscribe(const UnicodeString aTopic, const UnicodeString aOptions = '{}', const long long aRequestId = 0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `const String` | Topic URI the subscriber wants to attach to. Must be a valid WAMP URI; advanced profile matching modes (`prefix`, `wildcard`) are selected through `aOptions`. |
| `aOptions` | `const String` | JSON object with additional subscription details in an extensible way, for example `{"match":"prefix"}`. Defaults to `{}`. |
| `aRequestId` | `const Int64` | Ephemeral id used to correlate the broker's SUBSCRIBED reply with this request. Pass `0` to let the component generate a unique id automatically. |

**Remarks**

Sends a WAMP2 `SUBSCRIBE` message (type id 32). The broker answers asynchronously with a `SUBSCRIBED` frame surfaced through `OnWAMPSubscribed`, carrying the **subscription id** needed later to call `UnSubscribe`. Thereafter every matching `PUBLISH` fires `OnWAMPEvent`. Subscriptions do not survive reconnects — re-subscribe from `OnWAMPWelcome` when a new session is established.

**Example**

```pascal
WAMP2.Subscribe('com.example.chat');
```

### UnSubscribe

Cancels a prior subscription identified by the subscription id originally handed out by the broker.

```pascal
procedure UnSubscribe(const aSubscriptionId: Int64; const aRequestId: Int64 = 0);
```

```cpp
void __fastcall UnSubscribe(const long long aSubscriptionId, const long long aRequestId = 0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSubscriptionId` | `const Int64` | Subscription id to revoke — the value originally handed out by the broker inside the `SUBSCRIBED` reply (captured via `OnWAMPSubscribed`). |
| `aRequestId` | `const Int64` | Ephemeral id used to correlate the broker's `UNSUBSCRIBED` reply with this request. Pass `0` to let the component auto-generate it. |

**Remarks**

Sends a WAMP2 `UNSUBSCRIBE` message (type id 34). The broker acknowledges by emitting an `UNSUBSCRIBED` frame which surfaces through `OnWAMPUnsubscribed`. Events already in flight on the wire may still be delivered once more through `OnWAMPEvent`, so handlers should tolerate late arrivals. Closing the session also clears every subscription automatically.

**Example**

```pascal
WAMP2.UnSubscribe(SubscriptionId);
```

### Abort

Aborts a session that is still being opened by sending an ABORT message before the WELCOME handshake completes.

```pascal
procedure Abort(const aDetails: String; const aReason: String);
```

```cpp
void __fastcall Abort(const UnicodeString aDetails, const UnicodeString aReason);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDetails` | `const String` | JSON object (may be empty `{}`) with additional optional closing information forwarded to the router. |
| `aReason` | `const String` | URI describing why the session is being aborted, for example `wamp.error.no_such_realm` or `wamp.error.authentication_failed`. |

**Remarks**

Sends a WAMP2 `ABORT` message (type id 3). Either the router or the client may abort the opening of a session, so this method is valid only between the HELLO and WELCOME messages — once the session is established, use `GoodBye` instead. No reply is expected and the underlying transport is closed after the frame is flushed.

**Example**

```pascal
WAMP2.Abort('{}', 'wamp.error.authentication_failed');
```

### GoodBye

Closes an established WAMP session cleanly by emitting a GOODBYE message with a reason URI and optional details dictionary.

```pascal
procedure GoodBye(const aDetails: String; const aReason: String);
```

```cpp
void __fastcall GoodBye(const UnicodeString aDetails, const UnicodeString aReason);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDetails` | `const String` | JSON object (may be empty `{}`) providing additional optional closing information, for example an explanatory `message` key. |
| `aReason` | `const String` | URI describing why the session is being closed, for example `wamp.close.normal` or `wamp.close.system_shutdown`. |

**Remarks**

Sends a WAMP2 `GOODBYE` message (type id 6). A graceful close is a two-step handshake: the initiator sends `GOODBYE` and the peer is expected to answer with its own `GOODBYE`, which surfaces on this client through `OnWAMPGoodBye`. Only call this method once the session is established (after `OnWAMPWelcome`); during session establishment use `Abort` instead.

**Example**

```pascal
WAMP2.GoodBye('{}', 'wamp.close.normal');
```

### Publish

Publishes an event to a topic with optional positional and keyword argument payloads.

```pascal
procedure Publish(const aTopic: String; const aArguments: String = ''; const aArgumentsKw: String = ''; const aOptions: String = '{}'; const aRequestId: Int64 = 0);
```

```cpp
void __fastcall Publish(const UnicodeString aTopic, const UnicodeString aArguments = '', const UnicodeString aArgumentsKw = '', const UnicodeString aOptions = '{}', const long long aRequestId = 0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `const String` | URI of the topic the event is published to. The broker delivers the event to every matching subscription. |
| `aArguments` | `const String` | JSON array of positional event payload elements (each of arbitrary type). Leave empty when the event has no positional payload. |
| `aArgumentsKw` | `const String` | JSON object of keyword event payload arguments. Leave empty when the event has no named payload. |
| `aOptions` | `const String` | JSON object with additional publication options, for example `{"acknowledge":true}` to request a `PUBLISHED` reply, or `{"exclude_me":false}`. Defaults to `{}`. |
| `aRequestId` | `const Int64` | Ephemeral id used to correlate the broker's optional `PUBLISHED`/`ERROR` reply. Pass `0` to let the component auto-generate it. |

**Remarks**

Sends a WAMP2 `PUBLISH` message (type id 16). Publications are fire-and-forget by default: the broker does not acknowledge unless `aOptions` contains `"acknowledge":true`, in which case `OnWAMPPublished` fires on success or `OnWAMPError` on failure. The publisher never receives its own event unless the broker supports and is configured with `exclude_me=false`.

**Example**

```pascal
WAMP2.Publish('com.example.chat',
  '["alice","hello"]',
  '{"room":"lobby"}');
```

### Call

Invokes a remote procedure by URI, forwarding positional and keyword arguments to the dealer.

```pascal
procedure Call(const aProcedure: String; const aArguments: String = ''; const aArgumentsKw: String = ''; const aOptions: String = '{}'; const aRequestId: Int64 = 0);
```

```cpp
void __fastcall Call(const UnicodeString aProcedure, const UnicodeString aArguments = '', const UnicodeString aArgumentsKw = '', const UnicodeString aOptions = '{}', const long long aRequestId = 0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aProcedure` | `const String` | URI of the remote procedure to invoke. A callee must have previously registered the URI with `RegisterCall` for the dealer to route the call. |
| `aArguments` | `const String` | JSON array of positional call arguments (each of arbitrary type). Leave empty when the procedure takes no positional arguments. |
| `aArgumentsKw` | `const String` | JSON object of keyword call arguments (each of arbitrary type). Leave empty when the procedure takes no named arguments. |
| `aOptions` | `const String` | JSON object with additional call options, for example `{"receive_progress":true}` or `{"timeout":30000}`. Defaults to `{}`. |
| `aRequestId` | `const Int64` | Ephemeral id used to correlate the dealer's `RESULT` or `ERROR` reply with this request. Pass `0` to let the component auto-generate it. |

**Remarks**

Sends a WAMP2 `CALL` message (type id 48). The call is asynchronous: the method returns as soon as the frame is queued and the outcome is delivered later through `OnWAMPResult` (success, including progressive results when `receive_progress` was negotiated) or `OnWAMPError` (failure). The dealer routes the call to a registered callee, which responds with `Invocation` or `InvocationError`.

**Example**

```pascal
WAMP2.Call('com.example.add', '[23,19]');
```

### RegisterCall

Announces a callee-side endpoint to the dealer so that matching CALLs are routed back as INVOCATIONs.

```pascal
procedure RegisterCall(const aProcedure: String; const aOptions: String = '{}'; const aRequestId: Int64 = 0);
```

```cpp
void __fastcall RegisterCall(const UnicodeString aProcedure, const UnicodeString aOptions = '{}', const long long aRequestId = 0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aProcedure` | `const String` | URI of the procedure being registered. Callers invoke this URI through `Call` and the dealer forwards matching requests to this callee as `INVOCATION` messages. |
| `aOptions` | `const String` | JSON object with additional registration options, for example `{"match":"prefix"}` or `{"invoke":"roundrobin"}`. Defaults to `{}`. |
| `aRequestId` | `const Int64` | Ephemeral id used to correlate the dealer's `REGISTERED` reply with this request. Pass `0` to let the component auto-generate it. |

**Remarks**

Sends a WAMP2 `REGISTER` message (type id 64). On success the dealer answers with a `REGISTERED` frame surfaced through `OnWAMPRegistered`, carrying the **registration id** needed later to call `UnRegisterCall`. Each incoming call for this procedure subsequently fires `OnWAMPInvocation`, which the callee must answer with either `Invocation` (success) or `InvocationError` (failure).

**Example**

```pascal
WAMP2.RegisterCall('com.example.add');
```

### UnRegisterCall

Revokes a previously registered procedure using the registration id issued by the dealer.

```pascal
procedure UnRegisterCall(const aRegistrationId: Int64; const aRequestId: Int64 = 0);
```

```cpp
void __fastcall UnRegisterCall(const long long aRegistrationId, const long long aRequestId = 0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aRegistrationId` | `const Int64` | Registration id to revoke — the value originally handed out by the dealer inside the `REGISTERED` reply (captured via `OnWAMPRegistered`). |
| `aRequestId` | `const Int64` | Ephemeral id used to correlate the dealer's `UNREGISTERED` reply with this request. Pass `0` to let the component auto-generate it. |

**Remarks**

Sends a WAMP2 `UNREGISTER` message (type id 66). After the dealer acknowledges with an `UNREGISTERED` frame (surfaced via `OnWAMPUnRegistered`), further calls to the procedure URI are rejected with `wamp.error.no_such_procedure` unless another callee has it registered. Closing the session automatically releases every registration held by this client.

**Example**

```pascal
WAMP2.UnRegisterCall(RegistrationId);
```

### Invocation

Returns a successful result (YIELD) to the dealer in response to an INVOCATION dispatched to this callee.

```pascal
procedure Invocation(const aRegistrationId: Int64; const aDetails: String = ''; const aArguments: String = ''; const aArgumentsKw: String = ''; const aRequestId: Int64 = 0);
```

```cpp
void __fastcall Invocation(const long long aRegistrationId, const UnicodeString aDetails = '', const UnicodeString aArguments = '', const UnicodeString aArgumentsKw = '', const long long aRequestId = 0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aRegistrationId` | `const Int64` | Registration id under which the procedure was registered at the dealer — the value received in the original `OnWAMPInvocation` event. |
| `aDetails` | `const String` | JSON object with additional YIELD options, for example `{"progress":true}` to emit a progressive result instead of the final one. Defaults to empty. |
| `aArguments` | `const String` | JSON array of positional result elements (each of arbitrary type) returned to the caller. Leave empty when the procedure has no positional return payload. |
| `aArgumentsKw` | `const String` | JSON object of keyword result elements (each of arbitrary type) returned to the caller. Leave empty when the procedure has no named return payload. |
| `aRequestId` | `const Int64` | Request id from the original `INVOCATION` frame received from the dealer (the `Request` value surfaced in `OnWAMPInvocation`). The dealer uses it to correlate this reply with the originating `CALL`. |

**Remarks**

Sends a WAMP2 `YIELD` message (type id 70). This is the success path of the callee: the dealer receives the YIELD, repackages it as a `RESULT` frame and delivers it to the original caller through `OnWAMPResult`. When the procedure streams interim values, emit multiple YIELDs with `{"progress":true}` in `aDetails` and a final YIELD without that flag. For error outcomes use `InvocationError` instead.

**Example**

```pascal
procedure OnWAMPInvocation(Connection: TsgcWSConnection;
    RegistrationId, RequestId: Int64; Details, Arguments, ArgumentsKw: string);
begin
  WAMP2.Invocation(RegistrationId, '', '[42]', '', RequestId);
end;
```

### InvocationError

Returns an error URI and details to the dealer when the callee cannot fulfil an INVOCATION.

```pascal
procedure InvocationError(const aRequestId: Int64; const aDetails: String = '{}'; const aTopic: String = ''; const aArguments: String = ''; const aArgumentsKw: String = '');
```

```cpp
void __fastcall InvocationError(const long long aRequestId, const UnicodeString aDetails = '{}', const UnicodeString aTopic = '', const UnicodeString aArguments = '', const UnicodeString aArgumentsKw = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aRequestId` | `const Int64` | Request id from the original `INVOCATION` frame received from the dealer. The dealer uses it to correlate the error with the originating `CALL`. |
| `aDetails` | `const String` | JSON object with additional error details. Defaults to `{}`. |
| `aTopic` | `const String` | Error URI describing the failure, for example `wamp.error.invalid_argument`, `wamp.error.not_authorized` or an application-defined URI. |
| `aArguments` | `const String` | Optional JSON array of positional error payload elements (for example a human-readable message). Leave empty when no payload is needed. |
| `aArgumentsKw` | `const String` | Optional JSON object of keyword error payload elements. Leave empty when no payload is needed. |

**Remarks**

Sends a WAMP2 `ERROR` frame (type id 8) with the `INVOCATION` request type. The dealer relays the error to the original caller, where it surfaces through `OnWAMPError`. Use this method from within `OnWAMPInvocation` when the callee cannot honour the call — for validation failures, authorisation issues, or application-level exceptions. Successful outcomes must be returned with `Invocation` instead.

**Example**

```pascal
WAMP2.InvocationError(RequestId, '{}',
  'wamp.error.invalid_argument',
  '["missing operand"]');
```

### WriteData

Low-level escape hatch to emit a pre-built WAMP2 text or binary frame directly over the underlying WebSocket.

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
| `aText` | `const String` | Ready-to-send WAMP2 JSON text frame, for example `[48,1,{},"com.example.add",[23,19]]` for a CALL. Transmitted verbatim as a WebSocket text frame. |
| `aStream` | `TStream` | Source stream whose bytes are sent as a binary WebSocket frame. The current position is respected and the stream is read forward. |
| `aSize` | `Integer` | Number of bytes to send from the current position. Pass `0` to transmit from the current position to the end of the stream. |
| `aStreaming` | `const TwsStreaming` | Fragmentation mode: `stmNone` sends the payload as a single frame; `stmStart`, `stmContinue` and `stmEnd` emit WebSocket continuation frames when the payload is split into chunks. |

**Remarks**

Low-level escape hatch for emitting experimental or server-specific WAMP2 messages that the high-level API (`Call`, `Subscribe`, `Publish`, `RegisterCall`, etc.) does not expose. The text is written verbatim, so the caller is responsible for producing a well-formed WAMP2 array payload beginning with the correct message type id. Misuse can desynchronise the session or cause the router to disconnect the client.

Binary companion of the text overload, intended for serialisers that encode WAMP2 in a binary format (MsgPack, CBOR) or for experimental extensions. Bypasses all WAMP bookkeeping — no `OnWAMPResult`, `OnWAMPError` or `OnWAMPEvent` correlation is performed for data sent this way.

**Example**

```pascal
// send a hand-crafted WAMP2 HELLO frame
WAMP2.WriteData('[1,"realm1",{"roles":{"caller":{}}}]');
```

```pascal
var
  oStream: TFileStream;
begin
  oStream := TFileStream.Create('payload.bin', fmOpenRead);
  try
    WAMP2.WriteData(oStream);
  finally
    oStream.Free;
  end;
end;
```

