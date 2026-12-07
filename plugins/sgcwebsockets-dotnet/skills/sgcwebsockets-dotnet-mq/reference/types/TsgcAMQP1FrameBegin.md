# TsgcAMQP1FrameBegin

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string AsJSON { get; }` | `string` |
| `int Count { get; }` | `int` |
| `TsgcAMQP1Descriptor DescriptorCode { get; }` | `TsgcAMQP1Descriptor` |
| `string DesiredCapabilities { get; set; }` | `string` |
| `TsgcAMQP1DataType FormatCode { get; }` | `TsgcAMQP1DataType` |
| `long HandleMax { get; set; }` | `long` |
| `int IncomingWindow { get; set; }` | `int` |
| `int NextOutgoingId { get; set; }` | `int` |
| `string OfferedCapabilities { get; set; }` | `string` |
| `int OutgoingWindow { get; set; }` | `int` |
| `string Properties { get; set; }` | `string` |
| `int RemoteChannel { get; set; }` | `int` |
| `int Size { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Read(byte[] aBytes)` | `void` |
| `byte[] Write()` | `byte[]` |

