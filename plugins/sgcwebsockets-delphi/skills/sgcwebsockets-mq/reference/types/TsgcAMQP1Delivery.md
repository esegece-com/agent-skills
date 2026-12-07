# TsgcAMQP1Delivery

kind: class
unit: sgcAMQP1_Message

## Properties

| Delphi | Type |
| --- | --- |
| `BytesTransfered: Integer` | `Integer` |
| `Name: string` | `string` |
| `_Message: TsgcAMQP1Message (read-only)` | [TsgcAMQP1Message](./TsgcAMQP1Message.md) |
| `Buffer: TBytes` | `TBytes` |
| `DeliveryId: Cardinal` | `Cardinal` |
| `DeliveryTag: TBytes` | `TBytes` |
| `Settled: Boolean` | `Boolean` |
| `State: TsgcAMQP1DeliveryState` | [TsgcAMQP1DeliveryState](./TsgcAMQP1DeliveryState.md) |
| `Batchable: Boolean` | `Boolean` |
| `Handle: Cardinal` | `Cardinal` |
| `Link: TObject` | `TObject` |
| `MessageFormat: Cardinal` | `Cardinal` |
| `MessageId: string` | `string` |
| `SndSettleMode: TsgcAMQP1SenderSettleMode` | [TsgcAMQP1SenderSettleMode](./TsgcAMQP1SenderSettleMode.md) |
| `ID: String` | `String` |
| `Order: Int64` | `Int64` |

## Methods

```pascal
procedure SetMessage(const aMessage: TsgcAMQP1Message);
procedure SetMessageAndFreeOnDestroy(const aMessage: TsgcAMQP1Message);
```

