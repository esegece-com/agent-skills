# TsgcFMXDashboardTile

kind: class
unit: sgcDashboard_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Dashboard: TsgcFMXDashboard (read-only)` | [TsgcFMXDashboard](./TsgcFMXDashboard.md) |
| `RuntimeCreated: Boolean (read-only)` | `Boolean` |
| `CompactCell: TsgcDashboardTileCell` | [TsgcDashboardTileCell](./TsgcDashboardTileCell.md) |
| `MediumCell: TsgcDashboardTileCell` | [TsgcDashboardTileCell](./TsgcDashboardTileCell.md) |
| `Title: string` | `string` |
| `ShowHeader: Boolean` | `Boolean` |
| `ContentPadding: Integer` | `Integer` |
| `Col: Integer` | `Integer` |
| `Row: Integer` | `Integer` |
| `ColSpan: Integer` | `Integer` |
| `RowSpan: Integer` | `Integer` |
| `ParentTheme: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `Anchors: TAnchors` | `TAnchors` |
| `ClipChildren: Boolean` | `Boolean` |
| `ClipParent: Boolean` | `Boolean` |
| `Cursor: TCursor` | `TCursor` |
| `Enabled: Boolean` | `Boolean` |
| `Locked: Boolean` | `Boolean` |
| `Height` |  |
| `Hint: string` | `string` |
| `HitTest` |  |
| `Padding` |  |
| `Opacity` |  |
| `Margins` |  |
| `PopupMenu` |  |
| `Position` |  |
| `Size` |  |
| `Visible: Boolean` | `Boolean` |
| `Width` |  |
| `ParentShowHint: Boolean` | `Boolean` |
| `ShowHint: Boolean` | `Boolean` |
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
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` |
| `OnPainting` |  |
| `OnPaint` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |
| `OnResized` |  |

## Methods

```pascal
function GetCell: TsgcDashboardCell;
procedure SetCell(const aCell: TsgcDashboardCell);
function GetBreakpointCell(aBreakpoint: TsgcDashboardBreakpoint) : TsgcDashboardTileCell;
class function DetectPixelOrder(var aData: TBitmapData) : TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

