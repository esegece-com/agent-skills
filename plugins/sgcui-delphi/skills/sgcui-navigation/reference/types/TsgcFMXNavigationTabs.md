# TsgcFMXNavigationTabs

kind: class
unit: sgcNavigation_Tabs_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Model: TsgcNavigationTabsModel (read-only)` | [TsgcNavigationTabsModel](./TsgcNavigationTabsModel.md) |
| `Controller: TsgcNavigationTabsController (read-only)` | [TsgcNavigationTabsController](./TsgcNavigationTabsController.md) |
| `Tabs: TsgcNavigationTabs` | [TsgcNavigationTabs](./TsgcNavigationTabs.md) |
| `ActiveIndex: Integer` | `Integer` |
| `TabMinWidth: Integer` | `Integer` |
| `TabMaxWidth: Integer` | `Integer` |
| `TabSizing: TsgcNavigationTabSizing` | [TsgcNavigationTabSizing](./TsgcNavigationTabSizing.md) |
| `TabPosition: TsgcNavigationTabPosition` | [TsgcNavigationTabPosition](./TsgcNavigationTabPosition.md) |
| `TabTextOrientation: TsgcNavigationTabTextOrientation` | [TsgcNavigationTabTextOrientation](./TsgcNavigationTabTextOrientation.md) |
| `TabHeight: Integer` | `Integer` |
| `MultiLine: Boolean` | `Boolean` |
| `ShowNewButton: Boolean` | `Boolean` |
| `ShowListButton: Boolean` | `Boolean` |
| `CloseButtons: TsgcNavigationTabCloseButtons` | [TsgcNavigationTabCloseButtons](./TsgcNavigationTabCloseButtons.md) |
| `HandleCloseShortcuts: Boolean` | `Boolean` |
| `Images: TCustomImageList` | `TCustomImageList` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `ActiveTabFont: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) |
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
| `OnTabChange: TNotifyEvent` | `TNotifyEvent` |
| `OnTabChanging: TsgcNavigationTabChangingEvent` | [TsgcNavigationTabChangingEvent](./TsgcNavigationTabChangingEvent.md) |
| `OnTabClose: TsgcNavigationTabCloseEvent` | [TsgcNavigationTabCloseEvent](./TsgcNavigationTabCloseEvent.md) |
| `OnTabMoved: TsgcNavigationTabMovedEvent` | [TsgcNavigationTabMovedEvent](./TsgcNavigationTabMovedEvent.md) |
| `OnNewTab: TNotifyEvent` | `TNotifyEvent` |
| `OnTabTearOff: TsgcFMXNavigationTabTearOffEvent` | [TsgcFMXNavigationTabTearOffEvent](./TsgcFMXNavigationTabTearOffEvent.md) |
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
function SaveLayout: string;
function LoadLayout(const aJSON: string): Boolean;
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

