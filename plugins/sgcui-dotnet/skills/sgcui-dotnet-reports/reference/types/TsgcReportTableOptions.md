# TsgcReportTableOptions

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `TsgcReportTableColumns Columns { get; set; }` | [TsgcReportTableColumns](TsgcReportTableColumns.md) |
| `string DataSourceName { get; set; }` | `string` |
| `bool RepeatHeaderRows { get; set; }` | `bool` |
| `TsgcReportTableRows Rows { get; set; }` | [TsgcReportTableRows](TsgcReportTableRows.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object aSource)` | `void` |
| `TsgcReportTableCell Cell(int aRow, int aColumn)` | [TsgcReportTableCell](TsgcReportTableCell.md) |
| `int ColumnCount()` | `int` |
| `void DeleteColumn(int aIndex)` | `void` |
| `void DeleteRow(int aIndex)` | `void` |
| `bool FindSpan(int aRow, int aColumn, out int aOwnerRow, out int aOwnerColumn, out int aRowSpan, out int aColSpan)` | `bool` |
| `void InsertColumn(int aIndex)` | `void` |
| `void InsertRow(int aIndex)` | `void` |
| `bool MergeCells(int aRow, int aColumn, int aRowSpan, int aColSpan)` | `bool` |
| `void SetSize(int aRowCount, int aColumnCount)` | `void` |
| `bool SplitCell(int aRow, int aColumn)` | `bool` |

