# TsgcWSMQTTCONNACK

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `byte[] Bytes { get; }` | `byte[]` |
| `TsgcWSMQTTCONNACKProperties CONNACKProperties { get; set; }` | [TsgcWSMQTTCONNACKProperties](TsgcWSMQTTCONNACKProperties.md) |
| `int ReasonCode { get; set; }` | `int` |
| `string ReasonName { get; set; }` | `string` |
| `bool Session { get; set; }` | `bool` |
| `int Size { get; }` | `int` |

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

