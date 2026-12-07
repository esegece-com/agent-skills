# TsgcAMQP1FrameDisposition

kind: class
unit: sgcAMQP1_Frames

## Properties

| Delphi | Type |
| --- | --- |
| `FreeState: Boolean` | `Boolean` |
| `Role: Boolean` | `Boolean` |
| `First: Cardinal` | `Cardinal` |
| `Last: Cardinal` | `Cardinal` |
| `Settled: Boolean` | `Boolean` |
| `State: TsgcAMQP1DeliveryState` | [TsgcAMQP1DeliveryState](./TsgcAMQP1DeliveryState.md) |
| `Batchable: Boolean` | `Boolean` |
| `LastAssigned: Boolean` | `Boolean` |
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

