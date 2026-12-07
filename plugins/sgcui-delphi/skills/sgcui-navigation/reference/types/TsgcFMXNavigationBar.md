# TsgcFMXNavigationBar

kind: class
unit: sgcNavigation_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Model: TsgcNavigationModel (read-only)` | [TsgcNavigationModel](./TsgcNavigationModel.md) |
| `ScrollY: Integer (read-only)` | `Integer` |
| `Items: TsgcNavigationItems` | [TsgcNavigationItems](./TsgcNavigationItems.md) |
| `Mode: TsgcNavigationMode` | [TsgcNavigationMode](./TsgcNavigationMode.md) |
| `Collapsed: Boolean` | `Boolean` |
| `ExpandedWidth: Integer` | `Integer` |
| `CollapsedWidth: Integer` | `Integer` |
| `ItemHeight: Integer` | `Integer` |
| `GroupHeight: Integer` | `Integer` |
| `Indent: Integer` | `Integer` |
| `AllowMultiExpand: Boolean` | `Boolean` |
| `SelectedIndex: Integer` | `Integer` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `Images: TCustomImageList` | `TCustomImageList` |
| `Filter: string` | `string` |
| `FilterMode: TsgcNavigationFilterMode` | [TsgcNavigationFilterMode](./TsgcNavigationFilterMode.md) |
| `ShowSearch: Boolean` | `Boolean` |
| `SearchPlaceholder: string` | `string` |
| `AnimateCollapse: Boolean` | `Boolean` |
| `ShowMenuButton: Boolean` | `Boolean` |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `CanFocus` |  |
| `ClipChildren: Boolean` | `Boolean` |
| `ClipParent: Boolean` | `Boolean` |
| `Cursor: TCursor` | `TCursor` |
| `Enabled: Boolean` | `Boolean` |
| `Locked: Boolean` | `Boolean` |
| `Height` |  |
| `HitTest` |  |
| `Padding` |  |
| `Opacity` |  |
| `Margins` |  |
| `PopupMenu` |  |
| `Position` |  |
| `Size` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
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
| `OnItemClick: TsgcNavigationItemEvent` | [TsgcNavigationItemEvent](./TsgcNavigationItemEvent.md) |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` |
| `OnCollapsedChange: TNotifyEvent` | `TNotifyEvent` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |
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
procedure InitiateAction;
function ItemAtPos(X, Y: Single): Integer;
function ItemAtPos(X, Y: Single; out aPart: TsgcNavigationPart): Integer;
function ItemRect(aIndex: Integer): TRectF;
procedure ScrollIntoView(aIndex: Integer);
function CommandCount: Integer;
function GetCommand(aIndex: Integer; var aInfo: TsgcUICommandInfo): Boolean;
function GetCommandImage(aIndex: Integer; out aImage: TsgcUIImage): Boolean;
function ExecuteCommand(aIndex: Integer): Boolean;
procedure UpdateCommands;
procedure RegisterChanges(aLink: TsgcFMXNavigationBarChangeLink);
procedure UnRegisterChanges(aLink: TsgcFMXNavigationBarChangeLink);
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

