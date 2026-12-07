# TsgcAMQP1DescribedList

kind: class
unit: sgcAMQP1_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `AsJSON: string (read-only)` | `string` |
| `Count: Integer (read-only)` | `Integer` |
| `Fields: TsgcAMQP1DescribedListFields` | [TsgcAMQP1DescribedListFields](./TsgcAMQP1DescribedListFields.md) |
| `Size: Integer (read-only)` | `Integer` |
| `ByteArray: TsgcAMQP1ByteArray` | [TsgcAMQP1ByteArray](./TsgcAMQP1ByteArray.md) |
| `FormatCode: TsgcAMQP1DataType (read-only)` | [TsgcAMQP1DataType](./TsgcAMQP1DataType.md) |

## Methods

```pascal
procedure Read(const aBytes: TsgcAMQP1ByteArray);
function Write: TBytes;
class function DescriptorCode: TsgcAMQP1Descriptor;
```

