# TsgcPivotAISortItems

kind: class
unit: sgcPivotGrid_AI

## Properties

| Delphi | Type |
| --- | --- |
| `Items[aIndex: Integer]: TsgcPivotAISortItem (read-only)` | `TsgcPivotAISortItem` |
| `Count: Integer (read-only)` | `Integer` |

## Methods

```pascal
function Add(const aFieldName: string): TsgcPivotAISortItem;
procedure Clear;
procedure Delete(aIndex: Integer);
procedure Assign(aSource: TsgcPivotAIItems);
function IndexOf(const aFieldName: string): Integer;
```

