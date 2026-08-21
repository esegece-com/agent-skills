# TsgcAMQP1Message

kind: class
unit: sgcAMQP1_Message

## Properties

| Delphi | Type |
| --- | --- |
| `Format: Cardinal` | `Cardinal` |
| `Delivery: TsgcAMQP1Delivery` | [TsgcAMQP1Delivery](./TsgcAMQP1Delivery.md) |
| `MessageId: string` | `string` |
| `Header: TsgcAMQP1FrameHeader` | [TsgcAMQP1FrameHeader](./TsgcAMQP1FrameHeader.md) |
| `DeliveryAnnotations: TsgcAMQP1MessageDeliveryAnnotations` | [TsgcAMQP1MessageDeliveryAnnotations](./TsgcAMQP1MessageDeliveryAnnotations.md) |
| `MessageAnnotations: TsgcAMQP1MessageAnnotations` | [TsgcAMQP1MessageAnnotations](./TsgcAMQP1MessageAnnotations.md) |
| `Properties: TsgcAMQP1FrameProperties` | [TsgcAMQP1FrameProperties](./TsgcAMQP1FrameProperties.md) |
| `ApplicationProperties: TsgcAMQP1FrameApplicationProperties` | [TsgcAMQP1FrameApplicationProperties](./TsgcAMQP1FrameApplicationProperties.md) |
| `ApplicationData: TsgcAMQP1MessageApplicationData` | [TsgcAMQP1MessageApplicationData](./TsgcAMQP1MessageApplicationData.md) |
| `Footer: TsgcAMQP1MessageFooter` | [TsgcAMQP1MessageFooter](./TsgcAMQP1MessageFooter.md) |

## Methods

```pascal
procedure Read(const aBytes: TBytes);
function Write: TBytes;
```

