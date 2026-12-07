# TsgcAIChatHistory

kind: class
unit: sgcAI_Chat

## Properties

| Delphi | Type |
| --- | --- |
| `Messages[aIndex: Integer]: TsgcAIChatMessage (read-only)` | [TsgcAIChatMessage](./TsgcAIChatMessage.md) |
| `MaxMessages: Integer` | `Integer` |

## Methods

```pascal
procedure AddMessage(aRole: TsgcAIChatRole; const aContent: string; const aImageBase64: string = ''; const aImageMediaType: string = '');
procedure Clear;
function Count: Integer;
```

