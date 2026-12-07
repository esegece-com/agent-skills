# TsgcAMQP1FrameAttach

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string AsJSON { get; }` | `string` |
| `int Count { get; }` | `int` |
| `TsgcAMQP1Descriptor DescriptorCode { get; }` | `TsgcAMQP1Descriptor` |
| `string DesiredCapabilities { get; set; }` | `string` |
| `TsgcAMQP1DataType FormatCode { get; }` | `TsgcAMQP1DataType` |
| `int Handle { get; set; }` | `int` |
| `bool IncompleteUnsettled { get; set; }` | `bool` |
| `int InitialDeliveryCount { get; set; }` | `int` |
| `long MaxMessageSize { get; set; }` | `long` |
| `string Name { get; set; }` | `string` |
| `string OfferedCapabilities { get; set; }` | `string` |
| `string Properties { get; set; }` | `string` |
| `TsgcAMQP1ReceiverSettleMode RcvSettleMode { get; set; }` | [TsgcAMQP1ReceiverSettleMode](TsgcAMQP1ReceiverSettleMode.md) |
| `bool Role { get; set; }` | `bool` |
| `int Size { get; }` | `int` |
| `TsgcAMQP1SenderSettleMode SndSettleMode { get; set; }` | [TsgcAMQP1SenderSettleMode](TsgcAMQP1SenderSettleMode.md) |
| `TsgcAMQP1FrameSource Source { get; }` | `TsgcAMQP1FrameSource` |
| `TsgcAMQP1FrameTarget Target { get; }` | `TsgcAMQP1FrameTarget` |
| `string Unsettled { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Read(byte[] aBytes)` | `void` |
| `byte[] Write()` | `byte[]` |

