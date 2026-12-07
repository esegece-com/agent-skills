# TsgcAMQP1ReceiverLink

kind: class
unit: sgcAMQP1_Session

## Properties

| Delphi | Type |
| --- | --- |
| `IsCBSLink: Boolean` | `Boolean` |
| `MaxMessageSize: Int64` | `Int64` |
| `MessageSizeExceeded: Boolean (read-only)` | `Boolean` |
| `Available: TsgcSerialNumberArithmetic` | [TsgcSerialNumberArithmetic](./TsgcSerialNumberArithmetic.md) |
| `CreditConsumed: TsgcSerialNumberArithmetic` | [TsgcSerialNumberArithmetic](./TsgcSerialNumberArithmetic.md) |
| `CreditLimit: Cardinal` | `Cardinal` |
| `RcvSettleMode: TsgcAMQP1ReceiverSettleMode` | [TsgcAMQP1ReceiverSettleMode](./TsgcAMQP1ReceiverSettleMode.md) |
| `ReadMode: TsgcAMQP1SessionReadMode` | [TsgcAMQP1SessionReadMode](./TsgcAMQP1SessionReadMode.md) |
| `ReplyTo: string` | `string` |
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
procedure AddDelivery(const aDelivery: TsgcAMQP1Delivery);
function RemoveDelivery(const aDelivery: TsgcAMQP1Delivery): Boolean;
procedure CloseLink(const aError: TsgcAMQP1RecordError);
procedure CloseLink(const aError: string);
procedure CloseLink;
```

