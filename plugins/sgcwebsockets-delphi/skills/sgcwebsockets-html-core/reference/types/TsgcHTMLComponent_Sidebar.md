# TsgcHTMLComponent_Sidebar

kind: class
unit: sgcHTML_Component_Sidebar

## Properties

| Delphi | Type |
| --- | --- |
| `Items: TsgcHTMLSidebarItems` | [TsgcHTMLSidebarItems](./TsgcHTMLSidebarItems.md) |
| `Brand: string` | `string` |
| `BrandHref: string` | `string` |
| `CSSWidth: string` | `string` |
| `Dark: Boolean` | `Boolean` |
| `Fixed: Boolean` | `Boolean` |
| `SidebarID: string` | `string` |
| `CSSClass: string` | `string` |
| `FooterHTML: string` | `string` |
| `FooterText: string` | `string` |
| `Responsive: Boolean` | `Boolean` |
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
function GetToggleButtonHTML: string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

