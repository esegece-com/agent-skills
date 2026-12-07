# TsgcGridHTML

unit: sgcGridWS_HTML

Add `sgcGridWS_HTML` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcGridWS_HTML

**Package:** sgcGridWS, on the SGC Grid palette.

**TsgcGridHTML** shows a grid on a web page through the TsgcHTMLComponent_Grid of sgcWebSockets. It maps the columns, the sort, the footer summaries and the value format rules of a TsgcVCLGrid, a TsgcFMXGrid or a bare TsgcGridData to the HTML grid, sends the rows one page at a time and pushes the changes of the data to the browsers. What the HTML grid cannot show is listed in Report. See Grid in the Browser.

This feature is part of the sgcGridWS bridge: the units need the sgcWebSockets sources or packages, with the sgcHTML pack, and the Community edition does not include it. The unit is empty on Android and iOS.

### Example

```pascal
uses
  Classes, SysUtils,
  sgcHTML_Component_Grid, sgcGrid_Data, sgcGridWS_HTML;

function PublishData(aOwner: TComponent; aData: TsgcGridData;
  aHTMLGrid: TsgcHTMLComponent_Grid): TsgcGridHTML;
begin
  // a headless grid filled by a service, paged on the server
  Result := TsgcGridHTML.Create(aOwner);
  Result.GridData := aData;
  Result.HTMLGrid := aHTMLGrid;
  Result.PageSize := 50;
  Result.RequestURL := '/grid';
  Result.Live := True;
  Result.Refresh;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `GridData: TsgcGridData` | [TsgcGridData](../types/TsgcGridData.md) | `__property TsgcGridData * GridData;` | Public. A data to show instead of a grid; it wins over Grid. Clear it before the data is freed. |
| `FormatRules: TsgcGridFormatRules (read-only)` | [TsgcGridFormatRules](../types/TsgcGridFormatRules.md) | `__property TsgcGridFormatRules * FormatRules /* read-only */;` | Public. The rules used when the source has no FormatRules of its own, such as a headless GridData. |
| `Report: TStrings (read-only)` | `TStrings` | `__property TStrings * Report /* read-only */;` | Public, read only. One line per item that the HTML grid cannot show. |
| `LayoutJSON: string` | `string` | `__property UnicodeString LayoutJSON;` | Public. Reads the layout of the source as JSON; writing it calls LoadLayout. |
| `PageCount: Integer (read-only)` | `Integer` | `__property int PageCount /* read-only */;` | Public, read only. The pages of the view, the page shown (1 based), the rows of the view and the pushes sent. |
| `CurrentPage: Integer (read-only)` | `Integer` | `__property int CurrentPage /* read-only */;` | Public, read only. The pages of the view, the page shown (1 based), the rows of the view and the pushes sent. |
| `TotalRows: Integer (read-only)` | `Integer` | `__property int TotalRows /* read-only */;` | Public, read only. The pages of the view, the page shown (1 based), the rows of the view and the pushes sent. |
| `PushCount: Integer (read-only)` | `Integer` | `__property int PushCount /* read-only */;` | Public, read only. The pages of the view, the page shown (1 based), the rows of the view and the pushes sent. |
| `Grid: TComponent` | `TComponent` | `__property TComponent * Grid;` | The source: a TsgcVCLGrid, a TsgcFMXGrid or any component that owns a TsgcGridData. |
| `HTMLGrid: TsgcHTMLComponent_Grid` | `TsgcHTMLComponent_Grid` | `__property TsgcHTMLComponent_Grid * HTMLGrid;` | The HTML grid that renders the page. Its OnGetCellHTML is chained while it is bound and restored afterwards. |
| `PageSize: Integer` | `Integer` | `__property int PageSize;` | The rows per page sent to the browser, at least 1. 50 by default. |
| `RequestURL: string` | `string` | `__property UnicodeString RequestURL;` | Set: the pager and the sort headers send their requests to this URL, and the rows are paged and sorted on the server. Empty (default): one static page sorted in the browser. |
| `Live: Boolean` | `Boolean` | `__property bool Live;` | Listens to the data and raises OnLivePush for every change of the current page. False by default. |
| `MaxPushesPerSecond: Integer` | `Integer` | `__property int MaxPushesPerSecond;` | The most pushes per second, 4 by default; 0 removes the limit. Changes inside the interval are merged into the next push. |
| `RightToLeft: Boolean` | `Boolean` | `__property bool RightToLeft;` | Shows the grid right to left. A source grid whose BiDiMode is not bdLeftToRight is shown right to left too. False by default. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnLivePush: TsgcGridHTMLPushEvent` | [TsgcGridHTMLPushEvent](../types/TsgcGridHTMLPushEvent.md) | `__property TsgcGridHTMLPushEvent OnLivePush;` | (Sender, aHTML, aFullGrid). Out of band htmx markup to send to the browsers, for example with BroadcastFragment of a TsgcHTMX_Engine_Server. aFullGrid is True when it replaces the whole grid and False when it replaces the changed rows only. |

