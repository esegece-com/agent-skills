# TsgcAMQPBasicProperties

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string AppId { get; set; }` | `string` |
| `string ContentEncoding { get; set; }` | `string` |
| `string ContentType { get; set; }` | `string` |
| `string CorrelationId { get; set; }` | `string` |
| `TsgcAMQPMessageDeliveryMode DeliveryMode { get; set; }` | [TsgcAMQPMessageDeliveryMode](TsgcAMQPMessageDeliveryMode.md) |
| `string Expiration { get; set; }` | `string` |
| `string Headers { get; set; }` | `string` |
| `string MessageId { get; set; }` | `string` |
| `byte Priority { get; set; }` | `byte` |
| `string ReplyTo { get; set; }` | `string` |
| `string Reserved { get; set; }` | `string` |
| `long TimeStamp { get; set; }` | `long` |
| `string UserId { get; set; }` | `string` |
| `string _Type { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Read(byte[] aBytes, int aOffset)` | `void` |
| `byte[] Write()` | `byte[]` |

