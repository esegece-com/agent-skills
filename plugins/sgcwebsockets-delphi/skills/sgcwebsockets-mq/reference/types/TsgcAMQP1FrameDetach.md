# TsgcAMQP1FrameDetach

kind: class
unit: sgcAMQP1_Frames

## Properties

| Delphi | Type |
| --- | --- |
| `Closed: Boolean` | `Boolean` |
| `Handle: Cardinal` | `Cardinal` |
| `Error: TsgcAMQP1FrameError` | [TsgcAMQP1FrameError](./TsgcAMQP1FrameError.md) |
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

