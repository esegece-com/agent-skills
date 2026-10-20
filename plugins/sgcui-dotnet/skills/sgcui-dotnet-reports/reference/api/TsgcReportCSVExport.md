# TsgcReportCSVExport

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReportCSVExport (unit sgcReports_Export_CSV)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `double ColumnTolerance { get; set; }` | `double` |
| `char DecimalSeparator { get; set; }` | `char` |
| `char Delimiter { get; set; }` | `char` |
| `bool DetectNumbers { get; set; }` | `bool` |
| `bool ExcludePageBands { get; set; }` | `bool` |
| `HashSet<TsgcReportBandType> IncludeBandTypes { get; set; }` | `HashSet<TsgcReportBandType>` |
| `string LineBreak { get; set; }` | `string` |
| `Component Owner { get; }` | `Component` |
| `int PageFrom { get; set; }` | `int` |
| `int PageTo { get; set; }` | `int` |
| `char QuoteChar { get; set; }` | `char` |
| `char ThousandSeparator { get; set; }` | `char` |
| `bool WriteBOM { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcReportGrid BuildGrid(TsgcReportPreparedPages aPages)` | [TsgcReportGrid](../types/TsgcReportGrid.md) |
| `string GetCSV(TsgcReportPreparedPages aPages)` | `string` |
| `bool ParseNumber(string aText, out double aValue)` | `bool` |
| `void SaveToFile(TsgcReportPreparedPages aPages, string aFileName)` | `void` |
| `void SaveToStream(TsgcReportPreparedPages aPages, Stream aStream)` | `void` |

