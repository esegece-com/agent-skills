# TsgcRichTable

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `TsgcRichAlign Alignment { get; set; }` | `TsgcRichAlign` |
| `TsgcRichTableBorders Borders { get; set; }` | [TsgcRichTableBorders](TsgcRichTableBorders.md) |
| `int ColCount { get; }` | `int` |
| `TsgcRichDocument Document { get; }` | [TsgcRichDocument](TsgcRichDocument.md) |
| `double Indent { get; set; }` | `double` |
| `int Index { get; }` | `int` |
| `TsgcRichBlockKind Kind { get; }` | `TsgcRichBlockKind` |
| `TsgcRichBlockContainer Parent { get; }` | [TsgcRichBlockContainer](TsgcRichBlockContainer.md) |
| `int RowCount { get; }` | `int` |
| `string Style { get; set; }` | `string` |
| `int Version { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void CellOrigin(int aRow, int aCol, out int aOriginRow, out int aOriginCol)` | `void` |
| `TsgcRichBlock Clone()` | [TsgcRichBlock](TsgcRichBlock.md) |
| `void DeleteColumn(int aIndex)` | `void` |
| `void DeleteRow(int aIndex)` | `void` |
| `int Depth()` | `int` |
| `void Dispose()` | `void` |
| `void ExpandRect(ref int aRow1, ref int aCol1, ref int aRow2, ref int aCol2)` | `void` |
| `TsgcRichTableCell GetCell(int aRow, int aCol)` | `TsgcRichTableCell` |
| `TsgcRichTableColumn GetColumn(int aIndex)` | `TsgcRichTableColumn` |
| `TsgcRichTableRow GetRow(int aIndex)` | `TsgcRichTableRow` |
| `void InsertColumn(int aIndex)` | `void` |
| `TsgcRichTableRow InsertRow(int aIndex)` | `TsgcRichTableRow` |
| `void MergeCells(int aRow1, int aCol1, int aRow2, int aCol2)` | `void` |
| `TsgcRichTableCell OriginCell(int aRow, int aCol)` | `TsgcRichTableCell` |
| `TsgcRichTableCell ParentCell()` | `TsgcRichTableCell` |
| `TsgcRichTable ParentTable()` | [TsgcRichTable](TsgcRichTable.md) |
| `int[] Path()` | `int[]` |
| `void SetColumn(int aIndex, TsgcRichTableColumn aValue)` | `void` |
| `void SplitCell(int aRow, int aCol)` | `void` |
| `void Touch()` | `void` |

