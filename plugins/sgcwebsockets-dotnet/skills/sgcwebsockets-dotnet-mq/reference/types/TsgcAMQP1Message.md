# TsgcAMQP1Message

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcAMQP1MessageApplicationData ApplicationData { get; }` | [TsgcAMQP1MessageApplicationData](TsgcAMQP1MessageApplicationData.md) |
| `TsgcAMQP1FrameApplicationProperties ApplicationProperties { get; }` | [TsgcAMQP1FrameApplicationProperties](TsgcAMQP1FrameApplicationProperties.md) |
| `TsgcAMQP1Delivery Delivery { get; set; }` | [TsgcAMQP1Delivery](TsgcAMQP1Delivery.md) |
| `TsgcAMQP1MessageDeliveryAnnotations DeliveryAnnotations { get; }` | [TsgcAMQP1MessageDeliveryAnnotations](TsgcAMQP1MessageDeliveryAnnotations.md) |
| `TsgcAMQP1MessageFooter Footer { get; }` | [TsgcAMQP1MessageFooter](TsgcAMQP1MessageFooter.md) |
| `int Format { get; set; }` | `int` |
| `TsgcAMQP1FrameHeader Header { get; }` | [TsgcAMQP1FrameHeader](TsgcAMQP1FrameHeader.md) |
| `TsgcAMQP1MessageAnnotations MessageAnnotations { get; }` | [TsgcAMQP1MessageAnnotations](TsgcAMQP1MessageAnnotations.md) |
| `string MessageId { get; set; }` | `string` |
| `TsgcAMQP1FrameProperties Properties { get; }` | [TsgcAMQP1FrameProperties](TsgcAMQP1FrameProperties.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Read(byte[] aBytes)` | `void` |
| `byte[] Write()` | `byte[]` |

