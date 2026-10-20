# TsgcPivotAIDataItems

kind: class
unit: sgcPivotGrid_AI

## Properties

| Delphi | Type |
| --- | --- |
| `Items[aIndex: Integer]: TsgcPivotAIDataItem (read-only)` | `TsgcPivotAIDataItem` |
| `Count: Integer (read-only)` | `Integer` |

## Methods

```pascal
function Add(const aFieldName: string; aAggregation: TsgcPivotAggregation = pvfSum): TsgcPivotAIDataItem;
procedure Clear;
procedure Delete(aIndex: Integer);
procedure Assign(aSource: TsgcPivotAIItems);
function IndexOf(const aFieldName: string): Integer;
```

