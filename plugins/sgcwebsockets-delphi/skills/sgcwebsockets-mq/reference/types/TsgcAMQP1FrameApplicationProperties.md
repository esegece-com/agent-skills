# TsgcAMQP1FrameApplicationProperties

kind: class
unit: sgcAMQP1_Frames

## Properties

| Delphi | Type |
| --- | --- |
| `JSONValue: string` | `string` |
| `ByteArray: TsgcAMQP1ByteArray` | `TsgcAMQP1ByteArray` |
| `FormatCode: TsgcAMQP1DataType (read-only)` | `TsgcAMQP1DataType` |

## Methods

```pascal
class function DescriptorCode: TsgcAMQP1Descriptor;
procedure Read(const aBytes: TsgcAMQP1ByteArray);
function Write: TBytes;
```

