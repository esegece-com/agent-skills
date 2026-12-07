# TsgcHTMLAIQueryState

kind: class
unit: sgcHTML_Component_Grid

## Properties

| Delphi | Type |
| --- | --- |
| `Query: string` | `string` |
| `GridOps: TsgcHTMLGridOps (read-only)` | [TsgcHTMLGridOps](./TsgcHTMLGridOps.md) |
| `PivotOps: TsgcHTMLPivotOps (read-only)` | [TsgcHTMLPivotOps](./TsgcHTMLPivotOps.md) |

## Methods

```pascal
procedure Clear;
function IsEmpty: Boolean;
procedure Assign(aSource: TsgcHTMLAIQueryState);
function ToJSON: string;
function FromJSON(const aJSON: string; aColumns: TsgcHTMLAIColumns) : Boolean;
function ChipText: string;
```

