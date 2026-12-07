# TsgcWSMQTTSUBACK

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `byte[] Bytes { get; }` | `byte[]` |
| `TsgcWSSUBACKS Codes { get; set; }` | [TsgcWSSUBACKS](TsgcWSSUBACKS.md) |
| `int PacketIdentifier { get; set; }` | `int` |
| `TsgcWSMQTTSUBACKProperties SUBACKProperties { get; set; }` | [TsgcWSMQTTSUBACKProperties](TsgcWSMQTTSUBACKProperties.md) |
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

