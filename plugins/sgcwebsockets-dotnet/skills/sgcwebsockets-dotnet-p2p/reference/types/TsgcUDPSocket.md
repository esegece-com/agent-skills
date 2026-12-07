# TsgcUDPSocket

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string Guid { get; }` | `string` |
| `string IP { get; set; }` | `string` |
| `TwsIPVersion IPVersion { get; set; }` | [TwsIPVersion](TwsIPVersion.md) |
| `string LocalIP { get; set; }` | `string` |
| `int LocalPort { get; set; }` | `int` |
| `byte[] MsgRead { get; set; }` | `byte[]` |
| `int Port { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void WriteData(byte[] aValue)` | `void` |
| `void WriteData(string aValue)` | `void` |

