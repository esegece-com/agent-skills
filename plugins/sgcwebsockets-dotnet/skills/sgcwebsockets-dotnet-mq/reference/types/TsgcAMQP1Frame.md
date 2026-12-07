# TsgcAMQP1Frame

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool Async { get; set; }` | `bool` |
| `TsgcAMQP1FrameBody Body { get; }` | `TsgcAMQP1FrameBody` |
| `TsgcAMQP1ExtendedHeader ExtendedHeader { get; }` | `TsgcAMQP1ExtendedHeader` |
| `TsgcAMQP1Header Header { get; }` | `TsgcAMQP1Header` |
| `int MaxSize { get; set; }` | `int` |
| `TsgcAMQP1FramePayloadType_ContentBody Payload_ContentBody { get; }` | `TsgcAMQP1FramePayloadType_ContentBody` |
| `TsgcAMQP1FramePayloadType_ContentHeader Payload_ContentHeader { get; }` | `TsgcAMQP1FramePayloadType_ContentHeader` |
| `TsgcAMQP1FramePayloadType_HeartBeat Payload_HeartBeat { get; }` | `TsgcAMQP1FramePayloadType_HeartBeat` |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `byte[] GetRemainingBytes()` | `byte[]` |
| `int Read(byte[] aBytes, int aSize)` | `int` |
| `byte[] Write()` | `byte[]` |

