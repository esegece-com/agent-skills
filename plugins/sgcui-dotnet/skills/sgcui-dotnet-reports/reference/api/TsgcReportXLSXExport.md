# TsgcReportXLSXExport

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReportXLSXExport (unit sgcReports_Export_XLSX)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `double ColumnTolerance { get; set; }` | `double` |
| `char DecimalSeparator { get; set; }` | `char` |
| `bool DetectNumbers { get; set; }` | `bool` |
| `bool ExcludePageBands { get; set; }` | `bool` |
| `DateTime FixedDateTime { get; set; }` | `DateTime` |
| `HashSet<TsgcReportBandType> IncludeBandTypes { get; set; }` | `HashSet<TsgcReportBandType>` |
| `Component Owner { get; }` | `Component` |
| `int PageFrom { get; set; }` | `int` |
| `int PageTo { get; set; }` | `int` |
| `string SheetName { get; set; }` | `string` |
| `char ThousandSeparator { get; set; }` | `char` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcReportGrid BuildGrid(TsgcReportPreparedPages aPages)` | [TsgcReportGrid](../types/TsgcReportGrid.md) |
| `bool ParseNumber(string aText, out double aValue)` | `bool` |
| `void SaveToFile(TsgcReportPreparedPages aPages, string aFileName)` | `void` |
| `void SaveToStream(TsgcReportPreparedPages aPages, Stream aStream)` | `void` |

