# TsgcReportCSVExport

unit: sgcReports_Export_CSV

Add `sgcReports_Export_CSV` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

### Example

```pascal
csvExport.Delimiter := ';';
csvExport.SaveToFile(oPages, 'sales.csv');
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Delimiter: Char` | `Char` | `__property wchar_t Delimiter;` | Field delimiter. |
| `QuoteChar: Char` | `Char` | `__property wchar_t QuoteChar;` | Quoting character; #0 disables quoting. |
| `LineBreak: string` | `string` | `__property UnicodeString LineBreak;` | Row separator. |
| `WriteBOM: Boolean` | `Boolean` | `__property bool WriteBOM;` | Writes a UTF-8 byte order mark at the start of the file. |
| `DecimalSeparator: Char` | `Char` | `__property wchar_t DecimalSeparator;` |  |
| `ThousandSeparator: Char` | `Char` | `__property wchar_t ThousandSeparator;` |  |
| `ExcludePageBands: Boolean` | `Boolean` | `__property bool ExcludePageBands;` |  |
| `IncludeBandTypes: TsgcReportBandTypes` | `TsgcReportBandTypes` | `__property TsgcReportBandTypes IncludeBandTypes;` |  |
| `PageFrom: Integer` | `Integer` | `__property int PageFrom;` |  |
| `PageTo: Integer` | `Integer` | `__property int PageTo;` |  |
| `DetectNumbers: Boolean` | `Boolean` | `__property bool DetectNumbers;` |  |
| `ColumnTolerance: Double` | `Double` | `__property double ColumnTolerance;` |  |

## Methods

Delphi

```pascal
function GetCSV(aPages: TsgcReportPreparedPages): string;
procedure SaveToStream(aPages: TsgcReportPreparedPages; aStream: TStream);
function BuildGrid(aPages: TsgcReportPreparedPages): TsgcReportGrid;
function ParseNumber(const aText: string; out aValue: Double): Boolean;
procedure SaveToFile(aPages: TsgcReportPreparedPages; const aFileName: string);
```

C++Builder

```cpp
UnicodeString __fastcall GetCSV(TsgcReportPreparedPages * aPages);
void __fastcall SaveToStream(TsgcReportPreparedPages * aPages, TStream * aStream);
TsgcReportGrid * __fastcall BuildGrid(TsgcReportPreparedPages * aPages);
bool __fastcall ParseNumber(const UnicodeString aText, double &aValue);
void __fastcall SaveToFile(TsgcReportPreparedPages * aPages, const UnicodeString aFileName);
```

| Methods | Description |
| --- | --- |
| `GetCSV` | Builds the CSV text in memory. |
| `SaveToStream` | Writes the CSV to a stream. |
| `SaveToFile` | Inherited from TsgcReportGridExport; writes the CSV to a file. |

## Method details

### GetCSV

Builds the CSV text in memory.

```pascal
function GetCSV(aPages: TsgcReportPreparedPages): string;
```

```cpp
UnicodeString __fastcall GetCSV(TsgcReportPreparedPages * aPages);
```

**Returns:** string

### SaveToStream

Writes the CSV to a stream.

```pascal
procedure SaveToStream(aPages: TsgcReportPreparedPages; aStream: TStream);
```

```cpp
void __fastcall SaveToStream(TsgcReportPreparedPages * aPages, TStream * aStream);
```

### SaveToFile

Inherited from TsgcReportGridExport; writes the CSV to a file.

```pascal
procedure SaveToFile(aPages: TsgcReportPreparedPages; const aFileName: string);
```

```cpp
void __fastcall SaveToFile(TsgcReportPreparedPages * aPages, const UnicodeString aFileName);
```

