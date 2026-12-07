# TsgcAMQP1Link

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Channel { get; }` | `int` |
| `bool Closed { get; }` | `bool` |
| `TsgcSerialNumberArithmetic Credit { get; }` | [TsgcSerialNumberArithmetic](TsgcSerialNumberArithmetic.md) |
| `TsgcAMQP1Delivery CurrentDelivery { get; }` | [TsgcAMQP1Delivery](TsgcAMQP1Delivery.md) |
| `TsgcSerialNumberArithmetic DeliveryCount { get; }` | [TsgcSerialNumberArithmetic](TsgcSerialNumberArithmetic.md) |
| `bool Drain { get; }` | `bool` |
| `int Handle { get; }` | `int` |
| `TsgcAMQP1LinkMode Mode { get; }` | [TsgcAMQP1LinkMode](TsgcAMQP1LinkMode.md) |
| `string Name { get; }` | `string` |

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

