# TsgcAMQP1ReceiverLink

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcSerialNumberArithmetic Available { get; }` | [TsgcSerialNumberArithmetic](TsgcSerialNumberArithmetic.md) |
| `int Channel { get; }` | `int` |
| `bool Closed { get; }` | `bool` |
| `TsgcSerialNumberArithmetic Credit { get; }` | [TsgcSerialNumberArithmetic](TsgcSerialNumberArithmetic.md) |
| `TsgcSerialNumberArithmetic CreditConsumed { get; }` | [TsgcSerialNumberArithmetic](TsgcSerialNumberArithmetic.md) |
| `int CreditLimit { get; }` | `int` |
| `TsgcAMQP1Delivery CurrentDelivery { get; }` | [TsgcAMQP1Delivery](TsgcAMQP1Delivery.md) |
| `TsgcSerialNumberArithmetic DeliveryCount { get; }` | [TsgcSerialNumberArithmetic](TsgcSerialNumberArithmetic.md) |
| `bool Drain { get; }` | `bool` |
| `int Handle { get; }` | `int` |
| `bool IsCBSLink { get; set; }` | `bool` |
| `long MaxMessageSize { get; set; }` | `long` |
| `bool MessageSizeExceeded { get; }` | `bool` |
| `TsgcAMQP1LinkMode Mode { get; }` | [TsgcAMQP1LinkMode](TsgcAMQP1LinkMode.md) |
| `string Name { get; }` | `string` |
| `TsgcAMQP1ReceiverSettleMode RcvSettleMode { get; }` | [TsgcAMQP1ReceiverSettleMode](TsgcAMQP1ReceiverSettleMode.md) |
| `TsgcAMQP1SessionReadMode ReadMode { get; }` | [TsgcAMQP1SessionReadMode](TsgcAMQP1SessionReadMode.md) |
| `string ReplyTo { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnCommand` | [TsgcAMQP1OnLinkCommandEvent](TsgcAMQP1OnLinkCommandEvent.md) |
| `OnException` | [TsgcAMQP1OnExceptionEvent](TsgcAMQP1OnExceptionEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddDelivery(TsgcAMQP1Delivery aDelivery)` | `void` |
| `void CloseLink(TsgcAMQP1RecordError aError)` | `void` |
| `void CloseLink(string aError)` | `void` |
| `void CloseLink()` | `void` |
| `bool RemoveDelivery(TsgcAMQP1Delivery aDelivery)` | `bool` |

