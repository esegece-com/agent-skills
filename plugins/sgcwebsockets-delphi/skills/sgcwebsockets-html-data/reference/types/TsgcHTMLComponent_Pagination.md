# TsgcHTMLComponent_Pagination

kind: class
unit: sgcHTML_Component_Pagination

## Properties

| Delphi | Type |
| --- | --- |
| `CurrentPage: Integer` | `Integer` |
| `TotalPages: Integer` | `Integer` |
| `BaseURL: string` | `string` |
| `Size: TsgcHTMLPaginationSize` | [TsgcHTMLPaginationSize](./TsgcHTMLPaginationSize.md) |
| `ContentAlign: TsgcHTMLPaginationAlign` | [TsgcHTMLPaginationAlign](./TsgcHTMLPaginationAlign.md) |
| `ShowPrevNext: Boolean` | `Boolean` |
| `ShowFirstLast: Boolean` | `Boolean` |
| `MaxVisible: Integer` | `Integer` |
| `PaginationID: string` | `string` |
| `TotalItems: Integer` | `Integer` |
| `PageSize: Integer` | `Integer` |
| `HTMXGet: string` | `string` |
| `HTMXTarget: string` | `string` |
| `HTMXInclude: string` | `string` |
| `HTML: string (read-only)` | `string` |
| `ColumnWidthSet: Boolean (read-only)` | `Boolean` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](./TsgcHTMLPageBuilder.md) |
| `Section: string` | `string` |
| `SectionTitle: string` | `string` |
| `SectionOrder: Integer` | `Integer` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](./TsgcHTMLColWidth.md) |
| `RowGroup: Integer` | `Integer` |
| `ComponentVisible: Boolean` | `Boolean` |
| `DataSource: TDataSource` | `TDataSource` |
| `DataAutoRefresh: Boolean` | `Boolean` |
| `HTMXEngine: TComponent` | `TComponent` |
| `ElementID: string` | `string` |
| `CSSClass: string` | `string` |
| `Style: string` | `string` |
| `Attributes: string` | `string` |
| `Slot: string` | `string` |
| `AriaLabel: string` | `string` |
| `AriaRole: string` | `string` |
| `AriaDescribedBy: string` | `string` |
| `Left` |  |
| `Top` |  |
| `Width` |  |
| `Height` |  |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `Hint: string` | `string` |
| `ShowHint: Boolean` | `Boolean` |
| `PopupMenu` |  |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

