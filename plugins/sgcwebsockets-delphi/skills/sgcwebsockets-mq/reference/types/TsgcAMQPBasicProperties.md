# TsgcAMQPBasicProperties

kind: class
unit: sgcAMQP_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `ContentType: string` | `string` |
| `ContentEncoding: string` | `string` |
| `Headers: string` | `string` |
| `DeliveryMode: TsgcAMQPMessageDeliveryMode` | [TsgcAMQPMessageDeliveryMode](./TsgcAMQPMessageDeliveryMode.md) |
| `Priority: UInt8` | `UInt8` |
| `CorrelationId: string` | `string` |
| `ReplyTo: string` | `string` |
| `Expiration: string` | `string` |
| `MessageId: string` | `string` |
| `TimeStamp: UInt64` | `UInt64` |
| `_Type: string` | `string` |
| `UserId: string` | `string` |
| `AppId: string` | `string` |
| `Reserved: string` | `string` |

## Methods

```pascal
procedure Read(const aBytes: TBytes; aOffset: Integer = 0);
function Write: TBytes;
```

