# TsgcNavigationTabsModel

kind: class
unit: sgcNavigation_Tabs

## Overview

**Unit:** sgcNavigation_Tabs

**TsgcNavigationTabsModel** is the framework neutral tab strip: the tabs, the sizing, the layout, the hit test and the tab actions with their events. **TsgcNavigationTabsController** in the same unit holds the mouse and keyboard rules of every host, the drag reorder and the tear-off. The VCL, FireMonkey, WinForms, WPF and Avalonia strips own one model each and only forward input and paint, so the rules are the same everywhere. sgcNavigation_Tabs_Render paints a model on any sgcUICore canvas and sgcNavigation_Tabs_Access exposes it to screen readers. The model is used from the main thread.

**Events**

OnChange (any change, used by the hosts to repaint), OnTabChange, OnTabClose, OnTabMoved, OnNewTab and OnTabTearOff(Sender, aIndex, aX, aY), where aX and aY are client device pixels. The hosts map the point to the screen before they fire their own OnTabTearOff.

OnTabChanging(Sender, aOldIndex, aNewIndex, var aAllow) is fired by SelectTab before another tab becomes active. Set aAllow to False to keep the active tab. Assigning ActiveIndex, CloseTab, Assign and LoadLayout do not fire it.

### Controller

**TsgcNavigationTabsController**.Create(aModel, aHost) takes an IsgcNavigationTabsHost (ShowList, Invalidate, NotifyAcc, CaptureMouse, TearOff), or nil for no visual requests. MouseDown, MouseMove, MouseUp and MouseLeave take device pixels, KeyDown(aKey, aShift, aRightToLeft) takes a TsgcNavigationTabKey, CancelDrag ends a drag without moving, and HandleCloseShortcuts turns on Ctrl+W and Ctrl+F4. A drag starts after the pointer moved 4 logical pixels, and a tab dragged 24 logical pixels above or below the strip is torn off.

### Example

```pascal
uses
  SysUtils, sgcUICore_Theme, sgcNavigation_Tabs;

procedure TestTabs;
var
  oModel: TsgcNavigationTabsModel;
  oHit: TsgcNavigationTabHit;
begin
  oModel := TsgcNavigationTabsModel.Create;
  try
    oModel.Tabs.AddTab('Orders', 'O');
    oModel.Tabs.AddTab('Customers', 'C');
    oModel.SelectTab(0);
    oModel.Layout(600, 36);
    oHit := oModel.HitTest(20, 18);
    if oHit.Kind = tkTab then
      WriteLn('Tab ', oModel.Tabs[oHit.Index].Caption);
  finally
    oModel.Free;
  end;
end;
```

### Tab position and rotated text

Layout, HitTest and the renderer work in a strip space of StripLength by StripThickness device pixels, where the tabs run along x from 0 and the page side is the bottom edge. BoundsRect, CloseRect and the rectangles of the buttons are in strip space. The client space is the size given to Layout, and StripToClientRect, ClientToStripRect and ClientToStripPoint map between them. ntpTop uses the same space for both. ntpBottom flips the strip vertically, ntpLeft transposes it so the page side is the right edge, and ntpRight rotates it by 90 degrees so the page side is the left edge. On the side strips the first tab is at the top. With ntoHorizontal the side tabs are stacked, each TabHeight long and as wide as the strip, and TabSizing, TabMinWidth and TabMaxWidth are ignored. With ntoVertical the strip keeps its single row geometry and the content of a tab is rotated with it.

### Several rows of tabs

With MultiLine on ntpTop, ntpBottom and a rotated side strip, the tabs that do not fit wrap into rows instead of scrolling. There are no scroll buttons, ScrollOffset stays 0 and EnsureVisible does not scroll. The rows run across the thickness, every row TabHeight logical pixels thick, and keep the order of the tabs. Row 0 is the farthest from the page. A strip thicker than RequiredThickness leaves the far side empty and a thinner one hides the first rows, so the hosts size the strip with RequiredThickness. RowCount and RowRect describe the rows of the last Layout.

### Tab colours and the active tab font

The Color of a tab is its background, and the renderer paints the caption and the marks of a coloured tab with a contrast colour. ActiveTabFont is the font of the active caption, and Layout measures the active caption with it. GetTabFont returns the font the renderer uses for a tab. High contrast ignores both colours.

### Cancelling a tab change

SelectTab fires OnTabChanging before another tab becomes active, for a click, a key, the list menu and an accessibility client. When the handler sets aAllow to False, SelectTab returns False and the active tab, the focus and the scroll offset do not change.

