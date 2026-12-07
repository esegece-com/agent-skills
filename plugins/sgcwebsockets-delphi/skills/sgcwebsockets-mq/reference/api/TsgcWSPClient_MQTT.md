# TsgcWSPClient_MQTT

unit: sgcWebSocket_Protocols
Edition: Standard

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
function Publish(const aTopic, aText: String; aQoS: TmqttQoS = mtqsAtMostOnce; aRetain: Boolean = False; const aPublishProperties: TsgcWSMQTTPublish_Properties = nil) : Word;
function PublishAndWait(const aTopic, aText: String; aQoS: TmqttQoS = mtqsAtMostOnce; aRetain: Boolean = False; const aPublishProperties: TsgcWSMQTTPublish_Properties = nil; const aTimeout: Integer = 10000): Boolean;
function Subscribe(const aTopic: String; aQoS: TmqttQoS = mtqsAtMostOnce; const aSubscribeProperties: TsgcWSMQTTSubscribe_Properties = nil) : Word;
function UnSubscribe(const aTopic: string; aUnsubscribeProperties: TsgcWSMQTTUnsubscribe_Properties = nil) : Word;
procedure Disconnect;
procedure Auth(aReAuthenticate: Boolean; aAuthProperties: TsgcWSMQTTAuth_Properties = nil);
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
bool __fastcall PublishAndWait(const UnicodeString aTopic, const UnicodeString aText, TmqttQoS aQoS = mtqsAtMostOnce, bool aRetain = False, TsgcWSMQTTPublish_Properties * const aPublishProperties = nil, const int aTimeout = 10000);
unsigned short __fastcall Subscribe(const UnicodeString aTopic, TmqttQoS aQoS = mtqsAtMostOnce, TsgcWSMQTTSubscribe_Properties * const aSubscribeProperties = nil);
unsigned short __fastcall UnSubscribe(const UnicodeString aTopic, TsgcWSMQTTUnsubscribe_Properties * aUnsubscribeProperties = nil);
void __fastcall Disconnect();
void __fastcall Auth(bool aReAuthenticate, TsgcWSMQTTAuth_Properties * aAuthProperties = nil);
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

