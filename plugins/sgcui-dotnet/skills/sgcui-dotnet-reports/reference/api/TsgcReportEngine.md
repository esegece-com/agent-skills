# TsgcReportEngine

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReportEngine (unit sgcReports_Engine)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcReportFontManager FontManager { get; set; }` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) |
| `TsgcReportBeforePrintBandEvent OnBeforePrintBand { get; set; }` | [TsgcReportBeforePrintBandEvent](../types/TsgcReportBeforePrintBandEvent.md) |
| `TsgcReportGetVariableEvent OnGetVariable { get; set; }` | [TsgcReportGetVariableEvent](../types/TsgcReportGetVariableEvent.md) |
| `Component Owner { get; }` | `Component` |
| `TsgcReport Report { get; set; }` | `TsgcReport` |
| `TsgcStringList Variables { get; set; }` | [TsgcStringList](../types/TsgcStringList.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddDataSource(TsgcReportDataSource aSource)` | `void` |
| `void ClearDataSources()` | `void` |
| `int DataSourceCount()` | `int` |
| `TsgcReportDataSource DataSources(int aIndex)` | [TsgcReportDataSource](../types/TsgcReportDataSource.md) |
| `TsgcReportPreparedPages Prepare()` | [TsgcReportPreparedPages](../types/TsgcReportPreparedPages.md) |
| `void Prepare(TsgcReportPreparedPages aPages)` | `void` |
| `void RemoveDataSource(TsgcReportDataSource aSource)` | `void` |

