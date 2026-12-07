# TsgcReportHTTPEndpoint

unit: sgcReports_HTTP

Add `sgcReports_HTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_HTTP (package sgcReportsHTML)

Serves registered reports over an sgcWebSockets HTTP server: PDF, XLSX, CSV, HTML, DOCX, ODT, RTF, ODS and plain text downloads, PNG and SVG pages, an info JSON and the clickable areas of a page for the interactive viewer, with whitelisted query parameters and a prepared-pages cache. Requires sgcWebSockets Professional edition or higher. `TComponent` based.

### Routes

For a report registered as "sales" under BasePath "/reports": `/reports/sales.pdf`, `/reports/sales.xlsx`, `/reports/sales.csv`, `/reports/sales.html` (HTML export, shown inline), `/reports/sales.docx` (DOCX export, only when compiled with `SGC_REPORTS_ADVANCED`), `/reports/sales/page/1.png?dpi=96`, `/reports/sales/info` (JSON: name, title, page count, parameters), the downloads of the table below and the interactive viewer routes. Only query parameters whose name exists in the engine's Variables reach the report. Query keys that start with `param.` set the report parameters, and `/reports/sales/parameters` describes them.

| Route | Content type | Content-Disposition | Build |
| --- | --- | --- | --- |
| BasePath/{name}.odt (ODT export) | application/vnd.oasis.opendocument.text | attachment; filename="{name}.odt" | Registered only, like .docx: compiled with `SGC_REPORTS_ADVANCED`, 404 without it. |
| BasePath/{name}.rtf (RTF export) | application/rtf | attachment; filename="{name}.rtf" | Registered only, like .docx: compiled with `SGC_REPORTS_ADVANCED`, 404 without it. |
| BasePath/{name}.ods (ODS export) | application/vnd.oasis.opendocument.spreadsheet | attachment; filename="{name}.ods" | Always. |
| BasePath/{name}.txt (text export) | text/plain; charset=utf-8 | inline; filename="{name}.txt" | Always. |
| BasePath/{name}/page/{n}.svg (SVG export) | image/svg+xml | inline; filename="{name}_page{n}.svg" | Always. |

The routes answer GET and HEAD, with the extension in any case, and {name} in the file name is the registered spelling. {n} is 1 based: a page outside the prepared pages answers 404, like the PNG route. The exports run with their default properties: ODT and RTF keep the page layout (fixed mode) and get the report Title, the SVG page gets the engine FontManager and the report Title, the ODS sheet is named Report, and the text is UTF-8 without BOM with a form feed between pages. Like the other downloads these routes take the report parameters, follow `view.sort`, print every group expanded and are never interactive.

A request whose preparation is cancelled by MaxPages, Timeout or OnReportProgress is answered 503 with a plain text body: `report cancelled: page limit`, `report cancelled: timeout` or `report cancelled: cancelled`. The designer preview route answers 503 with its JSON error body. With the defaults the engine is not touched. See How To: Show Progress and Cancel a Long Report.

### Designer routes

Available only when `DesignerEnabled` is `True` (every route answers 404 otherwise), and used by TsgcReportHTMLDesigner:

| Method | Route | Description |
| --- | --- | --- |
| GET | BasePath/schema.json | JSON Schema of the report definitions, used to drive the designer's property inspector. |
| GET | BasePath/{name}/definition | The current report definition, as JSON. For an inherited report only its differences from the base. |
| GET | BasePath/{name}/design | `{"definition": ..., "base": ...}`: the whole merged report and its whole base (`null` when the report has no base), both flat. The web designer loads this route. PUT and POST answer 405. |
| PUT or POST | BasePath/{name}/definition | Validates the body, fires `OnBeforeSaveDefinition`, and replaces the report of the registered engine. With `?flat=1` the body is a whole merged report that keeps the base of the registered report. |
| POST | BasePath/{name}/preview.png?page=1&dpi=96 | Renders the definition in the request body without replacing the stored report; the response carries the `X-Report-Page-Count` header. `&flat=1` reads the body as a whole merged report, like the definition route. The `param.` keys of the query set the report parameters of the preview; an error is answered 400 with the JSON error body. |

The request body of the definition and preview routes must be `application/json` and no larger than `MaxDefinitionSize`; a request that fails either check, or that fails schema validation, is rejected with a JSON error body (`ok`, `path`, `message`), where `path` is the JSON path of the offending member.

### Inherited reports

A report registered with the endpoint can be a child of a base report (see Report inheritance). The browser never resolves a base: the server does.

- A body without `flat=1` that has `"inheritsFrom"` resolves its base only through the endpoint's `OnResolveBase` and `BaseFolder`. A base that is not found, an invalid name, an absolute path or a `..` segment (path traversal) is answered 400 with the error JSON. With BaseFolder empty, no file is ever read.
- With `flat=1` the `"inheritsFrom"` of the body is ignored and the base of the registered report is kept. A body that would reorder inherited objects, match one base object twice or change the units is answered 400 with the JSON path of the error.
- GET of `definition` or `design` for a report whose base cannot be resolved, for example a report loaded from a DFM whose base file is missing, is answered 409 with the error JSON.

```pascal
// invoice.json says "inheritsFrom": "letterhead.json"
oDefinition.BaseFolder := 'C:\Reports\Bases';
oDefinition.LoadFromFile(oReport, 'C:\Reports\invoice.json');
oEngine.Report := oReport;
oEndpoint.BasePath := '/reports';
oEndpoint.DesignerEnabled := True;
// bases named by the definitions sent to PUT /reports/invoice/definition
// are read from this folder only
oEndpoint.BaseFolder := 'C:\Reports\Bases';
oEndpoint.Server := oServer; // TsgcWebSocketHTTPServer
oEndpoint.RegisterReport('invoice', oEngine);
oServer.Port := 8080;
oServer.Active := True;
```

### Report parameters

The parameters of a report are set with query keys made of `param.` (the constant `CS_REPORT_HTTP_PARAM_PREFIX`) and the name of the parameter, on every report route: `/reports/sales.pdf?param.From=2026-01-01&param.Country=ES&param.Country=FR`. The prefix and the name are not case sensitive. A multi value parameter repeats the key, once per value. The values are invariant text, as in the JSON definitions, for example `2026-01-31` for a date and `true` for a Boolean. The bare names of the Variables work as before.

A key that cannot be accepted is answered 400 with a plain text body that names the parameter, never the value:

| Answer | When |
| --- | --- |
| `Unknown parameter "Region"` | The report has no parameter of that name, also when the report has no parameters at all. |
| `Parameter "Country" takes one value` | A second value for a parameter that is not MultiValue. |
| `Parameter "Countries": more than 256 values` | Too many values for one parameter. |
| `Parameter "Customer": a value is longer than 256 characters` | A value longer than MaxParamLength. |
| `Parameter "Count": invalid integer value` | A value that is not valid for the data type (text, integer, number, date, date and time, boolean). |
| `Parameter "Customer" is required` | The errors of the engine when it prepares the report (ESgcReportParameterError): a required parameter without value, a value that is not in the value list, an invalid default. Other errors are answered 500. |

The accepted values replace the lines of the same parameters in Engine.ParameterValues for that request only; ParameterValues is restored when the request ends. `OnBeforePrepare` receives the Variables lines and then one `param.Name=value` line per value. When a handler is assigned, the lines are read again after it, so the handler can add, change or remove values (an invalid one is answered 400), and aAllow set to False answers 403. The cache key holds the merged parameter values, so every set of values is cached on its own; the keys of a report without parameters do not change. The `info` route keeps its format.

`GET` or `HEAD` of `BasePath/{name}/parameters` describes the parameters without preparing the report:

```json
{"name":"invoice","parameters":[{"name":"Customer","required":true},
 {"name":"Since","dataType":"rpdtDate","values":["2026-01-01"]}]}
