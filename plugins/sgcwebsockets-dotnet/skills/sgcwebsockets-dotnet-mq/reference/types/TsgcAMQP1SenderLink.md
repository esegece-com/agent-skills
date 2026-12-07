# TsgcAMQP1SenderLink

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string CBSReplyTo { get; set; }` | `string` |
| `int Channel { get; }` | `int` |
| `bool Closed { get; }` | `bool` |
| `TsgcSerialNumberArithmetic Credit { get; }` | [TsgcSerialNumberArithmetic](TsgcSerialNumberArithmetic.md) |
| `TsgcAMQP1Delivery CurrentDelivery { get; }` | [TsgcAMQP1Delivery](TsgcAMQP1Delivery.md) |
| `TsgcSerialNumberArithmetic DeliveryCount { get; }` | [TsgcSerialNumberArithmetic](TsgcSerialNumberArithmetic.md) |
| `bool Drain { get; }` | `bool` |
| `int Handle { get; }` | `int` |
| `TsgcAMQP1LinkMode Mode { get; }` | [TsgcAMQP1LinkMode](TsgcAMQP1LinkMode.md) |
| `string Name { get; }` | `string` |
| `TsgcAMQP1Deliveries PendingDeliveries { get; }` | [TsgcAMQP1Deliveries](TsgcAMQP1Deliveries.md) |
| `TsgcAMQP1SenderSettleMode SndSettleMode { get; }` | [TsgcAMQP1SenderSettleMode](TsgcAMQP1SenderSettleMode.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnCommand` | [TsgcAMQP1OnLinkCommandEvent](TsgcAMQP1OnLinkCommandEvent.md) |
| `OnException` | [TsgcAMQP1OnExceptionEvent](TsgcAMQP1OnExceptionEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void CloseLink(TsgcAMQP1RecordError aError)` | `void` |
| `void CloseLink(string aError)` | `void` |
| `void CloseLink()` | `void` |
| `bool SendMessage(TsgcAMQP1Message aMessage, TsgcAMQP1MethodOptions_SendMessage aOptions)` | `bool` |
| `bool SendMessage(string aText, string aMessageId, TsgcAMQP1MethodOptions_SendMessage aOptions)` | `bool` |

