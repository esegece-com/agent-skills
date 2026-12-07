# TsgcWSMQTTPublishProperties

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `byte[] Bytes { get; }` | `byte[]` |
| `string ContentType { get; set; }` | `string` |
| `string CorrelationData { get; set; }` | `string` |
| `bool Enabled { get; set; }` | `bool` |
| `int MessageExpiryInterval { get; set; }` | `int` |
| `TwsMQTTPayloadFormat PayloadFormat { get; set; }` | [TwsMQTTPayloadFormat](TwsMQTTPayloadFormat.md) |
| `string ResponseTopic { get; set; }` | `string` |
| `int Size { get; }` | `int` |
| `int SubscriptionIdentifier { get; set; }` | `int` |
| `int SubscriptionIdentifierCount { get; }` | `int` |
| `int TopicAlias { get; set; }` | `int` |
| `List<string> UserProperties { get; set; }` | `List<string>` |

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
| `int SubscriptionIdentifiers(int aIndex)` | `int` |

