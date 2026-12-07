# TsgcAMQPFramePayload_Method_ChannelClose

kind: class
unit: sgcAMQP_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `ReplyCode: Word` | `Word` |
| `ReplyText: string` | `string` |
| `FailClassId: TsgcAMQPClass` | `TsgcAMQPClass` |
| `FailMethodId: TsgcAMQPMethod` | `TsgcAMQPMethod` |

## Methods

```pascal
procedure Read(const aBytes: TBytes);
function Write: TBytes;
```

