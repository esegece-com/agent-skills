# TsgcPivotAIFilterItems

kind: class
unit: sgcPivotGrid_AI

## Properties

| Delphi | Type |
| --- | --- |
| `Items[aIndex: Integer]: TsgcPivotAIFilterItem (read-only)` | `TsgcPivotAIFilterItem` |
| `Count: Integer (read-only)` | `Integer` |

## Methods

```pascal
function Add(const aFieldName: string; aKind: TsgcPivotAIFilterKind) : TsgcPivotAIFilterItem;
procedure Clear;
procedure Delete(aIndex: Integer);
procedure Assign(aSource: TsgcPivotAIItems);
function IndexOf(const aFieldName: string): Integer;
```

