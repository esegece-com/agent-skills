# TsgcAMQP1SenderLink

kind: class
unit: sgcAMQP1_Session

## Properties

| Delphi | Type |
| --- | --- |
| `CBSReplyTo: string` | `string` |
| `PendingDeliveries: TsgcAMQP1Deliveries` | [TsgcAMQP1Deliveries](./TsgcAMQP1Deliveries.md) |
| `SndSettleMode: TsgcAMQP1SenderSettleMode` | [TsgcAMQP1SenderSettleMode](./TsgcAMQP1SenderSettleMode.md) |
| `Channel: Word` | `Word` |
| `Handle: Cardinal` | `Cardinal` |
| `Mode: TsgcAMQP1LinkMode` | [TsgcAMQP1LinkMode](./TsgcAMQP1LinkMode.md) |
| `Name: string` | `string` |
| `Closed: Boolean (read-only)` | `Boolean` |
| `Drain: Boolean (read-only)` | `Boolean` |
| `CurrentDelivery: TsgcAMQP1Delivery` | [TsgcAMQP1Delivery](./TsgcAMQP1Delivery.md) |
| `DeliveryCount: TsgcSerialNumberArithmetic` | [TsgcSerialNumberArithmetic](./TsgcSerialNumberArithmetic.md) |
| `Credit: TsgcSerialNumberArithmetic` | [TsgcSerialNumberArithmetic](./TsgcSerialNumberArithmetic.md) |
| `ID: String` | `String` |
| `Order: Int64` | `Int64` |

## Events

| Delphi | Type |
| --- | --- |
| `OnCommand: TsgcAMQP1OnLinkCommandEvent` | [TsgcAMQP1OnLinkCommandEvent](./TsgcAMQP1OnLinkCommandEvent.md) |
| `OnException: TsgcAMQP1OnExceptionEvent` | [TsgcAMQP1OnExceptionEvent](./TsgcAMQP1OnExceptionEvent.md) |

## Methods

```pascal
procedure CloseLink(const aError: TsgcAMQP1RecordError);
procedure CloseLink(const aError: string);
procedure CloseLink;
```

