# TsgcCalcGraph

kind: class
unit: sgcUICore_Calc_Graph

## Properties

| Delphi | Type |
| --- | --- |
| `EvalCount: Int64 (read-only)` | `Int64` |
| `DynamicArrays: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnGetCell: TsgcCalcGraphGetCell` | `TsgcCalcGraphGetCell` |
| `OnResolveSheet: TsgcCalcGraphResolveSheet` | `TsgcCalcGraphResolveSheet` |
| `OnGetExtent: TsgcCalcGraphGetExtent` | `TsgcCalcGraphGetExtent` |
| `OnGetName: TsgcCalcGraphGetName` | `TsgcCalcGraphGetName` |
| `OnBuildSheet: TsgcCalcGraphBuildSheet` | `TsgcCalcGraphBuildSheet` |
| `OnCellCalculated: TsgcCalcGraphCellEvent` | `TsgcCalcGraphCellEvent` |
| `OnSpillApplied: TsgcCalcGraphCellEvent` | `TsgcCalcGraphCellEvent` |
| `OnIsText: TsgcCalcGraphCellCheck` | `TsgcCalcGraphCellCheck` |

## Methods

```pascal
procedure Invalidate;
procedure CellChanged(aSheet: TObject; aRow, aCol: Integer);
procedure AddFormula(aSheet: TObject; aRow, aCol: Integer; const aFormula: string);
procedure AddSheet(aSheet: TObject);
procedure RemoveSheet(aSheet: TObject);
procedure Recalc;
function ValueRef(aSheet: TObject; aRow, aCol: Integer; const aFormula: string): PVariant;
function SpillValue(aSheet: TObject; aRow, aCol: Integer; out aValue: Variant): Boolean;
function SpillAnchor(aSheet: TObject; aRow, aCol: Integer; out aAnchorRow, aAnchorCol: Integer): Boolean;
function HasSpills: Boolean;
function Count: Integer;
```

