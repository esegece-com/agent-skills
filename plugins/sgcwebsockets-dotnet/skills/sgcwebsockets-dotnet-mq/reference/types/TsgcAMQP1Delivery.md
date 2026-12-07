# TsgcAMQP1Delivery

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool Batchable { get; set; }` | `bool` |
| `byte[] Buffer { get; set; }` | `byte[]` |
| `int BytesTransfered { get; set; }` | `int` |
| `int DeliveryId { get; set; }` | `int` |
| `byte[] DeliveryTag { get; set; }` | `byte[]` |
| `int Handle { get; set; }` | `int` |
| `object Link { get; set; }` | `object` |
| `int MessageFormat { get; set; }` | `int` |
| `string MessageId { get; set; }` | `string` |
| `string Name { get; set; }` | `string` |
| `bool Settled { get; set; }` | `bool` |
| `TsgcAMQP1SenderSettleMode SndSettleMode { get; set; }` | [TsgcAMQP1SenderSettleMode](TsgcAMQP1SenderSettleMode.md) |
| `TsgcAMQP1DeliveryState State { get; set; }` | `TsgcAMQP1DeliveryState` |
| `TsgcAMQP1Message _Message { get; }` | [TsgcAMQP1Message](TsgcAMQP1Message.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void SetMessage(TsgcAMQP1Message aMessage)` | `void` |
| `void SetMessageAndFreeOnDestroy(TsgcAMQP1Message aMessage)` | `void` |