## Methods

Delphi

```pascal
function ResolveGridData: TsgcGridData;
procedure Refresh;
procedure LoadPage(aPage: Integer);
function ApplyRequest(aParams: TStrings): Boolean;
function LoadLayout(const aJSON: string): Boolean;
function GetHTML: string;
function ProcessLive: Boolean;
```

C++Builder

```cpp
TsgcGridData * __fastcall ResolveGridData();
void __fastcall Refresh();
void __fastcall LoadPage(int aPage);
bool __fastcall ApplyRequest(TStrings * aParams);
bool __fastcall LoadLayout(const UnicodeString aJSON);
UnicodeString __fastcall GetHTML();
bool __fastcall ProcessLive();
```

| Methods | Description |
| --- | --- |
| `ResolveGridData` | GridData when assigned, else the data of Grid. |
| `Refresh` | Maps the columns, the sort, the summaries and the rules again and reloads the page. Sets the TableID of the HTML grid to the name of the bridge, or sgcgrid, when it is empty. |
| `LoadPage` | Shows a page, 1 based and clamped. |
| `ApplyRequest` | Applies the page and sort parameters of a request. sort is Field, -Field or a list such as Field:asc,Other:desc; only fields of visible columns are accepted. The sort is set on the columns, so the bound grid is sorted too. |
| `LoadLayout` | Applies a layout saved by the desktop grid to the columns of the source; its frozen and footer options replace those of the grid. False, and nothing changed, for an invalid layout. |
| `GetHTML` | The markup of the grid, inside a div whose id is the TableID followed by -live, the target of the live pushes. |
| `ProcessLive` | Sends a merged change once its interval has passed. Call it from a timer. True when it pushed. |

## Method details

### ResolveGridData

GridData when assigned, else the data of Grid.

```pascal
function ResolveGridData: TsgcGridData;
```

```cpp
TsgcGridData * __fastcall ResolveGridData();
```

**Returns:** TsgcGridData

### Refresh

Maps the columns, the sort, the summaries and the rules again and reloads the page. Sets the TableID of the HTML grid to the name of the bridge, or sgcgrid, when it is empty.

```pascal
procedure Refresh;
```

```cpp
void __fastcall Refresh();
```

### LoadPage

Shows a page, 1 based and clamped.

```pascal
procedure LoadPage(aPage: Integer);
```

```cpp
void __fastcall LoadPage(int aPage);
```

### ApplyRequest

Applies the page and sort parameters of a request. sort is Field, -Field or a list such as Field:asc,Other:desc; only fields of visible columns are accepted. The sort is set on the columns, so the bound grid is sorted too.

```pascal
function ApplyRequest(aParams: TStrings): Boolean;
```

```cpp
bool __fastcall ApplyRequest(TStrings * aParams);
```

**Returns:** Boolean

### LoadLayout

Applies a layout saved by the desktop grid to the columns of the source; its frozen and footer options replace those of the grid. False, and nothing changed, for an invalid layout.

```pascal
function LoadLayout(const aJSON: string): Boolean;
```

```cpp
bool __fastcall LoadLayout(const UnicodeString aJSON);
```

**Returns:** Boolean

### GetHTML

The markup of the grid, inside a div whose id is the TableID followed by -live, the target of the live pushes.

```pascal
function GetHTML: string;
```

```cpp
UnicodeString __fastcall GetHTML();
```

**Returns:** string

### ProcessLive

Sends a merged change once its interval has passed. Call it from a timer. True when it pushed.

```pascal
function ProcessLive: Boolean;
```

```cpp
bool __fastcall ProcessLive();
```

**Returns:** Boolean

