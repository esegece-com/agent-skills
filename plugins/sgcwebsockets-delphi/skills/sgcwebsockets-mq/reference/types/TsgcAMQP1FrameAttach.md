# TsgcAMQP1FrameAttach

kind: class
unit: sgcAMQP1_Frames

## Properties

| Delphi | Type |
| --- | --- |
| `Name: string` | `string` |
| `Handle: Cardinal` | `Cardinal` |
| `Role: Boolean` | `Boolean` |
| `SndSettleMode: TsgcAMQP1SenderSettleMode` | [TsgcAMQP1SenderSettleMode](./TsgcAMQP1SenderSettleMode.md) |
| `RcvSettleMode: TsgcAMQP1ReceiverSettleMode` | [TsgcAMQP1ReceiverSettleMode](./TsgcAMQP1ReceiverSettleMode.md) |
| `Source: TsgcAMQP1FrameSource` | [TsgcAMQP1FrameSource](./TsgcAMQP1FrameSource.md) |
| `Target: TsgcAMQP1FrameTarget` | [TsgcAMQP1FrameTarget](./TsgcAMQP1FrameTarget.md) |
| `Unsettled: string` | `string` |
| `IncompleteUnsettled: Boolean` | `Boolean` |
| `InitialDeliveryCount: Cardinal` | `Cardinal` |
| `MaxMessageSize: UInt64` | `UInt64` |
| `OfferedCapabilities: string` | `string` |
| `DesiredCapabilities: string` | `string` |
| `Properties: string` | `string` |
| `AsJSON: string (read-only)` | `string` |
| `Count: Integer (read-only)` | `Integer` |
| `Fields: TsgcAMQP1DescribedListFields` | [TsgcAMQP1DescribedListFields](./TsgcAMQP1DescribedListFields.md) |
| `Size: Integer (read-only)` | `Integer` |
| `ByteArray: TsgcAMQP1ByteArray` | [TsgcAMQP1ByteArray](./TsgcAMQP1ByteArray.md) |
| `FormatCode: TsgcAMQP1DataType (read-only)` | [TsgcAMQP1DataType](./TsgcAMQP1DataType.md) |

## Methods

```pascal
class function DescriptorCode: TsgcAMQP1Descriptor;
procedure Read(const aBytes: TsgcAMQP1ByteArray);
function Write: TBytes;
```

