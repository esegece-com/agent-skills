# TsgcRCON_Packet

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string Body { get; set; }` | `string` |
| `char EmptyString { get; }` | `char` |
| `int ID { get; set; }` | `int` |
| `int PacketSize { get; }` | `int` |
| `int PacketType { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void ReadBytes(byte[] aBytes, ref int aOffset)` | `void` |
| `byte[] WriteBytes()` | `byte[]` |