```

Every parameter has its `name`. `caption` is left out when empty, `dataType` (the enumeration name as in the JSON definitions) for rpdtString, `required` and `multiValue` when False, `values` (the current values: Engine.ParameterValues, else the default) when there are none, and `list` (`{"value","caption"}` objects, when Values or ListSourceName is set) when empty. `"parameters"` is always written, also as `[]`. A definition error, for example a list data source that is not registered, is answered 500 with its message.

```pascal
// a report with a required :Customer parameter
oParameter := oReport.Parameters.Add;
oParameter.Name := 'Customer';
oParameter.Required := True;
oItem.Text.Text := 'Invoices of [:Customer]';
oEngine.Report := oReport;
oEndpoint.BasePath := '/reports';
oEndpoint.RegisterReport('invoice', oEngine);
oEndpoint.Server := oServer; // TsgcWebSocketHTTPServer
oServer.Port := 8097;
oServer.Active := True;
// GET /reports/invoice.csv?param.Customer=ACME   200 Invoices of ACME
// GET /reports/invoice.csv                       400 Parameter "Customer" is required
// GET /reports/invoice/parameters                200 {"name":"invoice","parameters":[...]}
```

Read the parameters and their values for a form of your own:

```pascal
procedure ShowParameterForm(aEndpoint: TsgcReportHTTPEndpoint);
var
  oParameters: TsgcReportParameters;
  oValues: TStringList;
  i: Integer;
