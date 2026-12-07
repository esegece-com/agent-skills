# TsgcFMXNavigationTabs

unit: sgcNavigation_Tabs_FMX

Add `sgcNavigation_Tabs_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Tabs_FMX

**TsgcFMXNavigationTabs** is the FireMonkey tab strip, from Delphi XE6 on (SGC_NAVIGATION_FMX), for Windows, macOS, iOS, Android and Linux with FMXLinux. It has the properties, methods and events of TsgcVCLNavigationTabs on the same TsgcNavigationTabsModel, so a strip looks and behaves the same on every platform. Sizes are logical units multiplied by the scale of the form.

To design the pages in the form, use TsgcFMXNavigationNotebook, a notebook built on this strip.

### Differences from the VCL strip

| Member | Description |
| --- | --- |
| Control of a tab | A FireMonkey TControl. The control of the active tab is shown and the others are hidden. A freed control is cleared from its tab. |
| TouchMode | Public, True on iOS and Android. A horizontal pan scrolls the overflowing tabs, a long press starts the drag reorder, and nothing stays hot after the finger is lifted, so there is no hover close button. |
| Images | A TCustomImageList of FMX.ImgList, Delphi XE8 or later. |
| ReleaseHiddenBuffers | Default False. When True, the render buffers of all the sgcUI controls inside the Control of a tab are released as soon as that tab is hidden, and recreated on the next paint. The state of the hosted form is kept. The cost is one full render of each control when the tab is shown again. See Tabs. |
| OnTabTearOff(Sender, aIndex, const aScreenPoint: TPointF) | The screen point is a TPointF. Registered edition. |
| Hint of a tab | The Hint of a tab is shown as a tooltip while the mouse is over the tab, when ShowHint is True (FMX 10.1 Berlin and later). |
| ListMenu | The FireMonkey popup menu of the list button. |

The usual FMX control members are also published, among them **Align** (default Top), Anchors, **CanFocus** (default True), Enabled, Height, HitTest, Margins, Padding, Opacity, PopupMenu, Position, TabOrder, Visible and Width, and TabStop and ShowHint from 10.1 Berlin.

### Example

```pascal
uses
  System.Classes, FMX.Types, FMX.Controls, FMX.Layouts,
  sgcUICore_Theme, sgcNavigation_Tabs, sgcNavigation_Tabs_FMX;

procedure TfrmMain.CreateTabs;
var
  oTab: TsgcNavigationTab;
begin
  FTabs := TsgcFMXNavigationTabs.Create(Self);
  FTabs.Parent := Self;
  FTabs.TabSizing := tsShrink;

  oTab := FTabs.Tabs.AddTab('Inbox', 'I');
  oTab.Control := layInbox;
  oTab := FTabs.Tabs.AddTab('Calendar', 'C');
  oTab.Control := layCalendar;
  FTabs.ActiveIndex := 0;
  FTabs.OnTabChange := OnTabsChange;
end;

procedure TfrmMain.OnTabsChange(Sender: TObject);
begin
  if FTabs.ActiveIndex >= 0 then
    lblTitle.Text := FTabs.Tabs[FTabs.ActiveIndex].Caption;
end;
```

### Tab position and rotated text

TabPosition (ntpTop, ntpBottom, ntpLeft, ntpRight), TabTextOrientation (ntoHorizontal, ntoVertical) and TabHeight work as in the VCL strip. ntoHorizontal stacks the side tabs with flat captions and ntoVertical rotates the strip and its captions. Set Align to the same edge as TabPosition. See TsgcVCLNavigationTabs for the layout rules.

```pascal
FTabs.Align := TAlignLayout.Left;
FTabs.Width := 160;
FTabs.TabPosition := ntpLeft;
FTabs.TabTextOrientation := ntoHorizontal;
FTabs.TabHeight := 40;
```

### Several rows of tabs

With MultiLine set to True, the tabs that do not fit wrap into more rows instead of scrolling, on ntpTop, ntpBottom and a rotated side strip. Every row is TabHeight logical units thick. The strip then sizes its Height, or its Width for a rotated side strip, so every row is shown, except when it is aligned to fill the client area. The stacked side tabs ignore MultiLine.

```pascal
FTabs.Align := TAlignLayout.Top;
FTabs.MultiLine := True;
FTabs.TabHeight := 32;
```

### Tab colours and the active tab font

The Color of a tab is its background, as $AARRGGBB, and 0 (default) uses the theme. ActiveTabFont sets the Size, Bold and Color of the active caption. High contrast ignores both colours.

```pascal
FTabs.Tabs[0].Color := $FFDCEBFA;
FTabs.ActiveTabFont.Bold := True;
```

### Cancelling a tab change

OnTabChanging(Sender, aOldIndex, aNewIndex, var aAllow) is fired before a tap, a click, a key or the list menu activates another tab. Set aAllow to False to keep the active tab. Assigning ActiveIndex does not fire it.

```pascal
procedure TfrmMain.OnTabsChanging(Sender: TObject; aOldIndex,
  aNewIndex: Integer; var aAllow: Boolean);
