# TsgcReportTableOptions

kind: class
unit: sgcReports_Model

## Properties

| Delphi | Type |
| --- | --- |
| `DataSourceName: string` | `string` |
| `RepeatHeaderRows: Boolean` | `Boolean` |
| `Columns: TsgcReportTableColumns` | [TsgcReportTableColumns](./TsgcReportTableColumns.md) |
| `Rows: TsgcReportTableRows` | [TsgcReportTableRows](./TsgcReportTableRows.md) |

## Methods

```pascal
procedure Assign(aSource: TPersistent);
function ColumnCount: Integer;
function Cell(aRow, aColumn: Integer): TsgcReportTableCell;
function FindSpan(aRow, aColumn: Integer; out aOwnerRow, aOwnerColumn, aRowSpan, aColSpan: Integer): Boolean;
procedure SetSize(aRowCount, aColumnCount: Integer);
procedure InsertRow(aIndex: Integer);
procedure DeleteRow(aIndex: Integer);
procedure InsertColumn(aIndex: Integer);
procedure DeleteColumn(aIndex: Integer);
function MergeCells(aRow, aColumn, aRowSpan, aColSpan: Integer): Boolean;
function SplitCell(aRow, aColumn: Integer): Boolean;
```

