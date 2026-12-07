# TsgcReportCSVExport

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReportCSVExport (unit sgcReports_Export_CSV)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Export_CSV

Exports prepared pages as CSV text, using the same layout-based grid as TsgcReportXLSXExport (see `TsgcReportGridExport` properties on that page: ExcludePageBands, IncludeBandTypes, PageFrom, PageTo, DetectNumbers, ColumnTolerance).

### Table items

A table item gives one CSV line per printed table row and one field per table column:

- The header rows are written once. The header rows that the report repeats at the top of the following pages are skipped.
- An empty cell is an empty field, so every line of a table has a field for every table column, and an empty table row still gives a line.
- A merged cell writes its text in its first row and first column only. The other positions it covers are empty fields.
- A row cut across two pages is one line: the two parts of each cell are joined with a line break.
- The other items of the band, for example a title beside the table, keep forming a line of their own.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `double ColumnTolerance { get; set; }` | `double` | |
| `char DecimalSeparator { get; set; }` | `char` | |
| `char Delimiter { get; set; }` | `char` | Field delimiter. |
| `bool DetectNumbers { get; set; }` | `bool` | |
| `bool ExcludePageBands { get; set; }` | `bool` | |
| `HashSet<TsgcReportBandType> IncludeBandTypes { get; set; }` | `HashSet<TsgcReportBandType>` | |
| `string LineBreak { get; set; }` | `string` | Row separator. |
| `Component Owner { get; }` | `Component` | |
| `int PageFrom { get; set; }` | `int` | |
| `int PageTo { get; set; }` | `int` | |
| `char QuoteChar { get; set; }` | `char` | Quoting character; #0 disables quoting. |
| `char ThousandSeparator { get; set; }` | `char` | |
| `bool WriteBOM { get; set; }` | `bool` | Writes a UTF-8 byte order mark at the start of the file. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcReportGrid BuildGrid(TsgcReportPreparedPages aPages)` | [TsgcReportGrid](../types/TsgcReportGrid.md) | |
| `string GetCSV(TsgcReportPreparedPages aPages)` | `string` | Builds the CSV text in memory. |
| `bool ParseNumber(string aText, out double aValue)` | `bool` | |
| `void SaveToFile(TsgcReportPreparedPages aPages, string aFileName)` | `void` | Inherited from TsgcReportGridExport; writes the CSV to a file. |
| `void SaveToStream(TsgcReportPreparedPages aPages, Stream aStream)` | `void` | Writes the CSV to a stream. |