begin
  oParameters := TsgcReportParameters.Create(nil);
  oValues := TStringList.Create;
  try
    // the parameters with their whole value lists and the current values
    if aEndpoint.GetReportParameterForm('invoice', oParameters, oValues) then
      for i := 0 to oParameters.Count - 1 do
        WriteLn(oParameters[i].Name, ' = ',
          oValues.Values[oParameters[i].Name]);
  finally
    oValues.Free;
    oParameters.Free;
  end;
end;
```

### Interactive viewer routes

The interactive web viewer keeps its state in query keys made of `view.` (the constant `CS_REPORT_HTTP_VIEW_PREFIX`, compared ignoring case) and a name. They are read on every report route: the downloads, `info`, `page/{n}.png` and `page/{n}.json`, but not `parameters` and the designer routes. A view key never sets a Variable of the same name and does not reach OnBeforePrepare.

| Key | Value | Effect |
| --- | --- | --- |
| view.interactive | `0` or `1` | 1 prepares `info` and `page/{n}.png` in the interactive state (Engine.Interactive True), so the groups follow view.drill and the page count is the one of that state. `page/{n}.json` is always interactive. The downloads check the value and ignore it. |
| view.drill | `d.n` tokens separated by commas, for example `1.2,1.5`. An empty value is no token. | The toggled groups (Engine.DrillToggles): d is the drill down band in the order of sgcReportGetDrillBands and n a group of that band. At most 1000 tokens and 16384 characters, no token twice. A group that does not occur is accepted and does nothing, since the data can change between requests. The downloads check the value and ignore it, so they print every group expanded. |
| view.sort | An integer: 0 no sort, s ascending, -s descending, s up to the number of sort headers | Engine.SortHeader, on every report route, the downloads included. Without the key the SortHeader of the application applies. Send `3` or `-3`: a literal `+` in a query is decoded as a space, so `+3` must be sent as `%2B3`. |

The view keys are checked before the Variables and the `param.` keys. A key that cannot be accepted is answered 400 with a plain text body that names the key, never the value:

| Answer | When |
| --- | --- |
| `Unknown view key "view.zoom"` | A `view.` key that does not exist, named as it was sent. |
| `View key "view.sort" is given more than once` | A key repeated, in any case. |
| `View key "view.interactive": invalid value` | A value other than 0 or 1. |
| `View key "view.sort": invalid value` | A value that is not an integer of 1 to 9 digits with an optional sign. |
| `View key "view.sort": the sort header does not exist` | A sort header above the number of sort headers of the report. |
| `View key "view.drill": a drill token is not valid, d.n expected` | A drill state that is not valid. The other texts after the colon are those of sgcReportParseDrillTokens. |

Engine.Interactive is set for each request, True only for the interactive routes, and Interactive, DrillToggles and SortHeader are restored when the request ends. Every sort and every interactive drill state is prepared and cached as its own set (CacheSize applies). A request without view keys gets the same answer as before.

#### page/{n}.json

`GET` or `HEAD` of `BasePath/{name}/page/{n}.json` returns the clickable areas of page n (1 based) of the interactive state, as `application/json; charset=utf-8` with `Cache-Control: no-cache`. A page out of range answers 404, like the PNG route. An answer, one line in reality:

```json
{"page":1,"width":300.00,"height":300.00,"hotspots":[
 {"kind":"sort","x":20.00,"y":20.00,"w":120.00,"h":12.00,"header":1,"label":"Id"},
 {"kind":"sort","x":150.00,"y":20.00,"w":120.00,"h":12.00,"header":2,"label":"Amount"},
 {"kind":"drill","x":20.00,"y":40.00,"w":120.00,"h":12.00,"token":"1.1","expanded":false,"label":"Group A"},
 {"kind":"drill","x":20.00,"y":80.00,"w":120.00,"h":12.00,"token":"1.2","expanded":false,"label":"Group B"},
 {"kind":"link","x":20.00,"y":120.00,"w":120.00,"h":12.00,"href":"https:\/\/www.esegece.com\/a?b=1","label":"Web"},
 {"kind":"link","x":20.00,"y":134.00,"w":120.00,"h":12.00,"href":"mailto:info@esegece.com","label":"Mail"},
 {"kind":"anchor","x":20.00,"y":176.00,"w":120.00,"h":12.00,"target":1,"top":120.00,"label":"Jump"},
 {"kind":"report","x":20.00,"y":204.00,"w":120.00,"h":12.00,"report":"Other","query":"param.X=1&Y=2","label":"Other"}]}
