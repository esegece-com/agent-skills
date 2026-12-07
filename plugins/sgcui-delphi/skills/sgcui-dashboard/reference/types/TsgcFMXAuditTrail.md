# TsgcFMXAuditTrail

kind: class
unit: sgcDashboard_Activity_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Model: TsgcDashboardActivityModel` | [TsgcDashboardActivityModel](./TsgcDashboardActivityModel.md) |
| `Title: string` | `string` |
| `Images: TCustomImageList` | `TCustomImageList` |
| `Compact: Boolean` | `Boolean` |
| `GroupByDay: Boolean` | `Boolean` |
| `TimeStyle: TsgcDashboardActivityTimeStyle` | [TsgcDashboardActivityTimeStyle](./TsgcDashboardActivityTimeStyle.md) |
| `TimeFormat: string` | `string` |
| `DayFormat: string` | `string` |
| `RelativeDays: Integer` | `Integer` |
| `FilterActorId: string` | `string` |
| `FilterVerbs: string` | `string` |
| `FilterObjectType: string` | `string` |
| `FilterText: string` | `string` |
| `AutoLoadOlder: Boolean` | `Boolean` |
| `ShowNewItemsHint: Boolean` | `Boolean` |
| `AnnounceNew: Boolean` | `Boolean` |
| `EmptyText: string` | `string` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `Columns: TsgcDashboardAuditColumns` | `TsgcDashboardAuditColumns` |
| `Striped: Boolean` | `Boolean` |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Enabled: Boolean` | `Boolean` |
| `Height` |  |
| `Margins` |  |
| `Opacity` |  |
| `PopupMenu` |  |
| `Position` |  |
| `Size` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `Width` |  |
| `Hint: string` | `string` |
| `ParentShowHint: Boolean` | `Boolean` |
| `ShowHint: Boolean` | `Boolean` |
| `View: TsgcDashboardActivityViewCore (read-only)` | [TsgcDashboardActivityViewCore](./TsgcDashboardActivityViewCore.md) |
| `SelectedItem: TsgcDashboardActivity` | [TsgcDashboardActivity](./TsgcDashboardActivity.md) |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnItemClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](./TsgcDashboardActivityItemEvent.md) |
| `OnItemDblClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](./TsgcDashboardActivityItemEvent.md) |
| `OnActorClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](./TsgcDashboardActivityItemEvent.md) |
| `OnObjectClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](./TsgcDashboardActivityItemEvent.md) |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` |
| `OnFilterItem: TsgcDashboardActivityFilterEvent` | [TsgcDashboardActivityFilterEvent](./TsgcDashboardActivityFilterEvent.md) |
| `OnExpandChange: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](./TsgcDashboardActivityItemEvent.md) |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure ScrollToItem(aItem: TsgcDashboardActivity);
procedure ScrollToNewest;
procedure ExpandAll;
procedure CollapseAll;
procedure Refresh;
procedure CopyToClipboard;
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

