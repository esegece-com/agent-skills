# TsgcAMQPFramePayloadType_Method

kind: class
unit: sgcAMQP_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `ClassId: TsgcAMQPClass (read-only)` | `TsgcAMQPClass` |
| `MethodId: TsgcAMQPMethod (read-only)` | `TsgcAMQPMethod` |
| `Payload: TsgcAMQPFramePayload_Method` | `TsgcAMQPFramePayload_Method` |

## Methods

```pascal
procedure DoRead(const aBytes: TBytes);
function DoWrite: TBytes;
procedure Read(const aBytes: TBytes);
function Write: TBytes;
```

