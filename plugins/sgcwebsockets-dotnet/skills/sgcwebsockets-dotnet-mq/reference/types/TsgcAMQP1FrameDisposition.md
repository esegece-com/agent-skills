# TsgcAMQP1FrameDisposition

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string AsJSON { get; }` | `string` |
| `bool Batchable { get; set; }` | `bool` |
| `int Count { get; }` | `int` |
| `TsgcAMQP1Descriptor DescriptorCode { get; }` | `TsgcAMQP1Descriptor` |
| `int First { get; set; }` | `int` |
| `TsgcAMQP1DataType FormatCode { get; }` | `TsgcAMQP1DataType` |
| `bool FreeState { get; set; }` | `bool` |
| `int Last { get; set; }` | `int` |
| `bool LastAssigned { get; }` | `bool` |
| `bool Role { get; set; }` | `bool` |
| `bool Settled { get; set; }` | `bool` |
| `int Size { get; }` | `int` |
| `TsgcAMQP1DeliveryState State { get; set; }` | `TsgcAMQP1DeliveryState` |

## Methods

| Method | Returns |
| --- | --- |
| `void Read(byte[] aBytes)` | `void` |
| `byte[] Write()` | `byte[]` |

