# TsgcAMQPFramePayload_Method_BasicGetOk

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `long DeliveryTag { get; set; }` | `long` |
| `string Exchange { get; set; }` | `string` |
| `int MessageCount { get; set; }` | `int` |
| `bool Redelivered { get; set; }` | `bool` |
| `string RoutingKey { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Read(byte[] aBytes)` | `void` |
| `byte[] Write()` | `byte[]` |

