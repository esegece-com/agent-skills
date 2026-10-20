# TsgcReportCSVExport

unit: sgcReports_Export_CSV

Add `sgcReports_Export_CSV` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Delimiter: Char` | `Char` | `__property wchar_t Delimiter;` |
| `QuoteChar: Char` | `Char` | `__property wchar_t QuoteChar;` |
| `LineBreak: string` | `string` | `__property UnicodeString LineBreak;` |
| `WriteBOM: Boolean` | `Boolean` | `__property bool WriteBOM;` |
| `DecimalSeparator: Char` | `Char` | `__property wchar_t DecimalSeparator;` |
| `ThousandSeparator: Char` | `Char` | `__property wchar_t ThousandSeparator;` |
| `ExcludePageBands: Boolean` | `Boolean` | `__property bool ExcludePageBands;` |
| `IncludeBandTypes: TsgcReportBandTypes` | `TsgcReportBandTypes` | `__property TsgcReportBandTypes IncludeBandTypes;` |
| `PageFrom: Integer` | `Integer` | `__property int PageFrom;` |
| `PageTo: Integer` | `Integer` | `__property int PageTo;` |
| `DetectNumbers: Boolean` | `Boolean` | `__property bool DetectNumbers;` |
| `ColumnTolerance: Double` | `Double` | `__property double ColumnTolerance;` |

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