```

The numbers are points of the page with two decimals. Every hotspot has kind, x, y, w and h, then the fields of its kind and a label: the text lines of its objects joined by a space, else their AltText, at most 200 characters. The hotspots come in reading order: top, then left, or right first in a right to left report.

| kind | Fields | Comes from |
| --- | --- | --- |
| drill | token, expanded | The objects of one drill down group header on the page, as one box. The viewer adds the token to view.drill or removes it. |
| sort | header | The objects of one sort header, as one box. header is the s of view.sort. |
| link | href | An object with an http, https or mailto Hyperlink. Other schemes are left out. |
| anchor | target, top | An object whose Hyperlink jumps to a placed anchor: target is the 1 based page and top the Y of the anchor in points. |
| report | report, query | An object with a report: link to a report registered on this endpoint: report is the registered name and query the query of the link, percent encoded, without its `view.` and `dpi` pairs. A link to a name that is not registered is left out. |

#### X-Report-Parameter

A 400 answer for a report parameter on a report route (the answers of Report parameters) also carries the header `X-Report-Parameter` with the name of the parameter, percent encoded as UTF-8, for example `A%C3%B1o` for Año. The body keeps its text. The viewer uses the header to mark the field. The designer preview route is unchanged.

```pascal
// sales: a column header item with the SortExpression '[Sales.Amount]'
// (sort header 1), a group header on Sales.Region with DrillDown (drill
// band 1) and an integer parameter Year
oEndpoint.BasePath := '/reports';
oEndpoint.RegisterReport('sales', oEngine);
oEndpoint.Server := oServer; // TsgcWebSocketHTTPServer
oServer.Port := 8123;
oServer.Active := True;
// GET /reports/sales/page/1.json
//   200 {"page":1,"width":595.28,"height":841.89,"hotspots":[
//   {"kind":"sort",...,"header":1,"label":"Amount"},
//   {"kind":"drill",...,"token":"1.1","expanded":false,"label":"Region North"},
//   {"kind":"drill",...,"token":"1.2","expanded":false,"label":"Region South"}]}
// GET /reports/sales/info?view.interactive=1&view.drill=1.1
//   200 {"name":"sales","title":"","pageCount":1,"parameters":[]}
// GET /reports/sales.csv?view.sort=-1&view.drill=1.1
//   200 every group expanded, the amounts descending inside each region
// GET /reports/sales.csv?view.sort=9
//   400 View key "view.sort": the sort header does not exist
// GET /reports/sales.csv?param.Year=soon
//   400 Parameter "Year": invalid integer value
//   X-Report-Parameter: Year
```

See How to: serve reports over HTTP for a complete server, and How to: the web report designer for the designer itself.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Server: TsgcHTTPServer_Base` | `TsgcHTTPServer_Base` | `__property TsgcHTTPServer_Base * Server;` | The HTTP server to hook. Optional: HandleRequest can be called instead from your own OnCommandGet. |
| `BasePath: string` | `string` | `__property UnicodeString BasePath;` | URL prefix the endpoint owns, for example /reports. |
| `CacheSize: Integer` | `Integer` | `__property int CacheSize;` | Prepared parameter sets kept per report; 0 disables the cache. |
| `MaxParamLength: Integer` | `Integer` | `__property int MaxParamLength;` | Largest accepted query parameter value length. |
| `DefaultDPI: Integer` | `Integer` | `__property int DefaultDPI;` | DPI used and allowed for the PNG page route. |
| `MaxDPI: Integer` | `Integer` | `__property int MaxDPI;` | DPI used and allowed for the PNG page route. |
| `DesignerEnabled: Boolean` | `Boolean` | `__property bool DesignerEnabled;` | Enables the designer routes (schema, definition, preview) used by TsgcReportHTMLDesigner. |
| `MaxDefinitionSize: Integer` | `Integer` | `__property int MaxDefinitionSize;` | Largest accepted report definition body, in bytes. |
| `MaxPages: Integer` | `Integer` | `__property int MaxPages;` | Pages a request may prepare; 0 is no limit. A report with more pages is cancelled and the request is answered 503. |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` | Milliseconds a request may spend preparing its report; 0 is no limit. A longer preparation is cancelled and the request is answered 503. |
| `BaseFolder: string` | `string` | `__property UnicodeString BaseFolder;` | Root folder of the base definitions named by `"inheritsFrom"` in the definitions the endpoint receives. Empty: no file bases at all, bases resolve only through OnResolveBase. Names that leave the folder are rejected. See Report inheritance. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBeforePrepare: TsgcReportHTTPBeforePrepareEvent` | [TsgcReportHTTPBeforePrepareEvent](../types/TsgcReportHTTPBeforePrepareEvent.md) | `__property TsgcReportHTTPBeforePrepareEvent OnBeforePrepare;` | Fires before a report is prepared for a request; can validate or reject parameters (for example answer 403). It also receives the report parameter values of the request as `param.Name=value` lines, see Report parameters. |
| `OnBeforeSaveDefinition: TsgcReportHTTPBeforeSaveDefinitionEvent` | [TsgcReportHTTPBeforeSaveDefinitionEvent](../types/TsgcReportHTTPBeforeSaveDefinitionEvent.md) | `__property TsgcReportHTTPBeforeSaveDefinitionEvent OnBeforeSaveDefinition;` | Fires before a definition posted by the designer is saved. For an inherited report saved by the designer (`flat=1`) it receives the differences from the base, which is what to store. |
| `OnReportProgress: TsgcReportHTTPProgressEvent` | [TsgcReportHTTPProgressEvent](../types/TsgcReportHTTPProgressEvent.md) | `__property TsgcReportHTTPProgressEvent OnReportProgress;` | `procedure(Sender: TObject; const aName: string; aEngine: TsgcReportEngine; aPageCount, aRecordCount: Integer; var aCancel: Boolean)`. Called on the HTTP worker thread with the progress of the engine while a request prepares a report; set aCancel to True to cancel it and answer 503. |
| `OnResolveBase: TsgcReportResolveBaseEvent` | [TsgcReportResolveBaseEvent](../types/TsgcReportResolveBaseEvent.md) | `__property TsgcReportResolveBaseEvent OnResolveBase;` | `procedure(Sender: TObject; const aName, aReferrer: string; var aJSON, aKey: string; var aHandled: Boolean)`. Provides a base definition by name before the BaseFolder rules apply. Called on the HTTP worker thread with the endpoint as Sender. |