```pascal
uses
  SysUtils, sgcUICore_Theme, sgcNavigation_Tabs;

procedure TestSideTabs;
var
  oModel: TsgcNavigationTabsModel;
  vRect: TsgcUIRect;
  vThickness: Integer;
begin
  oModel := TsgcNavigationTabsModel.Create;
  try
    oModel.Tabs.AddTab('Orders');
    oModel.Tabs.AddTab('Customers');
    oModel.Tabs.AddTab('Invoices');

    // a rotated strip on the left, 36 pixels wide and 400 high
    oModel.TabPosition := ntpLeft;
    oModel.TabTextOrientation := ntoVertical;
    oModel.Layout(36, 400);
    vRect := oModel.StripToClientRect(oModel.Tabs[1].BoundsRect);
    WriteLn(Format('Customers from y %.0f to %.0f', [vRect.Top, vRect.Bottom]));

    // rows of tabs on the top of a page 200 pixels wide
    oModel.TabPosition := ntpTop;
    oModel.MultiLine := True;
    vThickness := oModel.RequiredThickness(200);
    oModel.Layout(200, vThickness);
    WriteLn('Rows ', oModel.RowCount);
  finally
    oModel.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `HotIndex: Integer (read-only)` | `Integer` | The interaction state set by the controller and painted by the renderer. |
| `HotKind: TsgcNavigationTabHitKind (read-only)` | [TsgcNavigationTabHitKind](./TsgcNavigationTabHitKind.md) | The interaction state set by the controller and painted by the renderer. |
| `PressedIndex: Integer (read-only)` | `Integer` | The interaction state set by the controller and painted by the renderer. |
| `PressedKind: TsgcNavigationTabHitKind (read-only)` | [TsgcNavigationTabHitKind](./TsgcNavigationTabHitKind.md) | The interaction state set by the controller and painted by the renderer. |
| `FocusedIndex: Integer` | `Integer` | The tab the keyboard is on. |
| `ShowFocus: Boolean` | `Boolean` |  |
| `DragIndex: Integer (read-only)` | `Integer` | The interaction state set by the controller and painted by the renderer. |
| `InsertIndex: Integer (read-only)` | `Integer` | The interaction state set by the controller and painted by the renderer. |
| `ScrollOffset: Double` | `Double` | The scroll position of the unpinned tabs in logical pixels, clamped by Layout. |
| `Overflow: Boolean (read-only)` | `Boolean` | The tabs did not fit the strip in the last Layout, so the scroll buttons are shown. |
| `ViewLeft: Double (read-only)` | `Double` |  |
| `ViewRight: Double (read-only)` | `Double` |  |
| `NewRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | The buttons of the last Layout in device pixels, empty when not shown. |
| `ListRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | The buttons of the last Layout in device pixels, empty when not shown. |
| `ScrollLeftRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | The buttons of the last Layout in device pixels, empty when not shown. |
| `ScrollRightRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | The buttons of the last Layout in device pixels, empty when not shown. |
| `LayoutWidth: Integer (read-only)` | `Integer` |  |
| `LayoutHeight: Integer (read-only)` | `Integer` |  |
| `LayoutScale: Double (read-only)` | `Double` |  |
| `StripLength: Integer (read-only)` | `Integer` | The strip space of the last Layout in device pixels. The tabs run along StripLength and StripThickness is across: the height of the strip for ntpTop and ntpBottom, its width for ntpLeft and ntpRight. |
| `StripThickness: Integer (read-only)` | `Integer` | The strip space of the last Layout in device pixels. The tabs run along StripLength and StripThickness is across: the height of the strip for ntpTop and ntpBottom, its width for ntpLeft and ntpRight. |
| `LayoutPosition: TsgcNavigationTabPosition (read-only)` | [TsgcNavigationTabPosition](./TsgcNavigationTabPosition.md) | The TabPosition of the last Layout, whether it stacked the side tabs (ntoHorizontal), and whether the content of a tab runs against the strip (ntpLeft with ntoVertical). |
| `LayoutStacked: Boolean (read-only)` | `Boolean` | The TabPosition of the last Layout, whether it stacked the side tabs (ntoHorizontal), and whether the content of a tab runs against the strip (ntpLeft with ntoVertical). |
| `LayoutReversed: Boolean (read-only)` | `Boolean` | The TabPosition of the last Layout, whether it stacked the side tabs (ntoHorizontal), and whether the content of a tab runs against the strip (ntpLeft with ntoVertical). |
| `RowCount: Integer (read-only)` | `Integer` | The rows of the last Layout, 1 when MultiLine is False. |
| `Tabs: TsgcNavigationTabs` | [TsgcNavigationTabs](./TsgcNavigationTabs.md) | Published, see TsgcVCLNavigationTabs. |
| `ActiveIndex: Integer` | `Integer` | Published, see TsgcVCLNavigationTabs. |
| `TabMinWidth: Integer` | `Integer` | Published, see TsgcVCLNavigationTabs. |
| `TabMaxWidth: Integer` | `Integer` | Published, see TsgcVCLNavigationTabs. |
| `TabSizing: TsgcNavigationTabSizing` | [TsgcNavigationTabSizing](./TsgcNavigationTabSizing.md) | Published, see TsgcVCLNavigationTabs. |
| `ShowNewButton: Boolean` | `Boolean` | Published, see TsgcVCLNavigationTabs. |
| `ShowListButton: Boolean` | `Boolean` | Published, see TsgcVCLNavigationTabs. |
| `CloseButtons: TsgcNavigationTabCloseButtons` | [TsgcNavigationTabCloseButtons](./TsgcNavigationTabCloseButtons.md) | Published, see TsgcVCLNavigationTabs. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | Published, see TsgcVCLNavigationTabs. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | Published, see TsgcVCLNavigationTabs. |
| `ActiveTabFont: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) | Published, see TsgcVCLNavigationTabs. |
| `TabPosition: TsgcNavigationTabPosition` | [TsgcNavigationTabPosition](./TsgcNavigationTabPosition.md) | Published, see TsgcVCLNavigationTabs. |
| `TabTextOrientation: TsgcNavigationTabTextOrientation` | [TsgcNavigationTabTextOrientation](./TsgcNavigationTabTextOrientation.md) | Published, see TsgcVCLNavigationTabs. |
| `TabHeight: Integer` | `Integer` | Published, see TsgcVCLNavigationTabs. |
| `MultiLine: Boolean` | `Boolean` | Published, see TsgcVCLNavigationTabs. |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnTabChange: TNotifyEvent` | `TNotifyEvent` |
| `OnTabChanging: TsgcNavigationTabChangingEvent` | [TsgcNavigationTabChangingEvent](./TsgcNavigationTabChangingEvent.md) |
| `OnTabClose: TsgcNavigationTabCloseEvent` | [TsgcNavigationTabCloseEvent](./TsgcNavigationTabCloseEvent.md) |
| `OnTabMoved: TsgcNavigationTabMovedEvent` | [TsgcNavigationTabMovedEvent](./TsgcNavigationTabMovedEvent.md) |
| `OnNewTab: TNotifyEvent` | `TNotifyEvent` |
| `OnTabTearOff: TsgcNavigationTabTearOffEvent` | [TsgcNavigationTabTearOffEvent](./TsgcNavigationTabTearOffEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function GetNamePath: string;
procedure Layout(aWidth, aHeight: Integer; aScale: Double = 1; aCanvas: TsgcUICanvas = nil);
function HitTest(aX, aY: Double): TsgcNavigationTabHit;
function StripToClientRect(const aRect: TsgcUIRect): TsgcUIRect;
function ClientToStripRect(const aRect: TsgcUIRect): TsgcUIRect;
procedure ClientToStripPoint(var aX, aY: Double);
function PinnedCount: Integer;
function VisibleCount: Integer;
function ActiveTab: TsgcNavigationTab;
function IsCloseVisible(aIndex: Integer): Boolean;
function IsTabSelectable(aIndex: Integer): Boolean;
function NextTab(aIndex: Integer; aWrap: Boolean = False): Integer;
function PrevTab(aIndex: Integer; aWrap: Boolean = False): Integer;
function SelectTab(aIndex: Integer): Boolean;
function CloseTab(aIndex: Integer): Boolean;
function MoveTab(aFrom, aTo: Integer): Boolean;
procedure NewTab;
procedure TearOff(aIndex: Integer; aX, aY: Double);
function EnsureVisible(aIndex: Integer): Boolean;
function ScrollBy(aSteps: Integer): Boolean;
function MaxScrollOffset: Double;
function InsertionX: Double;
function InsertionRect: TsgcUIRect;
function RowRect(aRow: Integer): TsgcUIRect;
function RequiredThickness(aLength: Integer; aScale: Double = 1; aCanvas: TsgcUICanvas = nil): Integer;
procedure SetHot(aIndex: Integer; aKind: TsgcNavigationTabHitKind);
procedure SetPressed(aIndex: Integer; aKind: TsgcNavigationTabHitKind);
procedure SetDrag(aDragIndex, aInsertIndex: Integer);
function GetAccent: TsgcUIColor;
function GetTabFont(aIndex: Integer; aScale: Double = 1): TsgcUIFontStyle;
function SaveLayout: string;
function LoadLayout(const aJSON: string): Boolean;
```

