# TsgcAMQP1FrameDetach

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string AsJSON { get; }` | `string` |
| `bool Closed { get; set; }` | `bool` |
| `int Count { get; }` | `int` |
| `TsgcAMQP1Descriptor DescriptorCode { get; }` | `TsgcAMQP1Descriptor` |
| `TsgcAMQP1FrameError Error { get; }` | [TsgcAMQP1FrameError](TsgcAMQP1FrameError.md) |
| `TsgcAMQP1DataType FormatCode { get; }` | `TsgcAMQP1DataType` |
| `int Handle { get; set; }` | `int` |
| `int Size { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Read(byte[] aBytes)` | `void` |
| `byte[] Write()` | `byte[]` |

