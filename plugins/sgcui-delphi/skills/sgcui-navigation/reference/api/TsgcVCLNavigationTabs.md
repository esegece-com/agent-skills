# TsgcVCLNavigationTabs

unit: sgcNavigation_Tabs_VCL

Add `sgcNavigation_Tabs_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Model: TsgcNavigationTabsModel (read-only)` | [TsgcNavigationTabsModel](../types/TsgcNavigationTabsModel.md) | `__property TsgcNavigationTabsModel * Model /* read-only */;` |
| `Controller: TsgcNavigationTabsController (read-only)` | [TsgcNavigationTabsController](../types/TsgcNavigationTabsController.md) | `__property TsgcNavigationTabsController * Controller /* read-only */;` |
| `ListMenu: TPopupMenu (read-only)` | `TPopupMenu` | `__property TPopupMenu * ListMenu /* read-only */;` |
| `Tabs: TsgcNavigationTabs` | [TsgcNavigationTabs](../types/TsgcNavigationTabs.md) | `__property TsgcNavigationTabs * Tabs;` |
| `ActiveIndex: Integer` | `Integer` | `__property int ActiveIndex;` |
| `TabMinWidth: Integer` | `Integer` | `__property int TabMinWidth;` |
| `TabMaxWidth: Integer` | `Integer` | `__property int TabMaxWidth;` |
| `TabSizing: TsgcNavigationTabSizing` | [TsgcNavigationTabSizing](../types/TsgcNavigationTabSizing.md) | `__property TsgcNavigationTabSizing TabSizing;` |
| `ShowNewButton: Boolean` | `Boolean` | `__property bool ShowNewButton;` |
| `ShowListButton: Boolean` | `Boolean` | `__property bool ShowListButton;` |
| `CloseButtons: TsgcNavigationTabCloseButtons` | [TsgcNavigationTabCloseButtons](../types/TsgcNavigationTabCloseButtons.md) | `__property TsgcNavigationTabCloseButtons CloseButtons;` |
| `HandleCloseShortcuts: Boolean` | `Boolean` | `__property bool HandleCloseShortcuts;` |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnTabChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnTabChange;` |
| `OnTabClose: TsgcNavigationTabCloseEvent` | [TsgcNavigationTabCloseEvent](../types/TsgcNavigationTabCloseEvent.md) | `__property TsgcNavigationTabCloseEvent OnTabClose;` |
| `OnTabMoved: TsgcNavigationTabMovedEvent` | [TsgcNavigationTabMovedEvent](../types/TsgcNavigationTabMovedEvent.md) | `__property TsgcNavigationTabMovedEvent OnTabMoved;` |
| `OnNewTab: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnNewTab;` |
| `OnTabTearOff: TsgcVCLNavigationTabTearOffEvent` | [TsgcVCLNavigationTabTearOffEvent](../types/TsgcVCLNavigationTabTearOffEvent.md) | `__property TsgcVCLNavigationTabTearOffEvent OnTabTearOff;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |

## Methods

Delphi

```pascal
function SaveLayout: string;
function LoadLayout(const aJSON: string): Boolean;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
UnicodeString __fastcall SaveLayout();
bool __fastcall LoadLayout(const UnicodeString aJSON);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

