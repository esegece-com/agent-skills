# TsgcCalcGraph

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `bool DynamicArrays { get; set; }` | `bool` |
| `long EvalCount { get; }` | `long` |
| `bool HasSpills { get; }` | `bool` |
| `TsgcCalcGraphBuildSheet OnBuildSheet { get; set; }` | `TsgcCalcGraphBuildSheet` |
| `TsgcCalcGraphCellEvent OnCellCalculated { get; set; }` | `TsgcCalcGraphCellEvent` |
| `TsgcCalcGraphGetCell OnGetCell { get; set; }` | `TsgcCalcGraphGetCell` |
| `TsgcCalcGraphGetExtent OnGetExtent { get; set; }` | `TsgcCalcGraphGetExtent` |
| `TsgcCalcGraphGetName OnGetName { get; set; }` | `TsgcCalcGraphGetName` |
| `TsgcCalcGraphCellCheck OnIsText { get; set; }` | `TsgcCalcGraphCellCheck` |
| `TsgcCalcGraphResolveSheet OnResolveSheet { get; set; }` | `TsgcCalcGraphResolveSheet` |
| `TsgcCalcGraphCellEvent OnSpillApplied { get; set; }` | `TsgcCalcGraphCellEvent` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddFormula(object aSheet, int aRow, int aCol, string aFormula)` | `void` |
| `void AddSheet(object aSheet)` | `void` |
| `void CellChanged(object aSheet, int aRow, int aCol)` | `void` |
| `void Invalidate()` | `void` |
| `void Recalc()` | `void` |
| `void RemoveSheet(object aSheet)` | `void` |
| `bool SpillAnchor(object aSheet, int aRow, int aCol, out int aAnchorRow, out int aAnchorCol)` | `bool` |
| `bool SpillValue(object aSheet, int aRow, int aCol, out object aValue)` | `bool` |
| `TsgcCalcGraphCell ValueRef(object aSheet, int aRow, int aCol, string aFormula)` | `TsgcCalcGraphCell` |