| Methods | Description |
| --- | --- |
| `Layout` | Computes the tabs and buttons of a strip in device pixels. aCanvas measures the captions, nil uses an internal canvas with the embedded font. |
| `HitTest` | The part under a point: Kind is tkNone, tkTab, tkClose, tkNew, tkList, tkScrollLeft or tkScrollRight, and Index the tab of tkTab and tkClose. |
| `StripToClientRect` | Map a rectangle or a point between the strip space of the last Layout and the client space, the size given to Layout. HitTest and the controller take client points. |
| `ClientToStripRect` | Map a rectangle or a point between the strip space of the last Layout and the client space, the size given to Layout. HitTest and the controller take client points. |
| `ClientToStripPoint` | Map a rectangle or a point between the strip space of the last Layout and the client space, the size given to Layout. HitTest and the controller take client points. |
| `PinnedCount` | The active tab (nil when none), the number of pinned tabs and of visible tabs. |
| `VisibleCount` | The active tab (nil when none), the number of pinned tabs and of visible tabs. |
| `ActiveTab` | The active tab (nil when none), the number of pinned tabs and of visible tabs. |
| `NextTab` | The next or previous selectable tab, -1 when none. |
| `PrevTab` | The next or previous selectable tab, -1 when none. |
| `SelectTab` | Activates a tab as a click does and fires OnTabChange when it changed. OnTabChanging is fired first, and False is returned when it refuses. |
| `CloseTab` | Fires OnTabClose, deletes the tab, activates the next one (the previous one at the end) and fires OnTabChange. The Control is not freed. False when refused. |
| `MoveTab` | Moves a tab inside its block, so pinned tabs stay first, and fires OnTabMoved. |
| `NewTab` | Fires OnNewTab. |
| `TearOff` | Fires OnTabTearOff. Registered edition. |
| `EnsureVisible` | Scrolling of the unpinned tabs. |
| `ScrollBy` | Scrolling of the unpinned tabs. |
| `MaxScrollOffset` | Scrolling of the unpinned tabs. |
| `RowRect` | The band of a row of the last Layout in strip space. Row 0 is the farthest from the page. The whole strip for a single row. |
| `RequiredThickness` | The thickness in device pixels that shows every row of a strip aLength device pixels long: RowCount times TabHeight times aScale, one row when MultiLine is False. For stacked side tabs it is TabMaxWidth times aScale. The last Layout does not change. |
| `GetTabFont` | The caption font of a tab: ActiveTabFont for the active tab, the default font for the others. |
| `SaveLayout` | The order, the pinned state and the active tab as JSON, by Name. Registered edition. |
| `LoadLayout` | The order, the pinned state and the active tab as JSON, by Name. Registered edition. |

