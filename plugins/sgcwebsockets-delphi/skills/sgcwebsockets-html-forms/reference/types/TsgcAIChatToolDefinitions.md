# TsgcAIChatToolDefinitions

kind: class
unit: sgcAI_Chat

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Items[aIndex: Integer]: TsgcAIChatToolDefinition (read-only)` | [TsgcAIChatToolDefinition](./TsgcAIChatToolDefinition.md) |

## Methods

```pascal
function Add(const aName, aDescription, aInputSchema: string) : TsgcAIChatToolDefinition;
procedure Clear;
function IndexOf(const aName: string): Integer;
```

