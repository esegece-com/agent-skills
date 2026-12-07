# TsgcGridHTML

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid.sgcHTML
host: none (model, shared by every host)
delphi: TsgcGridHTML (unit sgcGridWS_HTML)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcGridWS_HTML

**Package:** sgcGridWS, on the SGC Grid palette.

**TsgcGridHTML** shows a grid on a web page through the TsgcHTMLComponent_Grid of sgcWebSockets. It maps the columns, the sort, the footer summaries and the value format rules of a TsgcVCLGrid, a TsgcFMXGrid or a bare TsgcGridData to the HTML grid, sends the rows one page at a time and pushes the changes of the data to the browsers. What the HTML grid cannot show is listed in Report. See Grid in the Browser.

This feature is part of the sgcGridWS bridge: the units need the sgcWebSockets sources or packages, with the sgcHTML pack, and the Community edition does not include it. The unit is empty on Android and iOS.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int CurrentPage { get; }` | `int` | Public, read only. The pages of the view, the page shown (1 based), the rows of the view and the pushes sent. |
| `TsgcGridFormatRules FormatRules { get; }` | [TsgcGridFormatRules](../types/TsgcGridFormatRules.md) | Public. The rules used when the source has no FormatRules of its own, such as a headless GridData. |
| `object Grid { get; set; }` | `object` | The source: a TsgcVCLGrid, a TsgcFMXGrid or any component that owns a TsgcGridData. |
| `TsgcGridData GridData { get; set; }` | [TsgcGridData](../types/TsgcGridData.md) | Public. A data to show instead of a grid; it wins over Grid. Clear it before the data is freed. |
| `TsgcHTMLComponent_Grid HTMLGrid { get; set; }` | `TsgcHTMLComponent_Grid` | The HTML grid that renders the page. Its OnGetCellHTML is chained while it is bound and restored afterwards. |
| `string LayoutJSON { get; set; }` | `string` | Public. Reads the layout of the source as JSON; writing it calls LoadLayout. |
| `bool Live { get; set; }` | `bool` | Listens to the data and raises OnLivePush for every change of the current page. False by default. |
| `int MaxPushesPerSecond { get; set; }` | `int` | The most pushes per second, 4 by default; 0 removes the limit. Changes inside the interval are merged into the next push. |
| `string Name { get; set; }` | `string` | |
| `TsgcGridHTMLPushEvent OnLivePush { get; set; }` | [TsgcGridHTMLPushEvent](../types/TsgcGridHTMLPushEvent.md) | (Sender, aHTML, aFullGrid). Out of band htmx markup to send to the browsers, for example with BroadcastFragment of a TsgcHTMX_Engine_Server. aFullGrid is True when it replaces the whole grid and False when it replaces the changed rows only. |
| `int PageCount { get; }` | `int` | Public, read only. The pages of the view, the page shown (1 based), the rows of the view and the pushes sent. |
| `int PageSize { get; set; }` | `int` | The rows per page sent to the browser, at least 1. 50 by default. |
| `int PushCount { get; }` | `int` | Public, read only. The pages of the view, the page shown (1 based), the rows of the view and the pushes sent. |
| `List<string> Report { get; }` | `List<string>` | Public, read only. One line per item that the HTML grid cannot show. |
| `string RequestURL { get; set; }` | `string` | Set: the pager and the sort headers send their requests to this URL, and the rows are paged and sorted on the server. Empty (default): one static page sorted in the browser. |
| `bool RightToLeft { get; set; }` | `bool` | Shows the grid right to left. A source grid whose BiDiMode is not bdLeftToRight is shown right to left too. False by default. |
| `int TotalRows { get; }` | `int` | Public, read only. The pages of the view, the page shown (1 based), the rows of the view and the pushes sent. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool ApplyRequest(NameValueCollection aParams)` | `bool` | Applies the page and sort parameters of a request. sort is Field, -Field or a list such as Field:asc,Other:desc; only fields of visible columns are accepted. The sort is set on the columns, so the bound grid is sorted too. |
| `bool ApplyRequest(IDictionary<string, string> aParams)` | `bool` | Applies the page and sort parameters of a request. sort is Field, -Field or a list such as Field:asc,Other:desc; only fields of visible columns are accepted. The sort is set on the columns, so the bound grid is sorted too. |
| `void Dispose()` | `void` | |
| `string GetHTML()` | `string` | The markup of the grid, inside a div whose id is the TableID followed by -live, the target of the live pushes. |
| `bool LoadLayout(string aJSON)` | `bool` | Applies a layout saved by the desktop grid to the columns of the source; its frozen and footer options replace those of the grid. False, and nothing changed, for an invalid layout. |
| `void LoadPage(int aPage)` | `void` | Shows a page, 1 based and clamped. |
| `bool ProcessLive()` | `bool` | Sends a merged change once its interval has passed. Call it from a timer. True when it pushed. |
| `void Refresh()` | `void` | Maps the columns, the sort, the summaries and the rules again and reloads the page. Sets the TableID of the HTML grid to the name of the bridge, or sgcgrid, when it is empty. |
| `TsgcGridData ResolveGridData()` | [TsgcGridData](../types/TsgcGridData.md) | GridData when assigned, else the data of Grid. |

