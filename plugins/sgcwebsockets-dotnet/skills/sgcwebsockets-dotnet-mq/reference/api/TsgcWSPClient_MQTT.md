# TsgcWSPClient_MQTT

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSMQTTAuthentication_Options Authentication { get; set; }` | [TsgcWSMQTTAuthentication_Options](../types/TsgcWSMQTTAuthentication_Options.md) |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `TsgcWSMQTTConnect_Properties ConnectProperties { get; set; }` | [TsgcWSMQTTConnect_Properties](../types/TsgcWSMQTTConnect_Properties.md) |
| `string Guid { get; set; }` | `string` |
| `TsgcWSMQTTHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSMQTTHeartBeat_Options](../types/TsgcWSMQTTHeartBeat_Options.md) |
| `string LastError { get; }` | `string` |
| `TsgcWSMQTTLWT_Options LastWillTestament { get; set; }` | [TsgcWSMQTTLWT_Options](../types/TsgcWSMQTTLWT_Options.md) |
| `TwsMQTTVersion MQTTVersion { get; set; }` | [TwsMQTTVersion](../types/TwsMQTTVersion.md) |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string Protocol { get; }` | `string` |
| `TsgcWSMQTTQoS_Options QoS { get; set; }` | [TsgcWSMQTTQoS_Options](../types/TsgcWSMQTTQoS_Options.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcWSMQTTMessage RcvMsg { get; }` | [TsgcWSMQTTMessage](../types/TsgcWSMQTTMessage.md) |
| `TsgcWSMQTTMessage SndMsg { get; }` | [TsgcWSMQTTMessage](../types/TsgcWSMQTTMessage.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMQTTAuth` | [TsgcWSMQTTAuthEvent](../types/TsgcWSMQTTAuthEvent.md) |
| `OnMQTTBeforeConnect` | [TsgcWSMQTTBeforeConnectEvent](../types/TsgcWSMQTTBeforeConnectEvent.md) |
| `OnMQTTConnect` | [TsgcWSMQTTConnectEvent](../types/TsgcWSMQTTConnectEvent.md) |
| `OnMQTTDisconnect` | [TsgcWSMQTTDisconnectEvent](../types/TsgcWSMQTTDisconnectEvent.md) |
| `OnMQTTPing` | [TsgcWSMQTTPingEvent](../types/TsgcWSMQTTPingEvent.md) |
| `OnMQTTPubAck` | [TsgcWSMQTTPubAckEvent](../types/TsgcWSMQTTPubAckEvent.md) |
| `OnMQTTPubComp` | [TsgcWSMQTTPubCompEvent](../types/TsgcWSMQTTPubCompEvent.md) |
| `OnMQTTPubRec` | [TsgcWSMQTTPubRecEvent](../types/TsgcWSMQTTPubRecEvent.md) |
| `OnMQTTPubRel` | [TsgcWSMQTTPubRelEvent](../types/TsgcWSMQTTPubRelEvent.md) |
| `OnMQTTPublish` | [TsgcWSMQTTPublishEvent](../types/TsgcWSMQTTPublishEvent.md) |
| `OnMQTTPublishEx` | [TsgcWSMQTTPublishExEvent](../types/TsgcWSMQTTPublishExEvent.md) |
| `OnMQTTSubscribe` | [TsgcWSMQTTSubscribeEvent](../types/TsgcWSMQTTSubscribeEvent.md) |
| `OnMQTTUnSubscribe` | [TsgcWSMQTTUnSubscribeEvent](../types/TsgcWSMQTTUnSubscribeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Auth(bool aReAuthenticate, TsgcWSMQTTAuth_Properties aAuthProperties)` | `void` |
| `void Connect()` | `void` |
| `void Disconnect()` | `void` |
| `void Disconnect(int aReasonCode, TsgcWSMQTTDisconnect_Properties aDisconnectProperties)` | `void` |
| `void Dispose()` | `void` |
| `void EnterCS()` | `void` |
| `void LeaveCS()` | `void` |
| `void Ping()` | `void` |
| `int Publish(string aTopic, string aText, TmqttQoS aQoS, bool aRetain, TsgcWSMQTTPublish_Properties aPublishProperties)` | `int` |
| `int Publish(string aTopic, Stream aStream, TmqttQoS aQoS, bool aRetain, TsgcWSMQTTPublish_Properties aPublishProperties)` | `int` |
| `bool PublishAndWait(string aTopic, string aText, TmqttQoS aQoS, bool aRetain, TsgcWSMQTTPublish_Properties aPublishProperties, int aTimeout)` | `bool` |
| `bool PublishAndWait(string aTopic, Stream aStream, TmqttQoS aQoS, bool aRetain, TsgcWSMQTTPublish_Properties aPublishProperties, int aTimeout)` | `bool` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `int Subscribe(string aTopic, TmqttQoS aQoS, TsgcWSMQTTSubscribe_Properties aSubscribeProperties)` | `int` |
| `int Subscribe(TsgcWSTopics aTopics)` | `int` |
| `int UnSubscribe(string aTopic, TsgcWSMQTTUnsubscribe_Properties aUnsubscribeProperties)` | `int` |
| `int UnSubscribe(TsgcWSTopics aTopics)` | `int` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

