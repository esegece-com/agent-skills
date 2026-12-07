# TsgcReportXLSXExport

unit: sgcReports_Export_XLSX

Add `sgcReports_Export_XLSX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

### Example

```pascal
xlsxExport.SheetName := 'Sales';
xlsxExport.SaveToFile(oPages, 'sales.xlsx');
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `SheetName: string` | `string` | `__property UnicodeString SheetName;` | Worksheet name. |
| `FixedDateTime: TDateTime` | `TDateTime` | `__property System::TDateTime FixedDateTime;` | Modification time stored in the ZIP entries; 0 (default) uses the current time. Set it for byte-identical output. |
| `DecimalSeparator: Char` | `Char` | `__property wchar_t DecimalSeparator;` | Not published (public). Used by DetectNumbers. |
| `ThousandSeparator: Char` | `Char` | `__property wchar_t ThousandSeparator;` | Not published (public). Used by DetectNumbers. |
| `ExcludePageBands: Boolean` | `Boolean` | `__property bool ExcludePageBands;` | Excludes page header, page footer, column header and column footer bands from the grid. |
| `IncludeBandTypes: TsgcReportBandTypes` | `TsgcReportBandTypes` | `__property TsgcReportBandTypes IncludeBandTypes;` | Which band types contribute rows. |
| `PageFrom: Integer` | `Integer` | `__property int PageFrom;` | 1-based page range; 0 means all pages. |
| `PageTo: Integer` | `Integer` | `__property int PageTo;` | 1-based page range; 0 means all pages. |
| `DetectNumbers: Boolean` | `Boolean` | `__property bool DetectNumbers;` | Text cells that parse as a number are written as numeric cells. |
| `ColumnTolerance: Double` | `Double` | `__property double ColumnTolerance;` | Left positions closer than this (points) are treated as the same column. |

## Methods

Delphi

```pascal
procedure SaveToStream(aPages: TsgcReportPreparedPages; aStream: TStream);
function BuildGrid(aPages: TsgcReportPreparedPages): TsgcReportGrid;
function ParseNumber(const aText: string; out aValue: Double): Boolean;
procedure SaveToFile(aPages: TsgcReportPreparedPages; const aFileName: string);
```

C++Builder

```cpp
void __fastcall SaveToStream(TsgcReportPreparedPages * aPages, TStream * aStream);
TsgcReportGrid * __fastcall BuildGrid(TsgcReportPreparedPages * aPages);
bool __fastcall ParseNumber(const UnicodeString aText, double &aValue);
void __fastcall SaveToFile(TsgcReportPreparedPages * aPages, const UnicodeString aFileName);
```

| Methods | Description |
| --- | --- |
| `SaveToStream` | Writes the workbook to a stream. |
| `BuildGrid` | Builds the intermediate grid; the caller owns the result. Each TsgcReportGridCell has ColSpan and RowSpan: RowSpan is the number of grid rows a merged table cell covers, and 1 for every other cell. |
| `SaveToFile` | Writes the workbook to a file. |

## Method details

### SaveToStream

Writes the workbook to a stream.

```pascal
procedure SaveToStream(aPages: TsgcReportPreparedPages; aStream: TStream);
```

```cpp
void __fastcall SaveToStream(TsgcReportPreparedPages * aPages, TStream * aStream);
```

### BuildGrid

Builds the intermediate grid; the caller owns the result. Each TsgcReportGridCell has ColSpan and RowSpan: RowSpan is the number of grid rows a merged table cell covers, and 1 for every other cell.

```pascal
function BuildGrid(aPages: TsgcReportPreparedPages): TsgcReportGrid;
```

```cpp
TsgcReportGrid * __fastcall BuildGrid(TsgcReportPreparedPages * aPages);
```

### SaveToFile

Writes the workbook to a file.

```pascal
procedure SaveToFile(aPages: TsgcReportPreparedPages; const aFileName: string);
```

```cpp
void __fastcall SaveToFile(TsgcReportPreparedPages * aPages, const UnicodeString aFileName);
```

