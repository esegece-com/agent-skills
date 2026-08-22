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
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `TsgcWSMQTTConnect_Properties ConnectProperties { get; set; }` | [TsgcWSMQTTConnect_Properties](../types/TsgcWSMQTTConnect_Properties.md) |
| `string Guid { get; set; }` | `string` |
| `TsgcWSMQTTHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSMQTTHeartBeat_Options](../types/TsgcWSMQTTHeartBeat_Options.md) |
| `string ID { get; set; }` | `string` |
| `TsgcWSMQTTLWT_Options LastWillTestament { get; set; }` | [TsgcWSMQTTLWT_Options](../types/TsgcWSMQTTLWT_Options.md) |
| `TwsMQTTVersion MQTTVersion { get; set; }` | [TwsMQTTVersion](../types/TwsMQTTVersion.md) |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcWSMQTTQoS_Options QoS { get; set; }` | [TsgcWSMQTTQoS_Options](../types/TsgcWSMQTTQoS_Options.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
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
| `OnRawMessage` | [TsgcWSP_OnRawMessage](../types/TsgcWSP_OnRawMessage.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Auth(bool ReAuthenticate)` | `void` |
| `void Connect()` | `void` |
| `void Disconnect(int ReasonCode)` | `void` |
| `void Ping()` | `void` |
| `void Publish(string Topic, string Text)` | `void` |
| `bool PublishAndWait(string Topic, string Text, TmqttQoS QoS, int aTimeOut)` | `bool` |
| `void Subscribe(string Topic)` | `void` |
| `void UnSubscribe(string Topic)` | `void` |

