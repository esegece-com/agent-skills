# TsgcHTMLPivotOps

kind: class
unit: sgcHTML_AI

## Properties

| Delphi | Type |
| --- | --- |
| `Rows: TStringList (read-only)` | `TStringList` |
| `Columns: TStringList (read-only)` | `TStringList` |
| `Measure: string` | `string` |
| `Aggregate: TsgcHTMLAIAggregate` | [TsgcHTMLAIAggregate](./TsgcHTMLAIAggregate.md) |
| `Explanation: string` | `string` |

## Methods

```pascal
procedure Clear;
function IsEmpty: Boolean;
procedure Assign(aSource: TsgcHTMLPivotOps);
function ToJSON: string;
function FromJSON(const aJSON: string; aColumns: TsgcHTMLAIColumns = nil): Boolean;
function ToText: string;
```

