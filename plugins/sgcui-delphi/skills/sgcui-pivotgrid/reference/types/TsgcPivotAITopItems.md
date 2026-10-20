# TsgcPivotAITopItems

kind: class
unit: sgcPivotGrid_AI

## Properties

| Delphi | Type |
| --- | --- |
| `Items[aIndex: Integer]: TsgcPivotAITopItem (read-only)` | `TsgcPivotAITopItem` |
| `Count: Integer (read-only)` | `Integer` |

## Methods

```pascal
function Add(const aFieldName: string): TsgcPivotAITopItem;
procedure Clear;
procedure Delete(aIndex: Integer);
procedure Assign(aSource: TsgcPivotAIItems);
function IndexOf(const aFieldName: string): Integer;
```

