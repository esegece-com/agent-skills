# TsgcAMQP1MessageDeliveryAnnotations

kind: class
unit: sgcAMQP1_Message

## Properties

| Delphi | Type |
| --- | --- |
| `JSONValue: string` | `string` |
| `ByteArray: TsgcAMQP1ByteArray` | `TsgcAMQP1ByteArray` |
| `FormatCode: TsgcAMQP1DataType (read-only)` | `TsgcAMQP1DataType` |

## Methods

```pascal
procedure Read(const aBytes: TsgcAMQP1ByteArray);
function Write: TBytes;
class function DescriptorCode: TsgcAMQP1Descriptor;
```