## Methods

Delphi

```pascal
procedure RegisterReport(const aName: string; aEngine: TsgcReportEngine);
procedure UnregisterReport(const aName: string);
function FindEngine(const aName: string): TsgcReportEngine;
function GetReportParameters(const aName: string; aList: TStrings): Boolean;
function GetReportParameterForm(const aName: string; aParameters: TsgcReportParameters; aValues: TStrings): Boolean;
procedure ClearCache(const aName: string = '');
function GetReportPath(const aName: string): string;
function HandleRequest(ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo): Boolean;
```

C++Builder

```cpp
void __fastcall RegisterReport(const UnicodeString aName, TsgcReportEngine * aEngine);
void __fastcall UnregisterReport(const UnicodeString aName);
TsgcReportEngine * __fastcall FindEngine(const UnicodeString aName);
bool __fastcall GetReportParameters(const UnicodeString aName, TStrings * aList);
bool __fastcall GetReportParameterForm(const UnicodeString aName, TsgcReportParameters * aParameters, TStrings * aValues);
void __fastcall ClearCache(const UnicodeString aName = '');
UnicodeString __fastcall GetReportPath(const UnicodeString aName);
bool __fastcall HandleRequest(TIdHTTPRequestInfo * ARequestInfo, TIdHTTPResponseInfo * AResponseInfo);
```

