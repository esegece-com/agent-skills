# TsgcWSPClient_MQTT

unit: sgcWebSocket_Protocols
Edition: Standard

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

The MQTT component provides a lightweight, fully-featured MQTT client implementation with support for versions 3.

The MQTT component provides a lightweight, fully-featured MQTT client implementation with support for versions 3.1.1 and 5.0. The component supports plaintext and secure connections over both standard TCP and WebSockets.

Connection to an MQTT server is simple, you need to drop this component in the form and select a TsgcWebSocketClient Component using Client Property. Set host and port in TsgcWebSocketClient and set Active := True to connect.

MQTT v5.0 is not backward compatible (like v3.1.1). Obviously too many new things are introduced so existing implementations have to be revisited.

According to the specification, MQTT v5.0 adds a significant number of new features to MQTT while keeping much of the core in place.

- The Clean Session flag functionality is divided into 2 properties to allow for finer control over session state data: the CleanStart parameter and the new SessionExpInterval.
- Server disconnect: Allow DISCONNECT to be sent by the Server to indicate the reason the connection is closed.
- All response packets (CONNACK, PUBACK, PUBREC, PUBREL, PUBCOMP, SUBACK, UNSUBACK, DISCONNECT) now contain a reason code and reason string describing why operations succeeded or failed.
- Enhanced authentication: Provide a mechanism to enable challenge/response style authentication including mutual authentication. This allows SASL style authentication to be used if supported by both Client and Server, and includes the ability for a Client to re-authenticate within a connection.
- The Request / Response pattern is formalized by the addition of the ResponseTopic.
- Shared Subscriptions: Add shared subscription support allowing for load balanced consumers of a subscription.
- Topic Aliases can be sent by both client and server to refer to topic filters by shorter numerical identifiers in order to save bandwidth.
- Servers can communicate what features they support in ConnectionProperties.
- Server reference: Allow the Server to specify an alternate Server to use on CONNACK or DISCONNECT. This can be used as a redirect or to do provisioning.
- More: message expiration, Receive Maximums and Maximum Packet Sizes, and a Will Delay interval are all supported.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | `__property TsgcWSComponent_WSClient * Client;` | References the TsgcWebSocketClient that carries MQTT frames when connecting over WebSockets. |
| `Broker: TsgcWSProtocol_Broker_Client` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | `__property TsgcWSProtocol_Broker_Client * Broker;` | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `Authentication: TsgcWSMQTTAuthentication_Options` | [TsgcWSMQTTAuthentication_Options](../types/TsgcWSMQTTAuthentication_Options.md) | `__property TsgcWSMQTTAuthentication_Options * Authentication;` | Sends a UserName and Password in the MQTT CONNECT packet to authenticate the client against the broker. |
| `HeartBeat: TsgcWSMQTTHeartBeat_Options` | [TsgcWSMQTTHeartBeat_Options](../types/TsgcWSMQTTHeartBeat_Options.md) | `__property TsgcWSMQTTHeartBeat_Options * HeartBeat;` | Sends MQTT PINGREQ packets periodically to keep the session alive and to detect silent broker drops. |
| `LastWillTestament: TsgcWSMQTTLWT_Options` | [TsgcWSMQTTLWT_Options](../types/TsgcWSMQTTLWT_Options.md) | `__property TsgcWSMQTTLWT_Options * LastWillTestament;` | Registers a Will message the broker publishes on behalf of this client if the connection is lost ungracefully. |
| `QoS: TsgcWSMQTTQoS_Options` | [TsgcWSMQTTQoS_Options](../types/TsgcWSMQTTQoS_Options.md) | `__property TsgcWSMQTTQoS_Options * QoS;` | Default Quality of Service level and retry/timeout behavior for outbound QoS 1 and QoS 2 messages. |
| `ConnectProperties: TsgcWSMQTTConnect_Properties` | [TsgcWSMQTTConnect_Properties](../types/TsgcWSMQTTConnect_Properties.md) | `__property TsgcWSMQTTConnect_Properties * ConnectProperties;` | MQTT 5.0 properties sent with the CONNECT packet: session expiry, receive maximum, packet size, topic aliases and extended authentication. |
| `MQTTVersion: TwsMQTTVersion` | [TwsMQTTVersion](../types/TwsMQTTVersion.md) | `__property TwsMQTTVersion MQTTVersion;` | Selects the MQTT protocol level advertised in the CONNECT packet (3.1.1 or 5.0). |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Unique identifier that binds this subprotocol instance to its WebSocket or broker connection. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets build version of the MQTT subprotocol component. |
| `SndMsg: TsgcWSMQTTMessage (read-only)` | [TsgcWSMQTTMessage](../types/TsgcWSMQTTMessage.md) | `__property TsgcWSMQTTMessage * SndMsg /* read-only */;` |  |
| `RcvMsg: TsgcWSMQTTMessage (read-only)` | [TsgcWSMQTTMessage](../types/TsgcWSMQTTMessage.md) | `__property TsgcWSMQTTMessage * RcvMsg /* read-only */;` |  |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnMQTTBeforeConnect: TsgcWSMQTTBeforeConnectEvent` | [TsgcWSMQTTBeforeConnectEvent](../types/TsgcWSMQTTBeforeConnectEvent.md) | `__property TsgcWSMQTTBeforeConnectEvent OnMQTTBeforeConnect;` | Fires before the CONNECT packet is sent; lets the app override CleanSession and ClientIdentifier. |
| `OnMQTTConnect: TsgcWSMQTTConnectEvent` | [TsgcWSMQTTConnectEvent](../types/TsgcWSMQTTConnectEvent.md) | `__property TsgcWSMQTTConnectEvent OnMQTTConnect;` | Fires after CONNACK is received; reports the Session flag, ReasonCode and MQTT 5 ConnectProperties. |
| `OnMQTTPing: TsgcWSMQTTPingEvent` | [TsgcWSMQTTPingEvent](../types/TsgcWSMQTTPingEvent.md) | `__property TsgcWSMQTTPingEvent OnMQTTPing;` | Fires when the client receives a PINGRESP acknowledging a previously sent PINGREQ. |
| `OnMQTTPublish: TsgcWSMQTTPublishEvent` | [TsgcWSMQTTPublishEvent](../types/TsgcWSMQTTPublishEvent.md) | `__property TsgcWSMQTTPublishEvent OnMQTTPublish;` | Fires when the broker delivers an incoming PUBLISH message; exposes Topic, Text and MQTT 5 PublishProperties. |
| `OnMQTTPublishEx: TsgcWSMQTTPublishExEvent` | [TsgcWSMQTTPublishExEvent](../types/TsgcWSMQTTPublishExEvent.md) | `__property TsgcWSMQTTPublishExEvent OnMQTTPublishEx;` | Fires on incoming PUBLISH; delivers the payload as a TsgcWSMQTTPublishData (Value, Bytes, Stream) plus the raw TsgcWSMQTTMessage. |
| `OnMQTTPubAck: TsgcWSMQTTPubAckEvent` | [TsgcWSMQTTPubAckEvent](../types/TsgcWSMQTTPubAckEvent.md) | `__property TsgcWSMQTTPubAckEvent OnMQTTPubAck;` | Fires when a PUBACK is received for a QoS 1 publish (PUBLISH → PUBACK). |
| `OnMQTTPubRec: TsgcWSMQTTPubRecEvent` | [TsgcWSMQTTPubRecEvent](../types/TsgcWSMQTTPubRecEvent.md) | `__property TsgcWSMQTTPubRecEvent OnMQTTPubRec;` | Fires on the second leg of the QoS 2 handshake (PUBLISH → PUBREC → PUBREL → PUBCOMP). |
| `OnMQTTPubRel: TsgcWSMQTTPubRelEvent` | [TsgcWSMQTTPubRelEvent](../types/TsgcWSMQTTPubRelEvent.md) | `__property TsgcWSMQTTPubRelEvent OnMQTTPubRel;` | Fires on the third leg of the QoS 2 handshake when a PUBREL is received. |
| `OnMQTTPubComp: TsgcWSMQTTPubCompEvent` | [TsgcWSMQTTPubCompEvent](../types/TsgcWSMQTTPubCompEvent.md) | `__property TsgcWSMQTTPubCompEvent OnMQTTPubComp;` | Fires on the fourth and final leg of the QoS 2 handshake when a PUBCOMP is received. |
| `OnMQTTSubscribe: TsgcWSMQTTSubscribeEvent` | [TsgcWSMQTTSubscribeEvent](../types/TsgcWSMQTTSubscribeEvent.md) | `__property TsgcWSMQTTSubscribeEvent OnMQTTSubscribe;` | Fires when a SUBACK is received in response to Subscribe; exposes per-topic reason codes and MQTT 5 SubscribeProperties. |
| `OnMQTTUnSubscribe: TsgcWSMQTTUnSubscribeEvent` | [TsgcWSMQTTUnSubscribeEvent](../types/TsgcWSMQTTUnSubscribeEvent.md) | `__property TsgcWSMQTTUnSubscribeEvent OnMQTTUnSubscribe;` | Fires when an UNSUBACK is received in response to UnSubscribe; exposes per-topic reason codes and MQTT 5 UnsubscribeProperties. |
| `OnMQTTDisconnect: TsgcWSMQTTDisconnectEvent` | [TsgcWSMQTTDisconnectEvent](../types/TsgcWSMQTTDisconnectEvent.md) | `__property TsgcWSMQTTDisconnectEvent OnMQTTDisconnect;` | Fires when the broker sends a DISCONNECT or the session is closed; reports ReasonCode and MQTT 5 DisconnectProperties. |
| `OnMQTTAuth: TsgcWSMQTTAuthEvent` | [TsgcWSMQTTAuthEvent](../types/TsgcWSMQTTAuthEvent.md) | `__property TsgcWSMQTTAuthEvent OnMQTTAuth;` | Fires during the MQTT 5 enhanced authentication exchange when the broker sends an AUTH packet. |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` |  |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` |  |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` |  |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` |  |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` |  |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` |  |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` |  |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure WriteData(const aText: String);
procedure Connect;
procedure Ping;
function Publish(const aTopic, aText: String; aQoS: TmqttQoS = mtqsAtMostOnce; aRetain: Boolean = False; const aPublishProperties: TsgcWSMQTTPublish_Properties = nil): Word;
function Publish(const aTopic: String; const aStream: TStream; aQoS: TmqttQoS = mtqsAtMostOnce; aRetain: Boolean = False; const aPublishProperties: TsgcWSMQTTPublish_Properties = nil): Word;
function PublishAndWait(const aTopic, aText: String; aQoS: TmqttQoS = mtqsAtMostOnce; aRetain: Boolean = False; const aPublishProperties: TsgcWSMQTTPublish_Properties = nil; const aTimeout: Integer = 10000): Boolean;
function PublishAndWait(const aTopic: String; const aStream: TStream; aQoS: TmqttQoS = mtqsAtMostOnce; aRetain: Boolean = False; const aPublishProperties: TsgcWSMQTTPublish_Properties = nil; const aTimeout: Integer = 10000): Boolean;
function Subscribe(const aTopic: String; aQoS: TmqttQoS = mtqsAtMostOnce; const aSubscribeProperties: TsgcWSMQTTSubscribe_Properties = nil): Word;
function Subscribe(aTopics: TsgcWSTopics): Word;
function UnSubscribe(const aTopic: string; aUnsubscribeProperties: TsgcWSMQTTUnsubscribe_Properties = nil): Word;
function UnSubscribe(aTopics: TsgcWSTopics): Word;
procedure Disconnect;
procedure Disconnect(aReasonCode: Integer; aDisconnectProperties: TsgcWSMQTTDisconnect_Properties = nil);
procedure Auth(aReAuthenticate: Boolean; aAuthProperties: TsgcWSMQTTAuth_Properties = nil);
procedure WriteData(aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall WriteData(const UnicodeString aText);
void __fastcall Connect();
void __fastcall Ping();
unsigned short __fastcall Publish(const UnicodeString aTopic, const UnicodeString aText, TmqttQoS aQoS = mtqsAtMostOnce, bool aRetain = False, TsgcWSMQTTPublish_Properties * const aPublishProperties = nil);
unsigned short __fastcall Publish(const UnicodeString aTopic, TStream * const aStream, TmqttQoS aQoS = mtqsAtMostOnce, bool aRetain = False, TsgcWSMQTTPublish_Properties * const aPublishProperties = nil);
bool __fastcall PublishAndWait(const UnicodeString aTopic, const UnicodeString aText, TmqttQoS aQoS = mtqsAtMostOnce, bool aRetain = False, TsgcWSMQTTPublish_Properties * const aPublishProperties = nil, const int aTimeout = 10000);
bool __fastcall PublishAndWait(const UnicodeString aTopic, TStream * const aStream, TmqttQoS aQoS = mtqsAtMostOnce, bool aRetain = False, TsgcWSMQTTPublish_Properties * const aPublishProperties = nil, const int aTimeout = 10000);
unsigned short __fastcall Subscribe(const UnicodeString aTopic, TmqttQoS aQoS = mtqsAtMostOnce, TsgcWSMQTTSubscribe_Properties * const aSubscribeProperties = nil);
unsigned short __fastcall Subscribe(TsgcWSTopics * aTopics);
unsigned short __fastcall UnSubscribe(const UnicodeString aTopic, TsgcWSMQTTUnsubscribe_Properties * aUnsubscribeProperties = nil);
unsigned short __fastcall UnSubscribe(TsgcWSTopics * aTopics);
void __fastcall Disconnect();
void __fastcall Disconnect(int aReasonCode, TsgcWSMQTTDisconnect_Properties * aDisconnectProperties = nil);
void __fastcall Auth(bool aReAuthenticate, TsgcWSMQTTAuth_Properties * aAuthProperties = nil);
void __fastcall WriteData(TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `WriteData` | Writes a pre-built MQTT control packet directly over the WebSocket transport. |
| `Connect` | Sends an MQTT CONNECT packet to the broker over the underlying WebSocket transport. |
| `Ping` | Sends a PINGREQ control packet so the broker knows the session is still alive. |
| `Publish` | Publishes a message to a topic using the requested QoS and retain flags. |
| `PublishAndWait` | Publishes a message and blocks until the broker acknowledges it or the timeout elapses. |
| `Subscribe` | Subscribes the client to one or more topic filters at the requested QoS. |
| `UnSubscribe` | Removes one or more active topic subscriptions from the current MQTT session. |
| `Disconnect` | Sends an MQTT DISCONNECT packet to end the session cleanly. |
| `Auth` | Sends an MQTT 5.0 AUTH packet to perform or continue enhanced authentication with the broker. |

## Method details

### WriteData

Writes a pre-built MQTT control packet directly over the WebSocket transport.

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
| `aText` | `const String` | Raw payload to transmit inside a binary WebSocket frame. Typically a hex-encoded MQTT packet produced by an external encoder. |

**Remarks**

Advanced, low-level escape hatch for sending experimental or vendor-specific MQTT packets that the high-level API does not expose. The text is sent verbatim after hex-decoding, bypassing packet-id tracking, flow control and QoS bookkeeping. Misuse can desynchronise the session; prefer Publish, Subscribe, UnSubscribe, Disconnect or Auth whenever possible.

**Example**

```pascal
// send a crafted MQTT PINGREQ (0xC0 0x00)
MQTT.WriteData('C000');
```

### Connect

Sends an MQTT CONNECT packet to the broker over the underlying WebSocket transport.

```pascal
procedure Connect;
```

```cpp
void __fastcall Connect();
```

**Remarks**

Call Connect once the parent WebSocket client is already connected, to initiate the MQTT-level handshake using the configured Client, Authentication, HeartBeat, LastWillTestament and ConnectProperties. The method returns immediately; the broker's CONNACK is reported asynchronously through the OnMQTTConnect event. Use OnMQTTBeforeConnect to tweak the CONNECT packet just before it is written.

**Example**

```pascal
WSClient.Active := True;
MQTT.Connect;
```

### Ping

Sends a PINGREQ control packet so the broker knows the session is still alive.

```pascal
procedure Ping;
```

```cpp
void __fastcall Ping();
```

**Remarks**

The component already pings automatically according to the HeartBeat interval negotiated during Connect, so explicit calls are only needed for diagnostics or when HeartBeat is disabled. The broker's PINGRESP is surfaced through the OnMQTTPing event. If no response is received within the keep-alive window the transport will be dropped.

**Example**

```pascal
MQTT.Ping;
```

### Publish

Publishes a message to a topic using the requested QoS and retain flags.

```pascal
function Publish(const aTopic, aText: String; aQoS: TmqttQoS = mtqsAtMostOnce; aRetain: Boolean = False; const aPublishProperties: TsgcWSMQTTPublish_Properties = nil): Word;
function Publish(const aTopic: String; const aStream: TStream; aQoS: TmqttQoS = mtqsAtMostOnce; aRetain: Boolean = False; const aPublishProperties: TsgcWSMQTTPublish_Properties = nil): Word;
```

```cpp
unsigned short __fastcall Publish(const UnicodeString aTopic, const UnicodeString aText, TmqttQoS aQoS = mtqsAtMostOnce, bool aRetain = False, TsgcWSMQTTPublish_Properties * const aPublishProperties = nil);
unsigned short __fastcall Publish(const UnicodeString aTopic, TStream * const aStream, TmqttQoS aQoS = mtqsAtMostOnce, bool aRetain = False, TsgcWSMQTTPublish_Properties * const aPublishProperties = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `const String` | Fully qualified topic name the message is published to (no wildcards). |
| `aText` | `const String` | UTF-8 payload sent as the PUBLISH packet body. |
| `aQoS` | `TmqttQoS` | Delivery guarantee: mtqsAtMostOnce (0), mtqsAtLeastOnce (1) or mtqsExactlyOnce (2). Defaults to mtqsAtMostOnce. |
| `aRetain` | `Boolean` | When True the broker stores the message as the retained value for the topic and forwards it to new subscribers. |
| `aPublishProperties` | `const TsgcWSMQTTPublish_Properties` | Optional MQTT 5.0 properties (Content Type, Response Topic, Message Expiry, User Properties). Pass nil to omit. |
| `aStream` | `const TStream` | Source stream whose full contents are sent verbatim as the PUBLISH payload. Position is saved and restored by the component. |

**Returns:** Packet identifier assigned to the PUBLISH packet; non-zero for QoS 1 and 2, zero for QoS 0. Use it to correlate with OnMQTTPubAck, OnMQTTPubRec and OnMQTTPubComp. (`Word`)

**Remarks**

Text overload, ideal for JSON documents and other UTF-8 content. The call returns as soon as the packet has been handed to the transport; QoS 1/2 acknowledgements are delivered asynchronously. Requires an active MQTT session established with Connect.

Binary overload for files, protobuf frames, images and other non-textual payloads. The stream is read in full before serialization, so very large payloads should be chunked at the application layer to avoid large allocations. Behaviour of QoS, Retain and properties is identical to the text overload.

**Example**

```pascal
MQTT.Publish('sensors/temp', '{"value":22.5}', mtqsAtLeastOnce, True);
```

```pascal
oStream := TFileStream.Create('firmware.bin', fmOpenRead or fmShareDenyWrite);
try
  MQTT.Publish('devices/123/firmware', oStream, mtqsExactlyOnce);
finally
  oStream.Free;
end;
```

### PublishAndWait

Publishes a message and blocks until the broker acknowledges it or the timeout elapses.

```pascal
function PublishAndWait(const aTopic, aText: String; aQoS: TmqttQoS = mtqsAtMostOnce; aRetain: Boolean = False; const aPublishProperties: TsgcWSMQTTPublish_Properties = nil; const aTimeout: Integer = 10000): Boolean;
function PublishAndWait(const aTopic: String; const aStream: TStream; aQoS: TmqttQoS = mtqsAtMostOnce; aRetain: Boolean = False; const aPublishProperties: TsgcWSMQTTPublish_Properties = nil; const aTimeout: Integer = 10000): Boolean;
```

```cpp
bool __fastcall PublishAndWait(const UnicodeString aTopic, const UnicodeString aText, TmqttQoS aQoS = mtqsAtMostOnce, bool aRetain = False, TsgcWSMQTTPublish_Properties * const aPublishProperties = nil, const int aTimeout = 10000);
bool __fastcall PublishAndWait(const UnicodeString aTopic, TStream * const aStream, TmqttQoS aQoS = mtqsAtMostOnce, bool aRetain = False, TsgcWSMQTTPublish_Properties * const aPublishProperties = nil, const int aTimeout = 10000);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `const String` | Target topic name for the PUBLISH packet. |
| `aText` | `const String` | UTF-8 payload of the message. |
| `aQoS` | `TmqttQoS` | Delivery guarantee. Only QoS 1 and QoS 2 produce a broker acknowledgement, so QoS 0 returns True immediately after the packet is written. |
| `aRetain` | `Boolean` | Retain flag forwarded to the broker. |
| `aPublishProperties` | `const TsgcWSMQTTPublish_Properties` | Optional MQTT 5.0 publish properties. Pass nil when not needed. |
| `aTimeout` | `const Integer` | Maximum time, in milliseconds, to wait for the matching PUBACK (QoS 1) or PUBCOMP (QoS 2). Defaults to 10000. |
| `aStream` | `const TStream` | Stream supplying the raw bytes sent as the payload. Read in full before transmission. |

**Returns:** True when the broker acknowledged the message before the timeout expired; False when the wait timed out or the session dropped. (`Boolean`)

**Remarks**

Synchronous text overload. Useful for request/response workflows and startup scripts where the caller must know the message reached the broker before proceeding. Must not be invoked from the component's own event callbacks, since those are already serialised on the transport thread and would deadlock.

Synchronous binary overload suited to file upload flows where the calling code must confirm each chunk was stored by the broker. Avoid invoking it from event handlers, and use realistic timeouts when sending large payloads over slow networks.

**Example**

```pascal
if not MQTT.PublishAndWait('alerts/critical', '{"code":500}', mtqsAtLeastOnce, False, nil, 5000) then
  raise Exception.Create('broker did not acknowledge alert');
```

```pascal
oStream := TMemoryStream.Create;
try
  oStream.LoadFromFile('config.bin');
  if not MQTT.PublishAndWait('devices/123/config', oStream, mtqsExactlyOnce, True, nil, 30000) then
    ShowMessage('config upload failed');
finally
  oStream.Free;
end;
```

### Subscribe

Subscribes the client to one or more topic filters at the requested QoS.

```pascal
function Subscribe(const aTopic: String; aQoS: TmqttQoS = mtqsAtMostOnce; const aSubscribeProperties: TsgcWSMQTTSubscribe_Properties = nil): Word;
function Subscribe(aTopics: TsgcWSTopics): Word;
```

```cpp
unsigned short __fastcall Subscribe(const UnicodeString aTopic, TmqttQoS aQoS = mtqsAtMostOnce, TsgcWSMQTTSubscribe_Properties * const aSubscribeProperties = nil);
unsigned short __fastcall Subscribe(TsgcWSTopics * aTopics);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `const String` | Topic filter to subscribe to; single-level (+) and multi-level (#) wildcards are supported. |
| `aQoS` | `TmqttQoS` | Maximum QoS the broker should deliver for matching messages. Defaults to mtqsAtMostOnce. |
| `aSubscribeProperties` | `const TsgcWSMQTTSubscribe_Properties` | Optional MQTT 5.0 properties such as Subscription Identifier, No Local flag, Retain As Published or Retain Handling. Pass nil to use defaults. |
| `aTopics` | `TsgcWSTopics` | Collection of topic filters with individual QoS settings, sent as a single SUBSCRIBE packet. |

**Returns:** Packet identifier of the SUBSCRIBE packet. Correlate it with the grant reported through OnMQTTSubscribe to learn the QoS the broker actually assigned. (`Word`)

**Remarks**

Single-topic overload, the most common form. Incoming messages are surfaced through OnMQTTPublish (or OnMQTTPublishEx for MQTT 5.0). The broker may downgrade QoS if it does not support the requested level or if ACL rules apply.

Batch overload that subscribes to several filters in one round-trip. Prefer it over a loop of single-topic calls to cut network chatter and give the broker the chance to return a full reason-code list in a single SUBACK.

**Example**

```pascal
MQTT.Subscribe('sensors/+/temperature', mtqsAtLeastOnce);
```

```pascal
oTopics := TsgcWSTopics.Create;
try
  oTopics.Add('sensors/#', mtqsAtLeastOnce);
  oTopics.Add('alerts/#', mtqsExactlyOnce);
  MQTT.Subscribe(oTopics);
finally
  oTopics.Free;
end;
```

### UnSubscribe

Removes one or more active topic subscriptions from the current MQTT session.

```pascal
function UnSubscribe(const aTopic: string; aUnsubscribeProperties: TsgcWSMQTTUnsubscribe_Properties = nil): Word;
function UnSubscribe(aTopics: TsgcWSTopics): Word;
```

```cpp
unsigned short __fastcall UnSubscribe(const UnicodeString aTopic, TsgcWSMQTTUnsubscribe_Properties * aUnsubscribeProperties = nil);
unsigned short __fastcall UnSubscribe(TsgcWSTopics * aTopics);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `const string` | Exact topic filter, matching a previous Subscribe call, to remove. |
| `aUnsubscribeProperties` | `TsgcWSMQTTUnsubscribe_Properties` | Optional MQTT 5.0 properties (for example User Properties). Pass nil when not required. |
| `aTopics` | `TsgcWSTopics` | Collection of topic filters to drop with a single UNSUBSCRIBE packet. |

**Returns:** Packet identifier assigned to the UNSUBSCRIBE packet; correlate it with OnMQTTUnSubscribe to read the broker's reason codes. (`Word`)

**Remarks**

Single-topic overload. The filter must match the one originally passed to Subscribe, including wildcards, otherwise the broker will report a "No subscription existed" reason code. Pending messages already in flight may still be delivered after the call.

Batch overload useful when logging off a client that tracks many filters, or when a mode change forces rewiring of several subscriptions at once. Each entry in the collection produces its own reason code in the broker's UNSUBACK, reported through OnMQTTUnSubscribe.

**Example**

```pascal
MQTT.UnSubscribe('sensors/+/temperature');
```

```pascal
oTopics := TsgcWSTopics.Create;
try
  oTopics.Add('sensors/#');
  oTopics.Add('alerts/#');
  MQTT.UnSubscribe(oTopics);
finally
  oTopics.Free;
end;
```

### Disconnect

Sends an MQTT DISCONNECT packet to end the session cleanly.

```pascal
procedure Disconnect;
procedure Disconnect(aReasonCode: Integer; aDisconnectProperties: TsgcWSMQTTDisconnect_Properties = nil);
```

```cpp
void __fastcall Disconnect();
void __fastcall Disconnect(int aReasonCode, TsgcWSMQTTDisconnect_Properties * aDisconnectProperties = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aReasonCode` | `Integer` | MQTT 5.0 reason code reported to the broker (for example 0 = Normal, 4 = Disconnect with Will Message, 129 = Malformed Packet, 139 = Server Shutting Down). |
| `aDisconnectProperties` | `TsgcWSMQTTDisconnect_Properties` | Optional MQTT 5.0 properties such as Session Expiry Interval, Reason String, Server Reference or User Properties. Pass nil when no properties are required. |

**Remarks**

Performs a standard MQTT disconnect using reason code 0 (Normal Disconnection) and no extra properties. Use this overload when the application simply wants to log off and suppress delivery of the Last Will message. The underlying WebSocket transport is not closed here; call the parent client's Disconnect to tear down the socket.

MQTT 5.0 overload that lets the client signal why it is leaving. Setting aReasonCode to 4 asks the broker to publish the configured Last Will Testament, while any non-zero code causes the broker to log the abnormal close. Ignored when the session was negotiated as MQTT 3.1.1.

**Example**

```pascal
MQTT.Disconnect;
```

```pascal
oProps := TsgcWSMQTTDisconnect_Properties.Create;
try
  oProps.ReasonString := 'client shutting down';
  MQTT.Disconnect(0, oProps);
finally
  oProps.Free;
end;
```

### Auth

Sends an MQTT 5.0 AUTH packet to perform or continue enhanced authentication with the broker.

```pascal
procedure Auth(aReAuthenticate: Boolean; aAuthProperties: TsgcWSMQTTAuth_Properties = nil);
```

```cpp
void __fastcall Auth(bool aReAuthenticate, TsgcWSMQTTAuth_Properties * aAuthProperties = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aReAuthenticate` | `Boolean` | When True, triggers re-authentication over an already connected session; when False, sends an AUTH packet as part of the initial challenge/response handshake. |
| `aAuthProperties` | `TsgcWSMQTTAuth_Properties` | Optional MQTT 5.0 AUTH properties (Authentication Method, Authentication Data, Reason String, User Properties). Pass nil to reuse the values configured on the component. |

**Remarks**

Available only for MQTT 5.0 sessions that negotiated an enhanced authentication method such as SCRAM or Kerberos. The broker replies through the OnMQTTAuth event, where the application supplies the next authentication data blob until the exchange succeeds or fails. Calling Auth on an MQTT 3.1.1 connection has no effect.

**Example**

```pascal
oAuthProps := TsgcWSMQTTAuth_Properties.Create;
try
  oAuthProps.AuthenticationMethod := 'SCRAM-SHA-256';
  oAuthProps.AuthenticationData := vClientFinalMessage;
  MQTT.Auth(False, oAuthProps);
finally
  oAuthProps.Free;
end;
```

