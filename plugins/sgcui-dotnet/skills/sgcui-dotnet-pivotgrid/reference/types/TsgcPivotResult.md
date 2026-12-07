# TsgcPivotResult

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

## Properties

| Property | Type |
| --- | --- |
| `string EmptyText { get; set; }` | `string` |
| `bool Finished { get; }` | `bool` |
| `int Version { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `int AddCell(int aRowNode, int aColNode)` | `int` |
| `void AddItem(TsgcPivotAxisKind aAxis, TsgcPivotItem aItem)` | `void` |
| `int AddNode(TsgcPivotAxisKind aAxis, int aParent, int aLevel, string aLabel)` | `int` |
| `int AncestorAt(TsgcPivotAxisKind aAxis, int aItem, int aLevel)` | `int` |
| `int CellColNode(int aCell)` | `int` |
| `int CellCount()` | `int` |
| `int CellRowNode(int aCell)` | `int` |
| `string CellText(int aRowItem, int aDataCol)` | `string` |
| `bool CellValue(int aRowItem, int aDataCol, out double aValue)` | `bool` |
| `TsgcPivotResult Clone()` | [TsgcPivotResult](TsgcPivotResult.md) |
| `int DataColCount()` | `int` |
| `string DisplayFormat(int aMeasure)` | `string` |
| `int FindCell(int aRowNode, int aColNode)` | `int` |
| `void Finish()` | `void` |
| `TsgcPivotItem Item(TsgcPivotAxisKind aAxis, int aIndex)` | `TsgcPivotItem` |
| `int ItemCount(TsgcPivotAxisKind aAxis)` | `int` |
| `string LevelCaption(TsgcPivotAxisKind aAxis, int aLevel)` | `string` |
| `int LevelCount(TsgcPivotAxisKind aAxis)` | `int` |
| `string MeasureCaption(int aMeasure)` | `string` |
| `int MeasureCount()` | `int` |
| `string MeasureFormat(int aMeasure)` | `string` |
| `bool MeasureRange(int aMeasure, out double aMin, out double aMax)` | `bool` |
| `double[] MeasureValues(int aMeasure)` | `double[]` |
| `int NodeCount(TsgcPivotAxisKind aAxis)` | `int` |
| `string NodeLabel(TsgcPivotAxisKind aAxis, int aNode)` | `string` |
| `int NodeLevel(TsgcPivotAxisKind aAxis, int aNode)` | `int` |
| `int NodeParent(TsgcPivotAxisKind aAxis, int aNode)` | `int` |
| `string NodePath(TsgcPivotAxisKind aAxis, int aNode, string aSeparator)` | `string` |
| `bool RawValue(int aRowItem, int aDataCol, out double aValue)` | `bool` |
| `int RunEnd(TsgcPivotAxisKind aAxis, int aLevel, int aItem)` | `int` |
| `int RunStart(TsgcPivotAxisKind aAxis, int aLevel, int aItem)` | `int` |
| `void SetDisplayLayer(int aMeasure, double[] aValues, string aFormat)` | `void` |
| `void SetLevels(TsgcPivotAxisKind aAxis, string[] aCaptions)` | `void` |
| `void SetMeasures(string[] aCaptions, string[] aFormats)` | `void` |
| `void SetValue(int aCell, int aMeasure, double aValue)` | `void` |
| `double ValueOf(int aCell, int aMeasure)` | `double` |

