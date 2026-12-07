# TsgcReportXLSXExport

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReportXLSXExport (unit sgcReports_Export_XLSX)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Export_XLSX

Exports prepared pages as one worksheet of an .xlsx workbook. Descends from `TsgcReportGridExport`, which turns the prepared pages into a grid (one row per band instance, or per printed row of a table item, columns merged from item positions within a tolerance) shared with TsgcReportCSVExport. The package is a ZIP with STORED entries (Content_Types, relationships, workbook, one sheet and styles) using inline strings, written without any external zip library.

### Hyperlinks and anchors

The cells of text items with a Hyperlink, and the table cells with a Hyperlink, get a cell hyperlink, to an external address or to the row of an anchor. See Hyperlinks and anchors.

### Table items

A table item gives one worksheet row per printed table row and one worksheet column per table column:

- The header rows are written once. The header rows that the report repeats at the top of the following pages are skipped.
- Merged cells (ColSpan and RowSpan) become merged ranges of the sheet, for example `A1:C1` or `A3:A4`. In a right to left report the ranges are mirrored with the rest of the sheet.
- An empty cell is written as an empty cell with its style, so every table column is a sheet column.
- A cell text that is a number is a numeric cell when DetectNumbers is True.
- The height of a row comes from its cells that do not span rows. A row whose cells all span more than one row gets the default row height. A row cut across two pages is one sheet row, with the heights of both parts added.
- Cell frames are not written, because the XLSX export writes no borders.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `double ColumnTolerance { get; set; }` | `double` | Left positions closer than this (points) are treated as the same column. |
| `char DecimalSeparator { get; set; }` | `char` | Not published (public). Used by DetectNumbers. |
| `bool DetectNumbers { get; set; }` | `bool` | Text cells that parse as a number are written as numeric cells. |
| `bool ExcludePageBands { get; set; }` | `bool` | Excludes page header, page footer, column header and column footer bands from the grid. |
| `DateTime FixedDateTime { get; set; }` | `DateTime` | Modification time stored in the ZIP entries; 0 (default) uses the current time. Set it for byte-identical output. |
| `HashSet<TsgcReportBandType> IncludeBandTypes { get; set; }` | `HashSet<TsgcReportBandType>` | Which band types contribute rows. |
| `Component Owner { get; }` | `Component` | |
| `int PageFrom { get; set; }` | `int` | 1-based page range; 0 means all pages. |
| `int PageTo { get; set; }` | `int` | 1-based page range; 0 means all pages. |
| `string SheetName { get; set; }` | `string` | Worksheet name. |
| `char ThousandSeparator { get; set; }` | `char` | Not published (public). Used by DetectNumbers. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcReportGrid BuildGrid(TsgcReportPreparedPages aPages)` | [TsgcReportGrid](../types/TsgcReportGrid.md) | Builds the intermediate grid; the caller owns the result. Each TsgcReportGridCell has ColSpan and RowSpan: RowSpan is the number of grid rows a merged table cell covers, and 1 for every other cell. |
| `bool ParseNumber(string aText, out double aValue)` | `bool` | |
| `void SaveToFile(TsgcReportPreparedPages aPages, string aFileName)` | `void` | Writes the workbook to a file. |
| `void SaveToStream(TsgcReportPreparedPages aPages, Stream aStream)` | `void` | Writes the workbook to a stream. |

