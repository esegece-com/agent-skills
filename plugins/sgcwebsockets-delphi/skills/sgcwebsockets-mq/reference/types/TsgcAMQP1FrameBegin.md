# TsgcAMQP1FrameBegin

kind: class
unit: sgcAMQP1_Frames

## Properties

| Delphi | Type |
| --- | --- |
| `RemoteChannel: Word` | `Word` |
| `NextOutgoingId: Cardinal` | `Cardinal` |
| `IncomingWindow: Cardinal` | `Cardinal` |
| `OutgoingWindow: Cardinal` | `Cardinal` |
| `HandleMax: Cardinal` | `Cardinal` |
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

