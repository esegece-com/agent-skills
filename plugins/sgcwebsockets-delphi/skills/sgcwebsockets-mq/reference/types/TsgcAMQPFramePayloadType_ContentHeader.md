# TsgcAMQPFramePayloadType_ContentHeader

kind: class
unit: sgcAMQP_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `ClassId: TsgcAMQPClass` | `TsgcAMQPClass` |
| `Weight: UInt16` | `UInt16` |
| `BodySize: UInt64` | `UInt64` |
| `Header: TsgcAMQPBasicProperties` | `TsgcAMQPBasicProperties` |

## Methods

```pascal
procedure DoRead(const aBytes: TBytes);
function DoWrite: TBytes;
procedure Read(const aBytes: TBytes);
function Write: TBytes;
```