| Methods | Description |
| --- | --- |
| `RegisterReport` | Registers an engine under a name; the engine is not owned. aName: letters, digits, '_' and '-'. |
| `UnregisterReport` | Unregisters a report. |
| `FindEngine` | Looks up a registered engine. |
| `GetReportParameters` | Copies the engine Variables (Name=Value) of a report; False if unknown. |
| `GetReportParameterForm` | For a parameter form of your own: aParameters receives a copy of the report parameters whose Values hold the whole value list (value=caption lines, the records of the list data source included), and aValues the current values (Engine.ParameterValues, else the defaults) as Name=Value lines of invariant text. Runs under the lock of the report. False if the report is unknown. Raises ESgcReportParameterError on a definition error, for example a list data source that is not registered. |
| `ClearCache` | Discards the cached prepared pages of a report, or of every report when aName is empty. |
| `GetReportPath` | URL path of a report without extension, for example /reports/sales. |
| `HandleRequest` | Serves a request that belongs to BasePath and returns True; call from your own OnCommandGet when Server is not assigned. |

## Method details

### RegisterReport

Registers an engine under a name; the engine is not owned. aName: letters, digits, '_' and '-'.

```pascal
procedure RegisterReport(const aName: string; aEngine: TsgcReportEngine);
```

```cpp
void __fastcall RegisterReport(const UnicodeString aName, TsgcReportEngine * aEngine);
```

### UnregisterReport

Unregisters a report.

```pascal
procedure UnregisterReport(const aName: string);
```

```cpp
void __fastcall UnregisterReport(const UnicodeString aName);
```

### FindEngine

Looks up a registered engine.

```pascal
function FindEngine(const aName: string): TsgcReportEngine;
```

```cpp
TsgcReportEngine * __fastcall FindEngine(const UnicodeString aName);
```

**Returns:** TsgcReportEngine

### GetReportParameters

Copies the engine Variables (Name=Value) of a report; False if unknown.

```pascal
function GetReportParameters(const aName: string; aList: TStrings): Boolean;
```

```cpp
bool __fastcall GetReportParameters(const UnicodeString aName, TStrings * aList);
```

**Returns:** Boolean

### GetReportParameterForm

For a parameter form of your own: aParameters receives a copy of the report parameters whose Values hold the whole value list (value=caption lines, the records of the list data source included), and aValues the current values (Engine.ParameterValues, else the defaults) as Name=Value lines of invariant text. Runs under the lock of the report. False if the report is unknown. Raises ESgcReportParameterError on a definition error, for example a list data source that is not registered.

```pascal
function GetReportParameterForm(const aName: string; aParameters: TsgcReportParameters; aValues: TStrings): Boolean;
```

```cpp
bool __fastcall GetReportParameterForm(const UnicodeString aName, TsgcReportParameters * aParameters, TStrings * aValues);
```

**Returns:** Boolean

### ClearCache

Discards the cached prepared pages of a report, or of every report when aName is empty.

```pascal
procedure ClearCache(const aName: string = '');
```

```cpp
void __fastcall ClearCache(const UnicodeString aName = '');
```

### GetReportPath

URL path of a report without extension, for example /reports/sales.

```pascal
function GetReportPath(const aName: string): string;
```

```cpp
UnicodeString __fastcall GetReportPath(const UnicodeString aName);
```

**Returns:** string

### HandleRequest

Serves a request that belongs to BasePath and returns True; call from your own OnCommandGet when Server is not assigned.

```pascal
function HandleRequest(ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo): Boolean;
```

```cpp
bool __fastcall HandleRequest(TIdHTTPRequestInfo * ARequestInfo, TIdHTTPResponseInfo * AResponseInfo);
```

**Returns:** Boolean

