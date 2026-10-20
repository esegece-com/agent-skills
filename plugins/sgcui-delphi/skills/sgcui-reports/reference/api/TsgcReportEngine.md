# TsgcReportEngine

unit: sgcReports_Engine

Add `sgcReports_Engine` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `DataSources[Index: Integer]: TsgcReportDataSource (read-only)` | [TsgcReportDataSource](../types/TsgcReportDataSource.md) | `__property TsgcReportDataSource * DataSources[Index: Integer] /* read-only */;` |
| `FontManager: TsgcReportFontManager` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) | `__property TsgcReportFontManager * FontManager;` |
| `Report: TsgcReport` | [TsgcReport](../types/TsgcReport.md) | `__property TsgcReport * Report;` |
| `Variables: TStrings` | `TStrings` | `__property TStrings * Variables;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBeforePrintBand: TsgcReportBeforePrintBandEvent` | [TsgcReportBeforePrintBandEvent](../types/TsgcReportBeforePrintBandEvent.md) | `__property TsgcReportBeforePrintBandEvent OnBeforePrintBand;` |
| `OnGetVariable: TsgcReportGetVariableEvent` | [TsgcReportGetVariableEvent](../types/TsgcReportGetVariableEvent.md) | `__property TsgcReportGetVariableEvent OnGetVariable;` |

## Methods

Delphi

```pascal
procedure AddDataSource(aSource: TsgcReportDataSource);
procedure RemoveDataSource(aSource: TsgcReportDataSource);
procedure ClearDataSources;
function DataSourceCount: Integer;
function Prepare: TsgcReportPreparedPages;
```

C++Builder

```cpp
void __fastcall AddDataSource(TsgcReportDataSource * aSource);
void __fastcall RemoveDataSource(TsgcReportDataSource * aSource);
void __fastcall ClearDataSources();
int __fastcall DataSourceCount();
TsgcReportPreparedPages * __fastcall Prepare();
```

