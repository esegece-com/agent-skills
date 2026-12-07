# TsgcReportEngine

kind: class
unit: sgcReports_Engine

## Properties

| Delphi | Type |
| --- | --- |
| `DataSources[Index: Integer]: TsgcReportDataSource (read-only)` | [TsgcReportDataSource](./TsgcReportDataSource.md) |
| `FontManager: TsgcReportFontManager` | [TsgcReportFontManager](./TsgcReportFontManager.md) |
| `Cancelled: Boolean (read-only)` | `Boolean` |
| `ParameterValues: TStrings` | `TStrings` |
| `Interactive: Boolean` | `Boolean` |
| `DrillToggles: TStrings` | `TStrings` |
| `SortHeader: Integer` | `Integer` |
| `Report: TsgcReport` | [TsgcReport](./TsgcReport.md) |
| `Variables: TStrings` | `TStrings` |
| `ScriptErrorAction: TsgcReportScriptErrorAction` | [TsgcReportScriptErrorAction](./TsgcReportScriptErrorAction.md) |
| `ScriptMaxSteps: Integer` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnBeforePrintBand: TsgcReportBeforePrintBandEvent` | [TsgcReportBeforePrintBandEvent](./TsgcReportBeforePrintBandEvent.md) |
| `OnGetVariable: TsgcReportGetVariableEvent` | [TsgcReportGetVariableEvent](./TsgcReportGetVariableEvent.md) |
| `OnScriptError: TsgcReportScriptErrorEvent` | [TsgcReportScriptErrorEvent](./TsgcReportScriptErrorEvent.md) |
| `OnProgress: TsgcReportProgressEvent` | [TsgcReportProgressEvent](./TsgcReportProgressEvent.md) |
| `OnApplyParameters: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure AddDataSource(aSource: TsgcReportDataSource);
procedure RemoveDataSource(aSource: TsgcReportDataSource);
procedure ClearDataSources;
function DataSourceCount: Integer;
function Prepare: TsgcReportPreparedPages;
procedure Prepare(aPages: TsgcReportPreparedPages);
procedure Cancel;
procedure SetParameterValue(const aName: string; const aValue: Variant);
function GetParameterValue(const aName: string): Variant;
function NeedsParameterPrompt: Boolean;
procedure GetParameterList(aParameter: TsgcReportParameter; aValues, aCaptions: TStrings);
procedure GetParameterDefault(aParameter: TsgcReportParameter; aValues: TStrings);
```

