# TsgcReportEngine

unit: sgcReports_Engine

Add `sgcReports_Engine` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Engine

Runs a TsgcReport against its data sources: traverses master-detail and groups, evaluates expressions and aggregates, and produces the prepared page display list that the exports and the preview components read. `TComponent` based.

### Interactive viewer state

The interactive web viewer sends its state to TsgcReportHTTPEndpoint, which sets Interactive, DrillToggles and SortHeader for the request and restores them afterwards. An application sets them the same way to prepare a state in code. These routines of sgcReports_Engine number the drill down bands and the sort headers:

| Routine | Description |
| --- | --- |
| sgcReportGetDrillBands(aReport: TsgcReport; aList: TList) | Fills aList with the drill down bands of the report (rbtGroupHeader with DrillDown and a GroupExpression) in page and band order. The 1 based position is the d of a token `d.n`. |
| sgcReportGetSortHeaders(aReport: TsgcReport; aList: TList) | Fills aList with the sort headers (the items with a SortExpression in report title, page header, column header and group header bands) in page, band and item order. The 1 based position is the value of SortHeader. |
| sgcReportParseDrillTokens(const aText: string; aBandCount: Integer; aTokens: TStrings; out aError: string): Boolean | Checks a drill state such as `1.2,1.5`: tokens `d.n` separated by commas, d from 1 to aBandCount, n from 1 to 999999999, at most 1000 tokens and 16384 characters, no token twice, no spaces. An empty text is valid. aTokens (may be nil) receives the tokens sorted and in canonical form. False with aError, which never contains the value: `a drill token is not valid, d.n expected`, `a drill token names a band that does not exist`, `a drill token names an instance out of range`, `a drill token is given twice`, `the drill state has more than 1000 tokens` or `the drill state is longer than 16384 characters`. |

The group n of a drill down band is its n-th group in the data order, counted from 1 in every Prepare, also when it is hidden inside a collapsed group. A token whose group does not occur does nothing. With Interactive True, every object of a drill down header gets the Action `drill:d.n:e` (e is 1 expanded, 0 collapsed) and every object of a sort header the Action `sort:s`, also when the band prints again on a new page; a sort header inside a drill down header gets `sort:s`. Action is a property of TsgcReportPreparedObject (sgcReports_Layout), empty for every other object and whenever Interactive is False. Table cells get no Action.

```pascal
oSource.SourceName := 'Sales';
oSource.JSON := '[{"Region":"North East","Customer":"Acme","Amount":10},' +
  '{"Region":"North East","Customer":"Bolt","Amount":20},' +
  '{"Region":"South","Customer":"Cogs","Amount":5},' +
  '{"Region":"South","Customer":"Dyno","Amount":8}]';
oBuilder.Page
  .GroupHeader('[Sales.Region]', 8).DrillDown
    .Text('Region [Sales.Region]', 0, 0, 60, 6)
    .Text('Amount', 70, 0, 20, 6).SortExpression('[Sales.Amount]')
    .Text('Open', 100, 0, 20, 6)
      .Hyperlink('report:region?param.Region=[Sales.Region]')
  .EndBand
  .MasterData('Sales', 6)
    .Text('[Sales.Customer] [Sales.Amount]', 0, 0, 60, 6)
  .EndBand
  .GroupFooter(8)
    .Text('Total [Sum(Sales.Amount)]', 0, 0, 60, 6)
  .EndBand
.EndPage;
oEngine.Report := oBuilder.Report;
oEngine.AddDataSource(oSource);
// the state the interactive web viewer sends: view.drill=1.2&view.sort=-1
sgcReportGetDrillBands(oBuilder.Report, oBands);
if not sgcReportParseDrillTokens('1.2', oBands.Count, oTokens, vError) then
  raise Exception.Create(vError);
vSort := -1;
sgcReportGetSortHeaders(oBuilder.Report, oHeaders);
if Abs(vSort) > oHeaders.Count then
  raise Exception.Create('view.sort is out of range');
oEngine.Interactive := True;
oEngine.DrillToggles := oTokens;
oEngine.SortHeader := vSort;
oPages := oEngine.Prepare;
try
  for i := 0 to oPages.Count - 1 do
    for j := 0 to oPages[i].Count - 1 do
      WriteLn(Trim(oPages[i][j].Lines.Text), ' | ', oPages[i][j].Action,
        ' | ', oPages[i][j].Link);
finally
  oPages.Free;
end;
// Region North East | drill:1.1:0 |
// Amount | sort:1 |
// Open | drill:1.1:0 | report:region?param.Region=North%20East
// Total 30 |  |
// Region South | drill:1.2:1 |
// Amount | sort:1 |
// Open | drill:1.2:1 | report:region?param.Region=South
// Dyno 8 |  |
// Cogs 5 |  |
// Total 13 |  |
```

