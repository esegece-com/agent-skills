# TsgcWSMQTTMessage

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSMQTTAUTH AUTH { get; set; }` | [TsgcWSMQTTAUTH](TsgcWSMQTTAUTH.md) |
| `TsgcWSMQTTAuth_Properties AUTHProperties { get; set; }` | [TsgcWSMQTTAuth_Properties](TsgcWSMQTTAuth_Properties.md) |
| `TsgcWSMQTTCONNACK CONNACK { get; set; }` | [TsgcWSMQTTCONNACK](TsgcWSMQTTCONNACK.md) |
| `bool CleanSession { get; set; }` | `bool` |
| `string ClientId { get; set; }` | `string` |
| `TsgcWSMQTTConnect_Properties ConnectProperties { get; set; }` | [TsgcWSMQTTConnect_Properties](TsgcWSMQTTConnect_Properties.md) |
| `string ConnectionId { get; set; }` | `string` |
| `TsgcWSMQTTDISCONNECT DISCONNECT { get; set; }` | [TsgcWSMQTTDISCONNECT](TsgcWSMQTTDISCONNECT.md) |
| `TsgcWSMQTTDisconnect_Properties DISCONNECTProperties { get; set; }` | [TsgcWSMQTTDisconnect_Properties](TsgcWSMQTTDisconnect_Properties.md) |
| `TsgcWSMQTTFixedHeader FixedHeader { get; set; }` | [TsgcWSMQTTFixedHeader](TsgcWSMQTTFixedHeader.md) |
| `TwsMQTTVersion MQTTVersion { get; set; }` | [TwsMQTTVersion](TwsMQTTVersion.md) |
| `TsgcWSMQTTPUBACK PUBACK { get; set; }` | [TsgcWSMQTTPUBACK](TsgcWSMQTTPUBACK.md) |
| `TsgcWSMQTTPUBCOMP PUBCOMP { get; set; }` | [TsgcWSMQTTPUBCOMP](TsgcWSMQTTPUBCOMP.md) |
| `TsgcWSMQTTPUBLISH PUBLISH { get; set; }` | [TsgcWSMQTTPUBLISH](TsgcWSMQTTPUBLISH.md) |
| `TsgcWSMQTTPublish_Properties PUBLISHProperties { get; set; }` | [TsgcWSMQTTPublish_Properties](TsgcWSMQTTPublish_Properties.md) |
| `TsgcWSMQTTPUBREC PUBREC { get; set; }` | [TsgcWSMQTTPUBREC](TsgcWSMQTTPUBREC.md) |
| `TsgcWSMQTTPUBREL PUBREL { get; set; }` | [TsgcWSMQTTPUBREL](TsgcWSMQTTPUBREL.md) |
| `TsgcWSMQTTPayLoadHeader PayLoadHeader { get; set; }` | [TsgcWSMQTTPayLoadHeader](TsgcWSMQTTPayLoadHeader.md) |
| `TsgcWSMQTTSUBACK SUBACK { get; set; }` | [TsgcWSMQTTSUBACK](TsgcWSMQTTSUBACK.md) |
| `Stream StreamRead { get; set; }` | `Stream` |
| `TsgcWSMQTTSubscribe_Properties SubscribeProperties { get; set; }` | [TsgcWSMQTTSubscribe_Properties](TsgcWSMQTTSubscribe_Properties.md) |
| `int ThreadId { get; set; }` | `int` |
| `TsgcWSMQTTUNSUBACK UNSUBACK { get; set; }` | [TsgcWSMQTTUNSUBACK](TsgcWSMQTTUNSUBACK.md) |
| `TsgcWSMQTTUnsubscribe_Properties UnsubscribeProperties { get; set; }` | [TsgcWSMQTTUnsubscribe_Properties](TsgcWSMQTTUnsubscribe_Properties.md) |
| `TsgcWSMQTTVariableHeader VariableHeader { get; set; }` | [TsgcWSMQTTVariableHeader](TsgcWSMQTTVariableHeader.md) |
| `TsgcWSMQTTWill_Properties WillProperties { get; set; }` | [TsgcWSMQTTWill_Properties](TsgcWSMQTTWill_Properties.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `void ClearStreamReadTCP()` | `void` |
| `TsgcWSMQTTMessage Clone()` | [TsgcWSMQTTMessage](TsgcWSMQTTMessage.md) |
| `byte[] DoAuth(bool aReAuthenticate)` | `byte[]` |
| `byte[] DoConnect(bool aAuthentication, string aAuthUser, string aAuthPass, bool aWillFlag, string aWillTopic, string aWillText, TmqttQoS aWillQoS, bool aWillRetain, bool aKeepAliveEnabled, int aKeepAliveInterval)` | `byte[]` |
| `byte[] DoDisconnect(int aReasonCode)` | `byte[]` |
| `byte[] DoPing()` | `byte[]` |
| `byte[] DoPubAck(int aPacketIdentifier)` | `byte[]` |
| `byte[] DoPubComp(int aPacketIdentifier)` | `byte[]` |
| `byte[] DoPubRec(int aPacketIdentifier)` | `byte[]` |
| `byte[] DoPubRel(int aPacketIdentifier)` | `byte[]` |
| `byte[] DoPublish(int aPacketIdentifier, string aTopic, string aText, TmqttQoS aQoS, bool aRetain, bool aDuplicate)` | `byte[]` |
| `byte[] DoPublish(int aPacketIdentifier, string aTopic, Stream aStream, TmqttQoS aQoS, bool aRetain, bool aDuplicate)` | `byte[]` |
| `byte[] DoSubscribe(int aPacketIdentifier, TsgcWSTopics aTopics)` | `byte[]` |
| `byte[] DoUnSubscribe(int aPacketIdentifier, TsgcWSTopics aTopics)` | `byte[]` |
| `bool Read(Stream aStream)` | `bool` |
| `bool ReadTCP(Stream aStream)` | `bool` |

