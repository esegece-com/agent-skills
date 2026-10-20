# TsgcRichTable

kind: class
unit: sgcRichEdit_Model

## Properties

| Delphi | Type |
| --- | --- |
| `RowCount: Integer (read-only)` | `Integer` |
| `ColCount: Integer (read-only)` | `Integer` |
| `Rows[aIndex: Integer]: TsgcRichTableRow (read-only)` | [TsgcRichTableRow](./TsgcRichTableRow.md) |
| `Cells[aRow, aCol: Integer]: TsgcRichTableCell (read-only)` | [TsgcRichTableCell](./TsgcRichTableCell.md) |
| `Columns[aIndex: Integer]: TsgcRichTableColumn` | [TsgcRichTableColumn](./TsgcRichTableColumn.md) |
| `Borders: TsgcRichTableBorders` | [TsgcRichTableBorders](./TsgcRichTableBorders.md) |
| `Alignment: TsgcRichAlign` | [TsgcRichAlign](./TsgcRichAlign.md) |
| `Indent: Double` | `Double` |
| `Style: TsgcRichString` | `TsgcRichString` |
| `Document: TsgcRichDocument (read-only)` | [TsgcRichDocument](./TsgcRichDocument.md) |
| `Parent: TsgcRichBlockContainer (read-only)` | [TsgcRichBlockContainer](./TsgcRichBlockContainer.md) |
| `Index: Integer (read-only)` | `Integer` |
| `Kind: TsgcRichBlockKind (read-only)` | [TsgcRichBlockKind](./TsgcRichBlockKind.md) |
| `Version: Integer (read-only)` | `Integer` |

## Methods

```pascal
function Clone: TsgcRichBlock;
function InsertRow(aIndex: Integer): TsgcRichTableRow;
procedure DeleteRow(aIndex: Integer);
procedure InsertColumn(aIndex: Integer);
procedure DeleteColumn(aIndex: Integer);
procedure MergeCells(aRow1, aCol1, aRow2, aCol2: Integer);
procedure SplitCell(aRow, aCol: Integer);
procedure CellOrigin(aRow, aCol: Integer; out aOriginRow, aOriginCol: Integer);
function OriginCell(aRow, aCol: Integer): TsgcRichTableCell;
procedure ExpandRect(var aRow1, aCol1, aRow2, aCol2: Integer);
procedure Touch;
function Path: TsgcRichPath;
function ParentCell: TsgcRichTableCell;
function ParentTable: TsgcRichTable;
function Depth: Integer;
```

