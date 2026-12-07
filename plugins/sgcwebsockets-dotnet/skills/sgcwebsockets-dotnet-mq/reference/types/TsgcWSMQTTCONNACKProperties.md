# TsgcWSMQTTCONNACKProperties

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string AssignedClientIdentifier { get; set; }` | `string` |
| `string AuthenticationData { get; set; }` | `string` |
| `string AuthenticationMethod { get; set; }` | `string` |
| `byte[] Bytes { get; }` | `byte[]` |
| `int MaximumPacketSize { get; set; }` | `int` |
| `TmqttQoS MaximumQoS { get; set; }` | [TmqttQoS](TmqttQoS.md) |
| `string ReasonString { get; set; }` | `string` |
| `int ReceiveMaximum { get; set; }` | `int` |
| `string ResponseInformation { get; set; }` | `string` |
| `bool RetainAvailable { get; set; }` | `bool` |
| `int ServerKeepAlive { get; set; }` | `int` |
| `string ServerReference { get; set; }` | `string` |
| `int SessionExpiryInterval { get; set; }` | `int` |
| `bool SharedSubscriptionAvailable { get; set; }` | `bool` |
| `int Size { get; }` | `int` |
| `bool SubscriptionIdentifiersAvailable { get; set; }` | `bool` |
| `int TopicAliasMaximum { get; set; }` | `int` |
| `List<string> UserProperties { get; set; }` | `List<string>` |
| `bool WildcardSubscriptionAvailable { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddBoolean(bool aValue)` | `void` |
| `void AddByte(byte b)` | `void` |
| `void AddBytes(byte[] aBytes)` | `void` |
| `void AddInteger(int aValue)` | `void` |
| `void AddString(string aText, bool aHeader)` | `void` |
| `void AddVarInteger(int aValue)` | `void` |
| `void AddWord(int aValue)` | `void` |
| `void Clear()` | `void` |
| `void ReadBytes(byte[] aBytes)` | `void` |

