# TsgcPivotAIAxisItems

kind: class
unit: sgcPivotGrid_AI

## Properties

| Delphi | Type |
| --- | --- |
| `Items[aIndex: Integer]: TsgcPivotAIAxisItem (read-only)` | `TsgcPivotAIAxisItem` |
| `Count: Integer (read-only)` | `Integer` |

## Methods

```pascal
function Add(const aFieldName: string; aGrouping: TsgcPivotDateGrouping = pvdNone): TsgcPivotAIAxisItem;
procedure Clear;
procedure Delete(aIndex: Integer);
procedure Assign(aSource: TsgcPivotAIItems);
function IndexOf(const aFieldName: string): Integer;
```

