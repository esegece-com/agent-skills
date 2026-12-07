# TsgcAMQP1FrameProperties

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `DateTime AbsoluteExpiryTime { get; set; }` | `DateTime` |
| `string AsJSON { get; }` | `string` |
| `string ContentEncoding { get; set; }` | `string` |
| `string ContentType { get; set; }` | `string` |
| `string CorrelationId { get; set; }` | `string` |
| `int Count { get; }` | `int` |
| `DateTime CreationTime { get; set; }` | `DateTime` |
| `TsgcAMQP1Descriptor DescriptorCode { get; }` | `TsgcAMQP1Descriptor` |
| `TsgcAMQP1DataType FormatCode { get; }` | `TsgcAMQP1DataType` |
| `string GroupId { get; set; }` | `string` |
| `int GroupSequence { get; set; }` | `int` |
| `string MessageId { get; set; }` | `string` |
| `string ReplyTo { get; set; }` | `string` |
| `string ReplyToGroupId { get; set; }` | `string` |
| `int Size { get; }` | `int` |
| `string Subject { get; set; }` | `string` |
| `byte[] UserId { get; set; }` | `byte[]` |
| `string _To { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Read(byte[] aBytes)` | `void` |
| `byte[] Write()` | `byte[]` |

