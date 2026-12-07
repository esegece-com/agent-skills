# TsgcReportEngine

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReportEngine (unit sgcReports_Engine)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

```csharp
oSource.SourceName = "Sales";
oSource.JSON = "[{\"Region\":\"North East\",\"Customer\":\"Acme\",\"Amount\":10}," +
  "{\"Region\":\"North East\",\"Customer\":\"Bolt\",\"Amount\":20}," +
  "{\"Region\":\"South\",\"Customer\":\"Cogs\",\"Amount\":5}," +
  "{\"Region\":\"South\",\"Customer\":\"Dyno\",\"Amount\":8}]";
oBuilder.Page()
  .GroupHeader("[Sales.Region]", 8).DrillDown()
    .Text("Region [Sales.Region]", 0, 0, 60, 6)
    .Text("Amount", 70, 0, 20, 6).SortExpression("[Sales.Amount]")
    .Text("Open", 100, 0, 20, 6).Hyperlink("report:region?param.Region=[Sales.Region]")
  .EndBand()
  .MasterData("Sales", 6)
    .Text("[Sales.Customer] [Sales.Amount]", 0, 0, 60, 6)
  .EndBand()
  .GroupFooter(8)
    .Text("Total [Sum(Sales.Amount)]", 0, 0, 60, 6)
  .EndBand()
.EndPage();
oEngine.Report = oBuilder.Report;
oEngine.AddDataSource(oSource);
// the state the interactive web viewer sends: view.drill=1.2&view.sort=-1
TsgcStringList oTokens = new TsgcStringList();
string vError;
List<TsgcReportBand> oBands = new List<TsgcReportBand>();
sgcReports_Engine.sgcReportGetDrillBands(oBuilder.Report, oBands);
if (!sgcReports_Engine.sgcReportParseDrillTokens("1.2", oBands.Count, oTokens, out vError))
  throw new Exception(vError);
int vSort = -1;
List<TsgcReportItem> oHeaders = new List<TsgcReportItem>();
sgcReports_Engine.sgcReportGetSortHeaders(oBuilder.Report, oHeaders);
if (Math.Abs(vSort) > oHeaders.Count)
  throw new Exception("view.sort is out of range");
oEngine.Interactive = true;
oEngine.DrillToggles = oTokens;
oEngine.SortHeader = vSort;
TsgcReportPreparedPages oPages = oEngine.Prepare();
for (int i = 0; i < oPages.Count; i++)
  for (int j = 0; j < oPages[i].Count; j++)
    Console.WriteLine(oPages[i][j].Lines.Text.Trim() + " | " + oPages[i][j].Action + " | " +
      oPages[i][j].Link);
// the same 10 lines as the Delphi example
```