### Example

```pascal
sgcEngine.Report := sgcReport;
sgcEngine.AddDataSource(srcInvoices);
sgcEngine.AddDataSource(srcLines);
oPages := sgcEngine.Prepare;
try
  pdfExport.SaveToFile(oPages, 'invoice.pdf');
finally
  oPages.Free;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `DataSources[Index: Integer]: TsgcReportDataSource (read-only)` | [TsgcReportDataSource](../types/TsgcReportDataSource.md) | `__property TsgcReportDataSource * DataSources[Index: Integer] /* read-only */;` | The registered data sources, from 0 to DataSourceCount - 1. The report designers read them to fill their Data tree. |
| `FontManager: TsgcReportFontManager` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) | `__property TsgcReportFontManager * FontManager;` | Not published (public). Nil uses the shared sgcReportDefaultFontManager. See Fonts. |
| `Cancelled: Boolean (read-only)` | `Boolean` | `__property bool Cancelled /* read-only */;` | Not published (public), read-only. True when the last Prepare stopped because it was cancelled. Prepare sets it back to False when it starts. |
| `ParameterValues: TStrings` | `TStrings` | `__property TStrings * ParameterValues;` | Not published (public). The values of the report parameters as `Name=Value` lines in the invariant text form, one line per value. They come before the defaults and are kept between Prepare calls. See Report parameters. .NET: a TsgcStringList. |
| `Interactive: Boolean` | `Boolean` | `__property bool Interactive;` | Not published (public). False by default. True prepares the report for the interactive web viewer: drill down groups follow DrillToggles, the objects of drill down headers and sort headers get an Action and `report:` links are kept. False ignores DrillDown, prints every group expanded and drops `report:` links. See Interactive viewer state. |
| `DrillToggles: TStrings` | `TStrings` | `__property TStrings * DrillToggles;` | Not published (public). The toggled drill down groups as `d.n` lines, used only when Interactive is True: the group n of the drill down band d starts in the opposite of its DrillExpanded state. Lines that are not a token are ignored. The setter copies the lines. .NET: a TsgcStringList. |
| `SortHeader: Integer` | `Integer` | `__property int SortHeader;` | Not published (public). 0 (default) is no sort, s sorts by the sort header s ascending and -s descending, also when Interactive is False. A value out of range does nothing. |
| `Report: TsgcReport` | [TsgcReport](../types/TsgcReport.md) | `__property TsgcReport * Report;` | The report definition to run. |
| `Variables: TStrings` | `TStrings` | `__property TStrings * Variables;` | User parameters as Name=Value, exposed to expressions as bare identifiers. |
| `ScriptErrorAction: TsgcReportScriptErrorAction` | [TsgcReportScriptErrorAction](../types/TsgcReportScriptErrorAction.md) | `__property TsgcReportScriptErrorAction ScriptErrorAction;` | What a script error does: `rseaAbort` (default) stops Prepare and raises the ESgcReportScriptError; `rseaContinue` skips the rest of the procedure that failed (or the whole script when it does not compile) and keeps printing. See Report scripting. |
| `ScriptMaxSteps: Integer` | `Integer` | `__property int ScriptMaxSteps;` | The statements and loop iterations one script procedure call may run, 1000000 by default; 0 is no limit. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBeforePrintBand: TsgcReportBeforePrintBandEvent` | [TsgcReportBeforePrintBandEvent](../types/TsgcReportBeforePrintBandEvent.md) | `__property TsgcReportBeforePrintBandEvent OnBeforePrintBand;` | Fires before a band prints; lets the handler change visibility or values. |
| `OnGetVariable: TsgcReportGetVariableEvent` | [TsgcReportGetVariableEvent](../types/TsgcReportGetVariableEvent.md) | `__property TsgcReportGetVariableEvent OnGetVariable;` | Resolves an identifier not found in Variables. |
| `OnScriptError: TsgcReportScriptErrorEvent` | [TsgcReportScriptErrorEvent](../types/TsgcReportScriptErrorEvent.md) | `__property TsgcReportScriptErrorEvent OnScriptError;` | `procedure(Sender: TObject; aError: ESgcReportScriptError; var aAbort: Boolean)`. Fires for every script error, with aAbort set from ScriptErrorAction; the handler can change it. .NET: `(object Sender, ESgcReportScriptError aError, ref bool aAbort)`. |
| `OnProgress: TsgcReportProgressEvent` | [TsgcReportProgressEvent](../types/TsgcReportProgressEvent.md) | `__property TsgcReportProgressEvent OnProgress;` | `procedure(Sender: TObject; aPageCount, aRecordCount: Integer; var aCancel: Boolean)`. Fires while Prepare runs, with the pages prepared and the data records read so far: once at the start (0, 0), after a band when a new page has started or 32 bands have been placed since the last event, and once at the end. Set aCancel to True to stop Prepare. See How To: Show Progress and Cancel a Long Report. |
| `OnApplyParameters: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnApplyParameters;` | Fires in Prepare after every parameter has been resolved and checked, before the data sources are bound and opened. GetParameterValue returns the values of the run inside it. It does not fire when the report has no parameters or a parameter is not valid. |

