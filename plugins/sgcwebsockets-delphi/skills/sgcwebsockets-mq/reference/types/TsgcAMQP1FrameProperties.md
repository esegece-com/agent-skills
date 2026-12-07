# TsgcAMQP1FrameProperties

kind: class
unit: sgcAMQP1_Frames

## Properties

| Delphi | Type |
| --- | --- |
| `MessageId: string` | `string` |
| `UserId: TBytes` | `TBytes` |
| `_To: string` | `string` |
| `Subject: string` | `string` |
| `ReplyTo: string` | `string` |
| `CorrelationId: string` | `string` |
| `ContentType: string` | `string` |
| `ContentEncoding: string` | `string` |
| `AbsoluteExpiryTime: TDateTime` | `TDateTime` |
| `CreationTime: TDateTime` | `TDateTime` |
| `GroupId: string` | `string` |
| `GroupSequence: Cardinal` | `Cardinal` |
| `ReplyToGroupId: string` | `string` |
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

