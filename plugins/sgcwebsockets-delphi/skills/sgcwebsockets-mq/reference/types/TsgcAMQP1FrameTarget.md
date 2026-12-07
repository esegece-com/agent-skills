# TsgcAMQP1FrameTarget

kind: class
unit: sgcAMQP1_Frames

## Properties

| Delphi | Type |
| --- | --- |
| `Address: string` | `string` |
| `Durable: Cardinal` | `Cardinal` |
| `ExpiryPolicy: string` | `string` |
| `Timeout: Cardinal` | `Cardinal` |
| `_Dynamic: Boolean` | `Boolean` |
| `DynamicNodeProperties: string` | `string` |
| `Capabilities: string` | `string` |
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

