# TsgcAMQPFramePayload_Method_BasicDeliver

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string ConsumerTag { get; set; }` | `string` |
| `long DeliveryTag { get; set; }` | `long` |
| `string Exchange { get; set; }` | `string` |
| `bool Redelivered { get; set; }` | `bool` |
| `string RoutingKey { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Read(byte[] aBytes)` | `void` |
| `byte[] Write()` | `byte[]` |

