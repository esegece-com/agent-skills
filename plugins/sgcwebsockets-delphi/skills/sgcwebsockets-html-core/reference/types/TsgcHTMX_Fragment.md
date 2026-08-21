# TsgcHTMX_Fragment

kind: class
unit: sgcHTMX_Fragment

## Properties

| Delphi | Type |
| --- | --- |
| `TargetID: string` | `string` |
| `SwapMode: TsgcHTMXSwapMode` | [TsgcHTMXSwapMode](./TsgcHTMXSwapMode.md) |
| `SwapOOB: Boolean` | `Boolean` |
| `Content: string` | `string` |
| `Tag: string` | `string` |
| `CSSID: string` | `string` |
| `CSSClass: string` | `string` |
| `HTML: string (read-only)` | `string` |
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
| `Left` |  |
| `Top` |  |
| `Width` |  |
| `Height` |  |
| `Align` |  |
| `Anchors` |  |
| `Constraints` |  |
| `Hint` |  |
| `ShowHint` |  |
| `PopupMenu` |  |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` |
| `OnClick: string` | `string` |
| `OnDblClick` |  |

## Methods

```pascal
function GetOOBFragment: string;
```

