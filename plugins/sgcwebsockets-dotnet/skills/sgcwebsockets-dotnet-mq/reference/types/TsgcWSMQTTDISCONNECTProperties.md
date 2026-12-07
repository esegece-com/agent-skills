# TsgcWSMQTTDISCONNECTProperties

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `byte[] Bytes { get; }` | `byte[]` |
| `string ReasonString { get; set; }` | `string` |
| `string ServerReference { get; set; }` | `string` |
| `int SessionExpiryInterval { get; set; }` | `int` |
| `int Size { get; }` | `int` |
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

