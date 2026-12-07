# TsgcReportHTMLViewer

unit: sgcReports_HTML_Viewer

Add `sgcReports_HTML_Viewer` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_HTML_Viewer (package sgcReportsHTML)

Browser viewer for a report served by a TsgcReportHTTPEndpoint: page navigation, a parameter form and download links, embedded in an sgcHTML page. With Interactive it also expands and collapses groups, sorts columns, follows links to other reports and keeps the parameters in a panel beside the page. Descends from `TsgcHTMLComponent`.

### Parameter form

The form shows the report parameters in the order of the report, then the inputs of the Variables as before. The label is the Caption of the parameter, or its Name, with " *" when it is Required. The inputs are named `param.` and the parameter name, so the page and image requests send them to the endpoint. The form is filled with Engine.ParameterValues, else with the defaults (TsgcReportHTTPEndpoint.GetReportParameterForm).

| Parameter | Input |
| --- | --- |
| A value list (Values or ListSourceName), one value | A select, with an empty first option when the parameter is not Required or has no current value. |
| A value list, MultiValue | A select multiple. |
| MultiValue without a value list | A textarea, one value per line. |
| rpdtBoolean | A checkbox, which sends true or false. |
| rpdtInteger, rpdtFloat | A number input (any step for a float). |
| rpdtDate, rpdtDateTime | A date input, a datetime-local input. |
| rpdtString | A text input. |

- A select multiple and a textarea send one key per value, and one empty key when there is none, so "no value" overrides a default.
- A 400 answer of the endpoint shows the text of the server, for example `Parameter "Customer" is required`.
- When a required parameter has no value, the viewer does not load a page at start and shows "Enter the report parameters and press Apply.".
- A report with a definition error, for example a list data source that is not registered, shows the form without the parameter inputs; the endpoint answers the error when the report loads.

A report without parameters gets the same page as before.

### Interactive mode

With Interactive True the viewer writes a different page. The toolbar gets a Back button, hidden until a report link is followed, and a Parameters button that shows and hides the panel. The parameters move from the form above the page to a panel placed by ParametersPosition. The page image gets a layer of buttons and links: toggles for drill down groups, sort headers, links, anchor jumps and report links, in reading order. The script reads these clickable areas from the endpoint route `page/{n}.json` and sends the state with the view keys, so the server prepares every change. The texts are English, and no text reaches the page as HTML.

Interactive False (default) writes the classic page byte for byte. See How To: Use the Interactive Web Viewer for the report settings, the behaviour, the keyboard and screen reader support and the view keys.

```pascal
reportViewer.Endpoint := reportEndpoint;
reportViewer.ReportName := 'sales';
reportViewer.Interactive := True;
// the parameter panel beside the page, at the start side
reportViewer.ParametersPosition := rvppStart;
```

### Example

```pascal
reportViewer.Endpoint := reportEndpoint;
reportViewer.ReportName := 'sales';
reportViewer.ShowParameters := True;
```

See How to: serve reports over HTTP, which hosts the viewer at "/" next to the endpoint at "/reports".

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Endpoint: TsgcReportHTTPEndpoint` | [TsgcReportHTTPEndpoint](../types/TsgcReportHTTPEndpoint.md) | `__property TsgcReportHTTPEndpoint * Endpoint;` | The endpoint the viewer reads report routes from. |
| `ReportName: string` | `string` | `__property UnicodeString ReportName;` | Name of the report to show, as registered on the endpoint. |
| `DPI: Integer` | `Integer` | `__property int DPI;` | DPI used for the page images. |
| `ShowParameters: Boolean` | `Boolean` | `__property bool ShowParameters;` | Shows an input form for the report parameters and the engine Variables. See Parameter form. |
| `ShowToolbar: Boolean` | `Boolean` | `__property bool ShowToolbar;` | Shows page navigation and download links. |
| `Interactive: Boolean` | `Boolean` | `__property bool Interactive;` | Drill down groups, sortable columns, keyboard reachable links, drill through to other reports with Back and a parameter panel. False keeps the classic viewer unchanged. See Interactive mode. |
| `ParametersPosition: TsgcReportHTMLViewerParametersPosition` | [TsgcReportHTMLViewerParametersPosition](../types/TsgcReportHTMLViewerParametersPosition.md) | `__property TsgcReportHTMLViewerParametersPosition ParametersPosition;` | Where the parameter panel sits when Interactive is True: rvppTop above the page, rvppStart beside it at the start side (left, right in a right to left report), rvppEnd at the end side. |

