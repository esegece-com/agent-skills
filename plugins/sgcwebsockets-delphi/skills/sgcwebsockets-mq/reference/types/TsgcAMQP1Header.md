# TsgcAMQP1Header

kind: class
unit: sgcAMQP1_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Size: Integer` | `Integer` |
| `Doff: Integer` | `Integer` |
| `FrameType: TsgcAMQP1FrameType` | `TsgcAMQP1FrameType` |
| `Channel: Word` | `Word` |

## Methods

```pascal
procedure Clear;
procedure Read(const aBytes: TsgcAMQP1ByteArray);
function Write: TBytes;
```