begin
  // stay on the first tab until a name is typed
  aAllow := (aOldIndex <> 0) or (edtName.Text <> '');
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcNavigationTabsModel (read-only)` | [TsgcNavigationTabsModel](../types/TsgcNavigationTabsModel.md) | `__property TsgcNavigationTabsModel * Model /* read-only */;` | Public. The tab strip model, also usable for the headless PNG and SVG output, and the controller with the mouse and keyboard rules. |
| `Controller: TsgcNavigationTabsController (read-only)` | [TsgcNavigationTabsController](../types/TsgcNavigationTabsController.md) | `__property TsgcNavigationTabsController * Controller /* read-only */;` | Public. The tab strip model, also usable for the headless PNG and SVG output, and the controller with the mouse and keyboard rules. |
| `Tabs: TsgcNavigationTabs` | [TsgcNavigationTabs](../types/TsgcNavigationTabs.md) | `__property TsgcNavigationTabs * Tabs;` | The tabs, a collection of TsgcNavigationTab: Caption, Glyph, ImageIndex, Hint, Closable (default True), Pinned, Modified, Visible, Enabled, Tag, Name and Control. Tabs.AddTab(aCaption, aGlyph) adds a tab and returns it, Tabs.IndexOfName(aName) finds one. The Hint of a tab is shown as a tooltip while the mouse is over the tab, when ShowHint is True. The Color of a tab is its background, as $AARRGGBB, and 0 (default) uses the theme. |
| `ActiveIndex: Integer` | `Integer` | `__property int ActiveIndex;` | The active tab, -1 when none (default). Assigning it in code fires OnTabChange when the active tab changes, the same as a click or SelectTab. |
| `TabMinWidth: Integer` | `Integer` | `__property int TabMinWidth;` | The width range of an unpinned tab in logical pixels, 72 and 220 by default. |
| `TabMaxWidth: Integer` | `Integer` | `__property int TabMaxWidth;` | The width range of an unpinned tab in logical pixels, 72 and 220 by default. |
| `TabSizing: TsgcNavigationTabSizing` | [TsgcNavigationTabSizing](../types/TsgcNavigationTabSizing.md) | `__property TsgcNavigationTabSizing TabSizing;` | tsFit (default): every tab takes the width of its content and the tabs shrink in proportion when they do not fit. tsShrink: every tab has the same width. tsScroll: the tabs keep their width and scroll. |
| `TabPosition: TsgcNavigationTabPosition` | [TsgcNavigationTabPosition](../types/TsgcNavigationTabPosition.md) | `__property TsgcNavigationTabPosition TabPosition;` | The edge of the page the strip sits on: ntpTop (default), ntpBottom, ntpLeft or ntpRight. The strip does not change its Align, so set Align to the same edge. See Tab position and rotated text below. |
| `TabTextOrientation: TsgcNavigationTabTextOrientation` | [TsgcNavigationTabTextOrientation](../types/TsgcNavigationTabTextOrientation.md) | `__property TsgcNavigationTabTextOrientation TabTextOrientation;` | The captions of a side strip, ntpLeft or ntpRight. ntoHorizontal (default) stacks the tabs with flat captions, ntoVertical rotates the strip and its captions. ntpTop and ntpBottom ignore it. |
| `TabHeight: Integer` | `Integer` | `__property int TabHeight;` | The length of a stacked side tab and the thickness of a row of a MultiLine strip, in logical pixels, 36 by default. A single row strip is as thick as the control. |
| `MultiLine: Boolean` | `Boolean` | `__property bool MultiLine;` | The tabs that do not fit wrap into more rows instead of scrolling, default False. The control then sizes its Height, or its Width for a rotated side strip, to show every row, except with Align alClient. See Several rows of tabs below. |
| `ShowNewButton: Boolean` | `Boolean` | `__property bool ShowNewButton;` | Shows the new tab button after the last tab, default True. A click fires OnNewTab. |
| `ShowListButton: Boolean` | `Boolean` | `__property bool ShowListButton;` | Shows the list button at the right edge, default False. A click opens a popup menu with every visible tab. |
| `CloseButtons: TsgcNavigationTabCloseButtons` | [TsgcNavigationTabCloseButtons](../types/TsgcNavigationTabCloseButtons.md) | `__property TsgcNavigationTabCloseButtons CloseButtons;` | When a closable tab shows its close button: tcbAlways (default), tcbActive on the active tab only, tcbHover on the active tab and the tab under the cursor. |
| `HandleCloseShortcuts: Boolean` | `Boolean` | `__property bool HandleCloseShortcuts;` | Ctrl+W and Ctrl+F4 close the active tab while the strip has the focus. |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | A TCustomImageList of FMX.ImgList, Delphi XE8 or later. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | The theme of the strip, see Themes. AccentColor 0 (default) uses the accent of the theme. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | The theme of the strip, see Themes. AccentColor 0 (default) uses the accent of the theme. |
| `ActiveTabFont: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * ActiveTabFont;` | The font of the caption of the active tab: Size in logical pixels (13 by default), Bold (default False) and Color ($AARRGGBB, 0 uses the theme). |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `CanFocus` |  | `__property CanFocus;` |  |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |  |
| `ClipParent: Boolean` | `Boolean` | `__property bool ClipParent;` |  |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |  |
| `Height` |  | `__property Height;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Padding` |  | `__property Padding;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `Margins` |  | `__property Margins;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnTabChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnTabChange;` | The active tab changed, by a click, SelectTab or an assignment to ActiveIndex. |
| `OnTabChanging: TsgcNavigationTabChangingEvent` | [TsgcNavigationTabChangingEvent](../types/TsgcNavigationTabChangingEvent.md) | `__property TsgcNavigationTabChangingEvent OnTabChanging;` | Another tab is about to become active by a click, a key, the list menu or an accessibility client. Set aAllow to False to keep the active tab. Assigning ActiveIndex does not fire it. |
| `OnTabClose: TsgcNavigationTabCloseEvent` | [TsgcNavigationTabCloseEvent](../types/TsgcNavigationTabCloseEvent.md) | `__property TsgcNavigationTabCloseEvent OnTabClose;` | A tab is about to close by its close button, a middle click, Delete or Ctrl+W. Set aAllow to False to keep it. The Control of the tab is not freed. |
| `OnTabMoved: TsgcNavigationTabMovedEvent` | [TsgcNavigationTabMovedEvent](../types/TsgcNavigationTabMovedEvent.md) | `__property TsgcNavigationTabMovedEvent OnTabMoved;` | A tab was moved by a drag or by Ctrl+Shift+PgUp and PgDn. |
| `OnNewTab: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnNewTab;` | The new tab button was clicked. Add the tab in the handler. |
| `OnTabTearOff: TsgcFMXNavigationTabTearOffEvent` | [TsgcFMXNavigationTabTearOffEvent](../types/TsgcFMXNavigationTabTearOffEvent.md) | `__property TsgcFMXNavigationTabTearOffEvent OnTabTearOff;` | The screen point is a TPointF. Registered edition. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |  |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |  |
| `OnPainting` |  | `__property OnPainting;` |  |
| `OnPaint` |  | `__property OnPaint;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |
| `OnResized` |  | `__property OnResized;` |  |

## Methods

Delphi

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

C++Builder

```cpp
UnicodeString __fastcall SaveLayout();
bool __fastcall LoadLayout(const UnicodeString aJSON);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `SaveLayout` | The order, the pinned state and the active tab as JSON. Only tabs with a Name are written. Registered edition. |
| `LoadLayout` | Applies a SaveLayout text to the tabs with those names, False when the text is not valid. Registered edition. |

## Method details

### SaveLayout

The order, the pinned state and the active tab as JSON. Only tabs with a Name are written. Registered edition.

```pascal
function SaveLayout: string;
```

```cpp
UnicodeString __fastcall SaveLayout();
```

### LoadLayout

Applies a SaveLayout text to the tabs with those names, False when the text is not valid. Registered edition.

```pascal
function LoadLayout(const aJSON: string): Boolean;
```

```cpp
bool __fastcall LoadLayout(const UnicodeString aJSON);
```

