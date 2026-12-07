# TsgcWSPClient_MQTT

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSMQTTAuthentication_Options Authentication { get; set; }` | [TsgcWSMQTTAuthentication_Options](../types/TsgcWSMQTTAuthentication_Options.md) | Sends a UserName and Password in the MQTT CONNECT packet to authenticate the client against the broker. |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | References the TsgcWebSocketClient that carries MQTT frames when connecting over WebSockets. |
| `TsgcWSMQTTConnect_Properties ConnectProperties { get; set; }` | [TsgcWSMQTTConnect_Properties](../types/TsgcWSMQTTConnect_Properties.md) | MQTT 5.0 properties sent with the CONNECT packet: session expiry, receive maximum, packet size, topic aliases and extended authentication. |
| `string Guid { get; set; }` | `string` | Unique identifier that binds this subprotocol instance to its WebSocket or broker connection. |
| `TsgcWSMQTTHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSMQTTHeartBeat_Options](../types/TsgcWSMQTTHeartBeat_Options.md) | Sends MQTT PINGREQ packets periodically to keep the session alive and to detect silent broker drops. |
| `string LastError { get; }` | `string` | |
| `TsgcWSMQTTLWT_Options LastWillTestament { get; set; }` | [TsgcWSMQTTLWT_Options](../types/TsgcWSMQTTLWT_Options.md) | Registers a Will message the broker publishes on behalf of this client if the connection is lost ungracefully. |
| `TwsMQTTVersion MQTTVersion { get; set; }` | [TwsMQTTVersion](../types/TwsMQTTVersion.md) | Selects the MQTT protocol level advertised in the CONNECT packet (3.1.1 or 5.0). |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `string Protocol { get; }` | `string` | |
| `TsgcWSMQTTQoS_Options QoS { get; set; }` | [TsgcWSMQTTQoS_Options](../types/TsgcWSMQTTQoS_Options.md) | Default Quality of Service level and retry/timeout behavior for outbound QoS 1 and QoS 2 messages. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcWSMQTTMessage RcvMsg { get; }` | [TsgcWSMQTTMessage](../types/TsgcWSMQTTMessage.md) | |
| `TsgcWSMQTTMessage SndMsg { get; }` | [TsgcWSMQTTMessage](../types/TsgcWSMQTTMessage.md) | |
| `string Version { get; }` | `string` | Read-only string with the sgcWebSockets build version of the MQTT subprotocol component. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMQTTAuth` | [TsgcWSMQTTAuthEvent](../types/TsgcWSMQTTAuthEvent.md) | Fires during the MQTT 5 enhanced authentication exchange when the broker sends an AUTH packet. |
| `OnMQTTBeforeConnect` | [TsgcWSMQTTBeforeConnectEvent](../types/TsgcWSMQTTBeforeConnectEvent.md) | Fires before the CONNECT packet is sent; lets the app override CleanSession and ClientIdentifier. |
| `OnMQTTConnect` | [TsgcWSMQTTConnectEvent](../types/TsgcWSMQTTConnectEvent.md) | Fires after CONNACK is received; reports the Session flag, ReasonCode and MQTT 5 ConnectProperties. |
| `OnMQTTDisconnect` | [TsgcWSMQTTDisconnectEvent](../types/TsgcWSMQTTDisconnectEvent.md) | Fires when the broker sends a DISCONNECT or the session is closed; reports ReasonCode and MQTT 5 DisconnectProperties. |
| `OnMQTTPing` | [TsgcWSMQTTPingEvent](../types/TsgcWSMQTTPingEvent.md) | Fires when the client receives a PINGRESP acknowledging a previously sent PINGREQ. |
| `OnMQTTPubAck` | [TsgcWSMQTTPubAckEvent](../types/TsgcWSMQTTPubAckEvent.md) | Fires when a PUBACK is received for a QoS 1 publish (PUBLISH → PUBACK). |
| `OnMQTTPubComp` | [TsgcWSMQTTPubCompEvent](../types/TsgcWSMQTTPubCompEvent.md) | Fires on the fourth and final leg of the QoS 2 handshake when a PUBCOMP is received. |
| `OnMQTTPubRec` | [TsgcWSMQTTPubRecEvent](../types/TsgcWSMQTTPubRecEvent.md) | Fires on the second leg of the QoS 2 handshake (PUBLISH → PUBREC → PUBREL → PUBCOMP). |
| `OnMQTTPubRel` | [TsgcWSMQTTPubRelEvent](../types/TsgcWSMQTTPubRelEvent.md) | Fires on the third leg of the QoS 2 handshake when a PUBREL is received. |
| `OnMQTTPublish` | [TsgcWSMQTTPublishEvent](../types/TsgcWSMQTTPublishEvent.md) | Fires when the broker delivers an incoming PUBLISH message; exposes Topic, Text and MQTT 5 PublishProperties. |
| `OnMQTTPublishEx` | [TsgcWSMQTTPublishExEvent](../types/TsgcWSMQTTPublishExEvent.md) | Fires on incoming PUBLISH; delivers the payload as a TsgcWSMQTTPublishData (Value, Bytes, Stream) plus the raw TsgcWSMQTTMessage. |
| `OnMQTTSubscribe` | [TsgcWSMQTTSubscribeEvent](../types/TsgcWSMQTTSubscribeEvent.md) | Fires when a SUBACK is received in response to Subscribe; exposes per-topic reason codes and MQTT 5 SubscribeProperties. |
| `OnMQTTUnSubscribe` | [TsgcWSMQTTUnSubscribeEvent](../types/TsgcWSMQTTUnSubscribeEvent.md) | Fires when an UNSUBACK is received in response to UnSubscribe; exposes per-topic reason codes and MQTT 5 UnsubscribeProperties. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Auth(bool aReAuthenticate, TsgcWSMQTTAuth_Properties aAuthProperties)` | `void` | Sends an MQTT 5.0 AUTH packet to perform or continue enhanced authentication with the broker. |
| `void Connect()` | `void` | Sends an MQTT CONNECT packet to the broker over the underlying WebSocket transport. |
| `void Disconnect()` | `void` | Sends an MQTT DISCONNECT packet to end the session cleanly. |
| `void Disconnect(int aReasonCode, TsgcWSMQTTDisconnect_Properties aDisconnectProperties)` | `void` | Sends an MQTT DISCONNECT packet to end the session cleanly. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void LeaveCS()` | `void` | |
| `void Ping()` | `void` | Sends a PINGREQ control packet so the broker knows the session is still alive. |
| `int Publish(string aTopic, string aText, TmqttQoS aQoS, bool aRetain, TsgcWSMQTTPublish_Properties aPublishProperties)` | `int` | Publishes a message to a topic using the requested QoS and retain flags. |
| `int Publish(string aTopic, Stream aStream, TmqttQoS aQoS, bool aRetain, TsgcWSMQTTPublish_Properties aPublishProperties)` | `int` | Publishes a message to a topic using the requested QoS and retain flags. |
| `bool PublishAndWait(string aTopic, string aText, TmqttQoS aQoS, bool aRetain, TsgcWSMQTTPublish_Properties aPublishProperties, int aTimeout)` | `bool` | Publishes a message and blocks until the broker acknowledges it or the timeout elapses. |
| `bool PublishAndWait(string aTopic, Stream aStream, TmqttQoS aQoS, bool aRetain, TsgcWSMQTTPublish_Properties aPublishProperties, int aTimeout)` | `bool` | Publishes a message and blocks until the broker acknowledges it or the timeout elapses. |
| `void QueueClear()` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `int Subscribe(string aTopic, TmqttQoS aQoS, TsgcWSMQTTSubscribe_Properties aSubscribeProperties)` | `int` | Subscribes the client to one or more topic filters at the requested QoS. |
| `int Subscribe(TsgcWSTopics aTopics)` | `int` | Subscribes the client to one or more topic filters at the requested QoS. |
| `int UnSubscribe(string aTopic, TsgcWSMQTTUnsubscribe_Properties aUnsubscribeProperties)` | `int` | Removes one or more active topic subscriptions from the current MQTT session. |
| `int UnSubscribe(TsgcWSTopics aTopics)` | `int` | Removes one or more active topic subscriptions from the current MQTT session. |
| `void WriteData(string aText)` | `void` | Writes a pre-built MQTT control packet directly over the WebSocket transport. |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` | Writes a pre-built MQTT control packet directly over the WebSocket transport. |

## Method details

### Auth

Sends an MQTT 5.0 AUTH packet to perform or continue enhanced authentication with the broker.

```csharp
void Auth(bool aReAuthenticate, TsgcWSMQTTAuth_Properties aAuthProperties);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aReAuthenticate` | `bool` | When True, triggers re-authentication over an already connected session; when False, sends an AUTH packet as part of the initial challenge/response handshake. |
| `aAuthProperties` | `TsgcWSMQTTAuth_Properties` | Optional MQTT 5.0 AUTH properties (Authentication Method, Authentication Data, Reason String, User Properties). Pass nil to reuse the values configured on the component. |

**Remarks**

Available only for MQTT 5.0 sessions that negotiated an enhanced authentication method such as SCRAM or Kerberos. The broker replies through the OnMQTTAuth event, where the application supplies the next authentication data blob until the exchange succeeds or fails. Calling Auth on an MQTT 3.1.1 connection has no effect.

### Connect

Sends an MQTT CONNECT packet to the broker over the underlying WebSocket transport.

```csharp
void Connect();
```

**Remarks**

Call Connect once the parent WebSocket client is already connected, to initiate the MQTT-level handshake using the configured Client, Authentication, HeartBeat, LastWillTestament and ConnectProperties. The method returns immediately; the broker's CONNACK is reported asynchronously through the OnMQTTConnect event. Use OnMQTTBeforeConnect to tweak the CONNECT packet just before it is written.

### Disconnect

Sends an MQTT DISCONNECT packet to end the session cleanly.

```csharp
void Disconnect();
void Disconnect(int aReasonCode, TsgcWSMQTTDisconnect_Properties aDisconnectProperties);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aReasonCode` | `int` | MQTT 5.0 reason code reported to the broker (for example 0 = Normal, 4 = Disconnect with Will Message, 129 = Malformed Packet, 139 = Server Shutting Down). |
| `aDisconnectProperties` | `TsgcWSMQTTDisconnect_Properties` | Optional MQTT 5.0 properties such as Session Expiry Interval, Reason String, Server Reference or User Properties. Pass nil when no properties are required. |

**Remarks**

Performs a standard MQTT disconnect using reason code 0 (Normal Disconnection) and no extra properties. Use this overload when the application simply wants to log off and suppress delivery of the Last Will message. The underlying WebSocket transport is not closed here; call the parent client's Disconnect to tear down the socket.

MQTT 5.0 overload that lets the client signal why it is leaving. Setting aReasonCode to 4 asks the broker to publish the configured Last Will Testament, while any non-zero code causes the broker to log the abnormal close. Ignored when the session was negotiated as MQTT 3.1.1.

### Ping

Sends a PINGREQ control packet so the broker knows the session is still alive.

```csharp
void Ping();
```

**Remarks**

The component already pings automatically according to the HeartBeat interval negotiated during Connect, so explicit calls are only needed for diagnostics or when HeartBeat is disabled. The broker's PINGRESP is surfaced through the OnMQTTPing event. If no response is received within the keep-alive window the transport will be dropped.

### Publish

Publishes a message to a topic using the requested QoS and retain flags.

```csharp
int Publish(string aTopic, string aText, TmqttQoS aQoS, bool aRetain, TsgcWSMQTTPublish_Properties aPublishProperties);
int Publish(string aTopic, Stream aStream, TmqttQoS aQoS, bool aRetain, TsgcWSMQTTPublish_Properties aPublishProperties);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `string` | Fully qualified topic name the message is published to (no wildcards). |
| `aText` | `string` | UTF-8 payload sent as the PUBLISH packet body. |
| `aQoS` | `TmqttQoS` | Delivery guarantee: mtqsAtMostOnce (0), mtqsAtLeastOnce (1) or mtqsExactlyOnce (2). Defaults to mtqsAtMostOnce. |
| `aRetain` | `bool` | When True the broker stores the message as the retained value for the topic and forwards it to new subscribers. |
| `aPublishProperties` | `TsgcWSMQTTPublish_Properties` | Optional MQTT 5.0 properties (Content Type, Response Topic, Message Expiry, User Properties). Pass nil to omit. |
| `aStream` | `Stream` | Source stream whose full contents are sent verbatim as the PUBLISH payload. Position is saved and restored by the component. |

