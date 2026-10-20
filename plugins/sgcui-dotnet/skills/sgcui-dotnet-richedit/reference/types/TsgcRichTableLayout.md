# TsgcRichTableLayout

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `TsgcRichTableBorders Borders { get; }` | [TsgcRichTableBorders](TsgcRichTableBorders.md) |
| `int CellCount { get; }` | `int` |
| `int ColCount { get; }` | `int` |
| `int Depth { get; }` | `int` |
| `double Height { get; }` | `double` |
| `double Left { get; }` | `double` |
| `int RowCount { get; }` | `int` |
| `TsgcRichTable Table { get; }` | [TsgcRichTable](TsgcRichTable.md) |
| `double Width { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcRichCellLayout CellAt(int aRow, int aCol)` | `TsgcRichCellLayout` |
| `TsgcRichCellLayout CellAtPoint(double aX, double aY)` | `TsgcRichCellLayout` |
| `TsgcRichBorder CellBorder(TsgcRichCellLayout aCell, TsgcRichSide aSide)` | `TsgcRichBorder` |
| `TsgcRichCellLayout GetCell(int aIndex)` | `TsgcRichCellLayout` |
| `double GetColumnX(int aIndex)` | `double` |
| `double GetRowY(int aIndex)` | `double` |
| `bool IsCurrent(double aWidth)` | `bool` |
| `void Layout(TsgcRichTable aTable, double aWidth)` | `void` |

