# TsgcVCLDashboardTile

kind: class
unit: sgcDashboard_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `DesignTile: Boolean (read-only)` | `Boolean` |
| `Dashboard: TsgcVCLDashboard (read-only)` | [TsgcVCLDashboard](./TsgcVCLDashboard.md) |
| `Title: string` | `string` |
| `ShowHeader: Boolean` | `Boolean` |
| `Col: Integer` | `Integer` |
| `Row: Integer` | `Integer` |
| `ColSpan: Integer` | `Integer` |
| `RowSpan: Integer` | `Integer` |
| `CompactCell: TsgcDashboardTileCell` | [TsgcDashboardTileCell](./TsgcDashboardTileCell.md) |
| `MediumCell: TsgcDashboardTileCell` | [TsgcDashboardTileCell](./TsgcDashboardTileCell.md) |
| `ParentTheme: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `Locked: Boolean` | `Boolean` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `Enabled: Boolean` | `Boolean` |
| `Hint: string` | `string` |
| `ParentShowHint: Boolean` | `Boolean` |
| `PopupMenu` |  |
| `ShowHint: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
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
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure SetBounds(aLeft, aTop, aWidth, aHeight: Integer);
function GetCell: TsgcDashboardCell;
procedure SetCell(const aCell: TsgcDashboardCell);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

