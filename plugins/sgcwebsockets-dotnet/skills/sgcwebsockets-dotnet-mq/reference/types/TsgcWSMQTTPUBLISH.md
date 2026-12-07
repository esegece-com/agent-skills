# TsgcWSMQTTPUBLISH

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `byte[] Bytes { get; }` | `byte[]` |
| `TsgcWSMQTTPublishData Data { get; set; }` | [TsgcWSMQTTPublishData](TsgcWSMQTTPublishData.md) |
| `TsgcWSMQTTPublishProperties PUBLISHProperties { get; set; }` | [TsgcWSMQTTPublishProperties](TsgcWSMQTTPublishProperties.md) |
| `int PacketIdentifier { get; set; }` | `int` |
| `int Size { get; }` | `int` |
| `string Text { get; set; }` | `string` |
| `string Topic { get; set; }` | `string` |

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