In .NET Interactive is a bool, DrillToggles a TsgcStringList and SortHeader an int, and the routines are static methods of the class sgcReports_Engine: `sgcReportGetDrillBands(TsgcReport aReport, IList aList)`, `sgcReportGetSortHeaders(TsgcReport aReport, IList aList)` and `sgcReportParseDrillTokens(string aText, int aBandCount, TsgcStringList aTokens, out string aError)`, with the same rules and texts. Text keys are compared with the current culture, ignoring case.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Cancelled { get; }` | `bool` | Not published (public), read-only. True when the last Prepare stopped because it was cancelled. Prepare sets it back to False when it starts. |
| `TsgcStringList DrillToggles { get; set; }` | [TsgcStringList](../types/TsgcStringList.md) | Not published (public). The toggled drill down groups as `d.n` lines, used only when Interactive is True: the group n of the drill down band d starts in the opposite of its DrillExpanded state. Lines that are not a token are ignored. The setter copies the lines. .NET: a TsgcStringList. |
| `TsgcReportFontManager FontManager { get; set; }` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) | Not published (public). Nil uses the shared sgcReportDefaultFontManager. See Fonts. |
| `bool Interactive { get; set; }` | `bool` | Not published (public). False by default. True prepares the report for the interactive web viewer: drill down groups follow DrillToggles, the objects of drill down headers and sort headers get an Action and `report:` links are kept. False ignores DrillDown, prints every group expanded and drops `report:` links. See Interactive viewer state. |
| `TNotifyEvent OnApplyParameters { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) | Fires in Prepare after every parameter has been resolved and checked, before the data sources are bound and opened. GetParameterValue returns the values of the run inside it. It does not fire when the report has no parameters or a parameter is not valid. |
| `TsgcReportBeforePrintBandEvent OnBeforePrintBand { get; set; }` | [TsgcReportBeforePrintBandEvent](../types/TsgcReportBeforePrintBandEvent.md) | Fires before a band prints; lets the handler change visibility or values. |
| `TsgcReportGetVariableEvent OnGetVariable { get; set; }` | [TsgcReportGetVariableEvent](../types/TsgcReportGetVariableEvent.md) | Resolves an identifier not found in Variables. |
| `TsgcReportProgressEvent OnProgress { get; set; }` | [TsgcReportProgressEvent](../types/TsgcReportProgressEvent.md) | `procedure(Sender: TObject; aPageCount, aRecordCount: Integer; var aCancel: Boolean)`. Fires while Prepare runs, with the pages prepared and the data records read so far: once at the start (0, 0), after a band when a new page has started or 32 bands have been placed since the last event, and once at the end. Set aCancel to True to stop Prepare. See How To: Show Progress and Cancel a Long Report. |
| `TsgcReportScriptErrorEvent OnScriptError { get; set; }` | [TsgcReportScriptErrorEvent](../types/TsgcReportScriptErrorEvent.md) | `procedure(Sender: TObject; aError: ESgcReportScriptError; var aAbort: Boolean)`. Fires for every script error, with aAbort set from ScriptErrorAction; the handler can change it. .NET: `(object Sender, ESgcReportScriptError aError, ref bool aAbort)`. |
| `Component Owner { get; }` | `Component` | |
| `TsgcStringList ParameterValues { get; set; }` | [TsgcStringList](../types/TsgcStringList.md) | Not published (public). The values of the report parameters as `Name=Value` lines in the invariant text form, one line per value. They come before the defaults and are kept between Prepare calls. See Report parameters. .NET: a TsgcStringList. |
| `TsgcReport Report { get; set; }` | `TsgcReport` | The report definition to run. |
| `TsgcReportScriptErrorAction ScriptErrorAction { get; set; }` | [TsgcReportScriptErrorAction](../types/TsgcReportScriptErrorAction.md) | What a script error does: `rseaAbort` (default) stops Prepare and raises the ESgcReportScriptError; `rseaContinue` skips the rest of the procedure that failed (or the whole script when it does not compile) and keeps printing. See Report scripting. |
| `int ScriptMaxSteps { get; set; }` | `int` | The statements and loop iterations one script procedure call may run, 1000000 by default; 0 is no limit. |
| `int SortHeader { get; set; }` | `int` | Not published (public). 0 (default) is no sort, s sorts by the sort header s ascending and -s descending, also when Interactive is False. A value out of range does nothing. |
| `TsgcStringList Variables { get; set; }` | [TsgcStringList](../types/TsgcStringList.md) | User parameters as Name=Value, exposed to expressions as bare identifiers. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddDataSource(TsgcReportDataSource aSource)` | `void` | Registers a data source under its SourceName; band expressions then reference it as SourceName.Field. |
| `void Cancel()` | `void` | Stops a running Prepare at the next band or record: the pages prepared so far are freed and Prepare raises EsgcReportCancelled. It can be called from OnProgress, from another event handler (a Cancel button) or from another thread. Prepare clears the request when it starts, so a Cancel before Prepare has no effect. |
| `void ClearDataSources()` | `void` | Removes every registered data source. |
| `int DataSourceCount()` | `int` | The number of registered data sources. |
| `TsgcReportDataSource DataSources(int aIndex)` | [TsgcReportDataSource](../types/TsgcReportDataSource.md) | The registered data sources, from 0 to DataSourceCount - 1. The report designers read them to fill their Data tree. |
| `void GetParameterDefault(TsgcReportParameter aParameter, TsgcStringList aValues)` | `void` | Fills aValues with the default values of the parameter (DefaultExpression, else DefaultValue) in the text form. |
| `void GetParameterList(TsgcReportParameter aParameter, TsgcStringList aValues, TsgcStringList aCaptions)` | `void` | Fills aValues with the value list of the parameter (the static Values, then the records of its ListSourceName) and aCaptions with the captions. aCaptions may be nil. Raises ESgcReportParameterError when the list source is not registered, has a master source or lacks a field. |
| `object GetParameterValue(string aName)` | `object` | The resolved value of the parameter, typed, with the defaults applied: Int64, Double, TDateTime, Boolean or string, Null when there is no value, and a variant array for a multi value parameter with values. Raises ESgcReportParameterError for a name the report does not declare. |
| `bool NeedsParameterPrompt()` | `bool` | True when the report has parameters and at least one of them has no line in ParameterValues. The previews prompt when it is True and their ParameterPrompt is rppAuto. |
| `TsgcReportPreparedPages Prepare()` | [TsgcReportPreparedPages](../types/TsgcReportPreparedPages.md) | Runs the report; the caller owns and frees the result. |
| `void Prepare(TsgcReportPreparedPages aPages)` | `void` | Runs the report; the caller owns and frees the result. |
| `void RemoveDataSource(TsgcReportDataSource aSource)` | `void` | Unregisters a data source. |
| `void SetParameterValue(string aName, object aValue)` | `void` | Removes the lines of aName from ParameterValues and adds the new ones at the end, in the text form. A variant array gives one line per element. Null writes `Name=`: no value, and the default is not used. |

