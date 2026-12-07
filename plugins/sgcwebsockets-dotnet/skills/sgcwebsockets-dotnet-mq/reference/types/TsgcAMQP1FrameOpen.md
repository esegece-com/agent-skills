# TsgcAMQP1FrameOpen

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string AsJSON { get; }` | `string` |
| `int ChannelMax { get; set; }` | `int` |
| `string ContainerId { get; set; }` | `string` |
| `int Count { get; }` | `int` |
| `TsgcAMQP1Descriptor DescriptorCode { get; }` | `TsgcAMQP1Descriptor` |
| `string DesiredCapabilities { get; set; }` | `string` |
| `TsgcAMQP1DataType FormatCode { get; }` | `TsgcAMQP1DataType` |
| `string Hostname { get; set; }` | `string` |
| `int IdleTimeout { get; set; }` | `int` |
| `string IncomingLocales { get; set; }` | `string` |
| `long MaxFrameSize { get; set; }` | `long` |
| `string OfferedCapabilities { get; set; }` | `string` |
| `string OutgoingLocales { get; set; }` | `string` |
| `string Properties { get; set; }` | `string` |
| `int Size { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Read(byte[] aBytes)` | `void` |
| `byte[] Write()` | `byte[]` |

