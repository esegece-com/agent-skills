# TsgcAMQPFramePayload_Method_ConnectionClose

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcAMQPClass FailClassId { get; set; }` | [TsgcAMQPClass](TsgcAMQPClass.md) |
| `TsgcAMQPMethod FailMethodId { get; set; }` | [TsgcAMQPMethod](TsgcAMQPMethod.md) |
| `int ReplyCode { get; set; }` | `int` |
| `string ReplyText { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Read(byte[] aBytes)` | `void` |
| `byte[] Write()` | `byte[]` |