## Methods

Delphi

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

C++Builder

```cpp
void __fastcall AddDataSource(TsgcReportDataSource * aSource);
void __fastcall RemoveDataSource(TsgcReportDataSource * aSource);
void __fastcall ClearDataSources();
int __fastcall DataSourceCount();
TsgcReportPreparedPages * __fastcall Prepare();
void __fastcall Prepare(TsgcReportPreparedPages * aPages);
void __fastcall Cancel();
void __fastcall SetParameterValue(const UnicodeString aName, const System::Variant &aValue);
System::Variant __fastcall GetParameterValue(const UnicodeString aName);
bool __fastcall NeedsParameterPrompt();
void __fastcall GetParameterList(TsgcReportParameter * aParameter, TStrings * aValues, TStrings * aCaptions);
void __fastcall GetParameterDefault(TsgcReportParameter * aParameter, TStrings * aValues);
```

| Methods | Description |
| --- | --- |
| `AddDataSource` | Registers a data source under its SourceName; band expressions then reference it as SourceName.Field. |
| `RemoveDataSource` | Unregisters a data source. |
| `ClearDataSources` | Removes every registered data source. |
| `DataSourceCount` | The number of registered data sources. |
| `Prepare` | Runs the report; the caller owns and frees the result. |
| `Cancel` | Stops a running Prepare at the next band or record: the pages prepared so far are freed and Prepare raises EsgcReportCancelled. It can be called from OnProgress, from another event handler (a Cancel button) or from another thread. Prepare clears the request when it starts, so a Cancel before Prepare has no effect. |
| `SetParameterValue` | Removes the lines of aName from ParameterValues and adds the new ones at the end, in the text form. A variant array gives one line per element. Null writes `Name=`: no value, and the default is not used. |
| `GetParameterValue` | The resolved value of the parameter, typed, with the defaults applied: Int64, Double, TDateTime, Boolean or string, Null when there is no value, and a variant array for a multi value parameter with values. Raises ESgcReportParameterError for a name the report does not declare. |
| `NeedsParameterPrompt` | True when the report has parameters and at least one of them has no line in ParameterValues. The previews prompt when it is True and their ParameterPrompt is rppAuto. |
| `GetParameterList` | Fills aValues with the value list of the parameter (the static Values, then the records of its ListSourceName) and aCaptions with the captions. aCaptions may be nil. Raises ESgcReportParameterError when the list source is not registered, has a master source or lacks a field. |
| `GetParameterDefault` | Fills aValues with the default values of the parameter (DefaultExpression, else DefaultValue) in the text form. |