## Method details

### Layout

Computes the tabs and buttons of a strip in device pixels. aCanvas measures the captions, nil uses an internal canvas with the embedded font.

```pascal
procedure Layout(aWidth, aHeight: Integer; aScale: Double = 1; aCanvas: TsgcUICanvas = nil);
```

```cpp
void __fastcall Layout(int aWidth, int aHeight, double aScale = 1, TsgcUICanvas * aCanvas = nil);
```

### HitTest

The part under a point: Kind is tkNone, tkTab, tkClose, tkNew, tkList, tkScrollLeft or tkScrollRight, and Index the tab of tkTab and tkClose.

```pascal
function HitTest(aX, aY: Double): TsgcNavigationTabHit;
```

```cpp
TsgcNavigationTabHit __fastcall HitTest(double aX, double aY);
```

### StripToClientRect

Map a rectangle or a point between the strip space of the last Layout and the client space, the size given to Layout. HitTest and the controller take client points.

```pascal
function StripToClientRect(const aRect: TsgcUIRect): TsgcUIRect;
```

```cpp
TsgcUIRect __fastcall StripToClientRect(const TsgcUIRect &aRect);
```

### ClientToStripRect

Map a rectangle or a point between the strip space of the last Layout and the client space, the size given to Layout. HitTest and the controller take client points.

```pascal
function ClientToStripRect(const aRect: TsgcUIRect): TsgcUIRect;
```

```cpp
TsgcUIRect __fastcall ClientToStripRect(const TsgcUIRect &aRect);
```

### ClientToStripPoint

Map a rectangle or a point between the strip space of the last Layout and the client space, the size given to Layout. HitTest and the controller take client points.

```pascal
procedure ClientToStripPoint(var aX, aY: Double);
```

