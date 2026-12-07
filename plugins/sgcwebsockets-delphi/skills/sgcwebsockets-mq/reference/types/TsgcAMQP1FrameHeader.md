# TsgcAMQP1FrameHeader

kind: class
unit: sgcAMQP1_Frames

## Properties

| Delphi | Type |
| --- | --- |
| `Durable: Boolean` | `Boolean` |
| `Priority: Byte` | `Byte` |
| `TTL: Cardinal` | `Cardinal` |
| `FirstAcquirer: Boolean` | `Boolean` |
| `DeliveryCount: Cardinal` | `Cardinal` |
| `AsJSON: string (read-only)` | `string` |
| `Count: Integer (read-only)` | `Integer` |
| `Fields: TsgcAMQP1DescribedListFields` | `TsgcAMQP1DescribedListFields` |
| `Size: Integer (read-only)` | `Integer` |
| `ByteArray: TsgcAMQP1ByteArray` | `TsgcAMQP1ByteArray` |
| `FormatCode: TsgcAMQP1DataType (read-only)` | `TsgcAMQP1DataType` |

## Methods

```pascal
class function DescriptorCode: TsgcAMQP1Descriptor;
procedure Read(const aBytes: TsgcAMQP1ByteArray);
function Write: TBytes;
```

