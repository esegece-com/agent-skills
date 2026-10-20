# TsgcRichTableLayout

kind: class
unit: sgcRichEdit_Layout

## Properties

| Delphi | Type |
| --- | --- |
| `Table: TsgcRichTable (read-only)` | [TsgcRichTable](./TsgcRichTable.md) |
| `Depth: Integer (read-only)` | `Integer` |
| `Left: Double (read-only)` | `Double` |
| `Width: Double (read-only)` | `Double` |
| `Height: Double (read-only)` | `Double` |
| `Borders: TsgcRichTableBorders (read-only)` | [TsgcRichTableBorders](./TsgcRichTableBorders.md) |
| `RowCount: Integer (read-only)` | `Integer` |
| `ColCount: Integer (read-only)` | `Integer` |
| `ColumnX[aIndex: Integer]: Double (read-only)` | `Double` |
| `RowY[aIndex: Integer]: Double (read-only)` | `Double` |
| `CellCount: Integer (read-only)` | `Integer` |
| `Cells[aIndex: Integer]: TsgcRichCellLayout (read-only)` | [TsgcRichCellLayout](./TsgcRichCellLayout.md) |

## Methods

```pascal
procedure Layout(aTable: TsgcRichTable; aWidth: Double);
function IsCurrent(aWidth: Double): Boolean;
function CellBorder(aCell: TsgcRichCellLayout; aSide: TsgcRichSide) : TsgcRichBorder;
function CellAt(aRow, aCol: Integer): TsgcRichCellLayout;
function CellAtPoint(aX, aY: Double): TsgcRichCellLayout;
```