**Returns:** Packet identifier assigned to the PUBLISH packet; non-zero for QoS 1 and 2, zero for QoS 0. Use it to correlate with OnMQTTPubAck, OnMQTTPubRec and OnMQTTPubComp. Packet identifier for the PUBLISH packet; zero for QoS 0. Enables correlation with acknowledgement events. (`int`)

**Remarks**

Text overload, ideal for JSON documents and other UTF-8 content. The call returns as soon as the packet has been handed to the transport; QoS 1/2 acknowledgements are delivered asynchronously. Requires an active MQTT session established with Connect.

Binary overload for files, protobuf frames, images and other non-textual payloads. The stream is read in full before serialization, so very large payloads should be chunked at the application layer to avoid large allocations. Behaviour of QoS, Retain and properties is identical to the text overload.

### PublishAndWait

Publishes a message and blocks until the broker acknowledges it or the timeout elapses.

```csharp
bool PublishAndWait(string aTopic, string aText, TmqttQoS aQoS, bool aRetain, TsgcWSMQTTPublish_Properties aPublishProperties, int aTimeout);
bool PublishAndWait(string aTopic, Stream aStream, TmqttQoS aQoS, bool aRetain, TsgcWSMQTTPublish_Properties aPublishProperties, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `string` | Target topic name for the PUBLISH packet. |
| `aText` | `string` | UTF-8 payload of the message. |
| `aQoS` | `TmqttQoS` | Delivery guarantee. Only QoS 1 and QoS 2 produce a broker acknowledgement, so QoS 0 returns True immediately after the packet is written. |
| `aRetain` | `bool` | Retain flag forwarded to the broker. |
| `aPublishProperties` | `TsgcWSMQTTPublish_Properties` | Optional MQTT 5.0 publish properties. Pass nil when not needed. |
| `aTimeout` | `int` | Maximum time, in milliseconds, to wait for the matching PUBACK (QoS 1) or PUBCOMP (QoS 2). Defaults to 10000. |
| `aStream` | `Stream` | Stream supplying the raw bytes sent as the payload. Read in full before transmission. |

**Returns:** True when the broker acknowledged the message before the timeout expired; False when the wait timed out or the session dropped. True on acknowledgement, False on timeout or disconnection. (`bool`)

**Remarks**

Synchronous text overload. Useful for request/response workflows and startup scripts where the caller must know the message reached the broker before proceeding. Must not be invoked from the component's own event callbacks, since those are already serialised on the transport thread and would deadlock.

Synchronous binary overload suited to file upload flows where the calling code must confirm each chunk was stored by the broker. Avoid invoking it from event handlers, and use realistic timeouts when sending large payloads over slow networks.

### Subscribe

Subscribes the client to one or more topic filters at the requested QoS.

```csharp
int Subscribe(string aTopic, TmqttQoS aQoS, TsgcWSMQTTSubscribe_Properties aSubscribeProperties);
int Subscribe(TsgcWSTopics aTopics);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `string` | Topic filter to subscribe to; single-level (+) and multi-level (#) wildcards are supported. |
| `aQoS` | `TmqttQoS` | Maximum QoS the broker should deliver for matching messages. Defaults to mtqsAtMostOnce. |
| `aSubscribeProperties` | `TsgcWSMQTTSubscribe_Properties` | Optional MQTT 5.0 properties such as Subscription Identifier, No Local flag, Retain As Published or Retain Handling. Pass nil to use defaults. |
| `aTopics` | `TsgcWSTopics` | Collection of topic filters with individual QoS settings, sent as a single SUBSCRIBE packet. |

**Returns:** Packet identifier of the SUBSCRIBE packet. Correlate it with the grant reported through OnMQTTSubscribe to learn the QoS the broker actually assigned. Packet identifier of the batched SUBSCRIBE packet; used to correlate all grants received through OnMQTTSubscribe. (`int`)

**Remarks**

Single-topic overload, the most common form. Incoming messages are surfaced through OnMQTTPublish (or OnMQTTPublishEx for MQTT 5.0). The broker may downgrade QoS if it does not support the requested level or if ACL rules apply.

Batch overload that subscribes to several filters in one round-trip. Prefer it over a loop of single-topic calls to cut network chatter and give the broker the chance to return a full reason-code list in a single SUBACK.

### UnSubscribe

Removes one or more active topic subscriptions from the current MQTT session.

```csharp
int UnSubscribe(string aTopic, TsgcWSMQTTUnsubscribe_Properties aUnsubscribeProperties);
int UnSubscribe(TsgcWSTopics aTopics);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTopic` | `string` | Exact topic filter, matching a previous Subscribe call, to remove. |
| `aUnsubscribeProperties` | `TsgcWSMQTTUnsubscribe_Properties` | Optional MQTT 5.0 properties (for example User Properties). Pass nil when not required. |
| `aTopics` | `TsgcWSTopics` | Collection of topic filters to drop with a single UNSUBSCRIBE packet. |

**Returns:** Packet identifier assigned to the UNSUBSCRIBE packet; correlate it with OnMQTTUnSubscribe to read the broker's reason codes. Packet identifier of the batched UNSUBSCRIBE packet. (`int`)

**Remarks**

Single-topic overload. The filter must match the one originally passed to Subscribe, including wildcards, otherwise the broker will report a "No subscription existed" reason code. Pending messages already in flight may still be delivered after the call.

Batch overload useful when logging off a client that tracks many filters, or when a mode change forces rewiring of several subscriptions at once. Each entry in the collection produces its own reason code in the broker's UNSUBACK, reported through OnMQTTUnSubscribe.

### WriteData

Writes a pre-built MQTT control packet directly over the WebSocket transport.

```csharp
void WriteData(string aText);
void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Raw payload to transmit inside a binary WebSocket frame. Typically a hex-encoded MQTT packet produced by an external encoder. |

**Remarks**

Advanced, low-level escape hatch for sending experimental or vendor-specific MQTT packets that the high-level API does not expose. The text is sent verbatim after hex-decoding, bypassing packet-id tracking, flow control and QoS bookkeeping. Misuse can desynchronise the session; prefer Publish, Subscribe, UnSubscribe, Disconnect or Auth whenever possible.