## Method details

### AddDataSource

Registers a data source under its SourceName; band expressions then reference it as SourceName.Field.

```pascal
procedure AddDataSource(aSource: TsgcReportDataSource);
```

```cpp
void __fastcall AddDataSource(TsgcReportDataSource * aSource);
```

### RemoveDataSource

Unregisters a data source.

```pascal
procedure RemoveDataSource(aSource: TsgcReportDataSource);
```

```cpp
void __fastcall RemoveDataSource(TsgcReportDataSource * aSource);
```

### ClearDataSources

Removes every registered data source.

```pascal
procedure ClearDataSources;
```

```cpp
void __fastcall ClearDataSources();
```

### DataSourceCount

The number of registered data sources.

```pascal
function DataSourceCount: Integer;
```

```cpp
int __fastcall DataSourceCount();
```

**Returns:** Integer

### Prepare

Runs the report; the caller owns and frees the result.

```pascal
function Prepare: TsgcReportPreparedPages;
procedure Prepare(aPages: TsgcReportPreparedPages);
```

```cpp
TsgcReportPreparedPages * __fastcall Prepare();
void __fastcall Prepare(TsgcReportPreparedPages * aPages);
```

**Returns:** TsgcReportPreparedPages

### Cancel

Stops a running Prepare at the next band or record: the pages prepared so far are freed and Prepare raises EsgcReportCancelled. It can be called from OnProgress, from another event handler (a Cancel button) or from another thread. Prepare clears the request when it starts, so a Cancel before Prepare has no effect.

```pascal
procedure Cancel;
```

```cpp
void __fastcall Cancel();
```

### SetParameterValue

Removes the lines of aName from ParameterValues and adds the new ones at the end, in the text form. A variant array gives one line per element. Null writes `Name=`: no value, and the default is not used.

```pascal
procedure SetParameterValue(const aName: string; const aValue: Variant);
```

```cpp
void __fastcall SetParameterValue(const UnicodeString aName, const System::Variant &aValue);
```

### GetParameterValue

The resolved value of the parameter, typed, with the defaults applied: Int64, Double, TDateTime, Boolean or string, Null when there is no value, and a variant array for a multi value parameter with values. Raises ESgcReportParameterError for a name the report does not declare.

```pascal
function GetParameterValue(const aName: string): Variant;
```

```cpp
System::Variant __fastcall GetParameterValue(const UnicodeString aName);
```

**Returns:** Variant

### NeedsParameterPrompt

True when the report has parameters and at least one of them has no line in ParameterValues. The previews prompt when it is True and their ParameterPrompt is rppAuto.

```pascal
function NeedsParameterPrompt: Boolean;
```

```cpp
bool __fastcall NeedsParameterPrompt();
```

**Returns:** Boolean

### GetParameterList

Fills aValues with the value list of the parameter (the static Values, then the records of its ListSourceName) and aCaptions with the captions. aCaptions may be nil. Raises ESgcReportParameterError when the list source is not registered, has a master source or lacks a field.

```pascal
procedure GetParameterList(aParameter: TsgcReportParameter; aValues, aCaptions: TStrings);
```

```cpp
void __fastcall GetParameterList(TsgcReportParameter * aParameter, TStrings * aValues, TStrings * aCaptions);
```

### GetParameterDefault

Fills aValues with the default values of the parameter (DefaultExpression, else DefaultValue) in the text form.

```pascal
procedure GetParameterDefault(aParameter: TsgcReportParameter; aValues: TStrings);
```

```cpp
void __fastcall GetParameterDefault(TsgcReportParameter * aParameter, TStrings * aValues);
```

