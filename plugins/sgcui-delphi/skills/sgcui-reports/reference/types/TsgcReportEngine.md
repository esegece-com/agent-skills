# TsgcReportEngine

kind: class
unit: sgcReports_Engine

## Properties

| Delphi | Type |
| --- | --- |
| `DataSources[Index: Integer]: TsgcReportDataSource (read-only)` | [TsgcReportDataSource](./TsgcReportDataSource.md) |
| `FontManager: TsgcReportFontManager` | [TsgcReportFontManager](./TsgcReportFontManager.md) |
| `Report: TsgcReport` | [TsgcReport](./TsgcReport.md) |
| `Variables: TStrings` | `TStrings` |

## Events

| Delphi | Type |
| --- | --- |
| `OnBeforePrintBand: TsgcReportBeforePrintBandEvent` | [TsgcReportBeforePrintBandEvent](./TsgcReportBeforePrintBandEvent.md) |
| `OnGetVariable: TsgcReportGetVariableEvent` | [TsgcReportGetVariableEvent](./TsgcReportGetVariableEvent.md) |

## Methods

```pascal
procedure AddDataSource(aSource: TsgcReportDataSource);
procedure RemoveDataSource(aSource: TsgcReportDataSource);
procedure ClearDataSources;
function DataSourceCount: Integer;
function Prepare: TsgcReportPreparedPages;
```

