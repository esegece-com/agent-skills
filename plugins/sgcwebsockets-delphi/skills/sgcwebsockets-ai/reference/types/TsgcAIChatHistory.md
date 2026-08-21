# TsgcAIChatHistory

kind: class
unit: sgcAI_Chat

## Properties

| Delphi | Type |
| --- | --- |
| `Messages[aIndex[aIndex: Integer]: TsgcAIChatMessage (read-only)` | [TsgcAIChatMessage](./TsgcAIChatMessage.md) |
| `MaxMessages: Integer` | `Integer` |

## Methods

```pascal
procedure AddMessage(aRole: TsgcAIChatRole; const aContent: string);
procedure Clear;
function Count: Integer;
```