```cpp
void __fastcall ClientToStripPoint(double &aX, double &aY);
```

### PinnedCount

The active tab (nil when none), the number of pinned tabs and of visible tabs.

```pascal
function PinnedCount: Integer;
```

```cpp
int __fastcall PinnedCount();
```

### VisibleCount

The active tab (nil when none), the number of pinned tabs and of visible tabs.

```pascal
function VisibleCount: Integer;
```

```cpp
int __fastcall VisibleCount();
```

### ActiveTab

The active tab (nil when none), the number of pinned tabs and of visible tabs.

```pascal
function ActiveTab: TsgcNavigationTab;
```

```cpp
TsgcNavigationTab * __fastcall ActiveTab();
```

### NextTab

The next or previous selectable tab, -1 when none.

```pascal
function NextTab(aIndex: Integer; aWrap: Boolean = False): Integer;
```

```cpp
int __fastcall NextTab(int aIndex, bool aWrap = False);
```

### PrevTab

The next or previous selectable tab, -1 when none.

```pascal
function PrevTab(aIndex: Integer; aWrap: Boolean = False): Integer;
```

```cpp
int __fastcall PrevTab(int aIndex, bool aWrap = False);
```

### SelectTab

Activates a tab as a click does and fires OnTabChange when it changed. OnTabChanging is fired first, and False is returned when it refuses.

```pascal
function SelectTab(aIndex: Integer): Boolean;
```

```cpp
bool __fastcall SelectTab(int aIndex);
```

### CloseTab

Fires OnTabClose, deletes the tab, activates the next one (the previous one at the end) and fires OnTabChange. The Control is not freed. False when refused.

```pascal
function CloseTab(aIndex: Integer): Boolean;
```

```cpp
bool __fastcall CloseTab(int aIndex);
```

### MoveTab

Moves a tab inside its block, so pinned tabs stay first, and fires OnTabMoved.

```pascal
function MoveTab(aFrom, aTo: Integer): Boolean;
```

```cpp
bool __fastcall MoveTab(int aFrom, int aTo);
```

### NewTab

Fires OnNewTab.

```pascal
procedure NewTab;
```

```cpp
void __fastcall NewTab();
```

### TearOff

Fires OnTabTearOff. Registered edition.

```pascal
procedure TearOff(aIndex: Integer; aX, aY: Double);
```

```cpp
void __fastcall TearOff(int aIndex, double aX, double aY);
```

### EnsureVisible

Scrolling of the unpinned tabs.

```pascal
function EnsureVisible(aIndex: Integer): Boolean;
```

```cpp
bool __fastcall EnsureVisible(int aIndex);
```

### ScrollBy

Scrolling of the unpinned tabs.

```pascal
function ScrollBy(aSteps: Integer): Boolean;
```

```cpp
bool __fastcall ScrollBy(int aSteps);
```

### MaxScrollOffset

Scrolling of the unpinned tabs.

```pascal
function MaxScrollOffset: Double;
```

```cpp
double __fastcall MaxScrollOffset();
```

### RowRect

The band of a row of the last Layout in strip space. Row 0 is the farthest from the page. The whole strip for a single row.

```pascal
function RowRect(aRow: Integer): TsgcUIRect;
```

```cpp
TsgcUIRect __fastcall RowRect(int aRow);
```

### RequiredThickness

The thickness in device pixels that shows every row of a strip aLength device pixels long: RowCount times TabHeight times aScale, one row when MultiLine is False. For stacked side tabs it is TabMaxWidth times aScale. The last Layout does not change.

```pascal
function RequiredThickness(aLength: Integer; aScale: Double = 1; aCanvas: TsgcUICanvas = nil): Integer;
```

```cpp
int __fastcall RequiredThickness(int aLength, double aScale = 1, TsgcUICanvas * aCanvas = nil);
```

### GetTabFont

The caption font of a tab: ActiveTabFont for the active tab, the default font for the others.

```pascal
function GetTabFont(aIndex: Integer; aScale: Double = 1): TsgcUIFontStyle;
```

```cpp
TsgcUIFontStyle __fastcall GetTabFont(int aIndex, double aScale = 1);
```

### SaveLayout

The order, the pinned state and the active tab as JSON, by Name. Registered edition.

```pascal
function SaveLayout: string;
```

```cpp
UnicodeString __fastcall SaveLayout();
```

### LoadLayout

The order, the pinned state and the active tab as JSON, by Name. Registered edition.

```pascal
function LoadLayout(const aJSON: string): Boolean;
```

```cpp
bool __fastcall LoadLayout(const UnicodeString aJSON);
```

