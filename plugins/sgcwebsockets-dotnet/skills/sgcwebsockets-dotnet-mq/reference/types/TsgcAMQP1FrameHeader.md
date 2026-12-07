# TsgcAMQP1FrameHeader

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string AsJSON { get; }` | `string` |
| `int Count { get; }` | `int` |
| `int DeliveryCount { get; set; }` | `int` |
| `TsgcAMQP1Descriptor DescriptorCode { get; }` | `TsgcAMQP1Descriptor` |
| `bool Durable { get; set; }` | `bool` |
| `bool FirstAcquirer { get; set; }` | `bool` |
| `TsgcAMQP1DataType FormatCode { get; }` | `TsgcAMQP1DataType` |
| `byte Priority { get; set; }` | `byte` |
| `int Size { get; }` | `int` |
| `int TTL { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Read(byte[] aBytes)` | `void` |
| `byte[] Write()` | `byte[]` |

