# TsgcFMXNavigationTabs

kind: class
unit: sgcNavigation_Tabs_FMX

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

| Delphi | Type | Description |
| --- | --- | --- |
| `Model: TsgcNavigationTabsModel (read-only)` | [TsgcNavigationTabsModel](./TsgcNavigationTabsModel.md) | Public. The tab strip model, also usable for the headless PNG and SVG output, and the controller with the mouse and keyboard rules. |
| `Controller: TsgcNavigationTabsController (read-only)` | [TsgcNavigationTabsController](./TsgcNavigationTabsController.md) | Public. The tab strip model, also usable for the headless PNG and SVG output, and the controller with the mouse and keyboard rules. |
| `Tabs: TsgcNavigationTabs` | [TsgcNavigationTabs](./TsgcNavigationTabs.md) | The tabs, a collection of TsgcNavigationTab: Caption, Glyph, ImageIndex, Hint, Closable (default True), Pinned, Modified, Visible, Enabled, Tag, Name and Control. Tabs.AddTab(aCaption, aGlyph) adds a tab and returns it, Tabs.IndexOfName(aName) finds one. The Hint of a tab is shown as a tooltip while the mouse is over the tab, when ShowHint is True. The Color of a tab is its background, as $AARRGGBB, and 0 (default) uses the theme. |
| `ActiveIndex: Integer` | `Integer` | The active tab, -1 when none (default). Assigning it in code fires OnTabChange when the active tab changes, the same as a click or SelectTab. |
| `TabMinWidth: Integer` | `Integer` | The width range of an unpinned tab in logical pixels, 72 and 220 by default. |
| `TabMaxWidth: Integer` | `Integer` | The width range of an unpinned tab in logical pixels, 72 and 220 by default. |
| `TabSizing: TsgcNavigationTabSizing` | [TsgcNavigationTabSizing](./TsgcNavigationTabSizing.md) | tsFit (default): every tab takes the width of its content and the tabs shrink in proportion when they do not fit. tsShrink: every tab has the same width. tsScroll: the tabs keep their width and scroll. |
| `TabPosition: TsgcNavigationTabPosition` | [TsgcNavigationTabPosition](./TsgcNavigationTabPosition.md) | The edge of the page the strip sits on: ntpTop (default), ntpBottom, ntpLeft or ntpRight. The strip does not change its Align, so set Align to the same edge. See Tab position and rotated text below. |
| `TabTextOrientation: TsgcNavigationTabTextOrientation` | [TsgcNavigationTabTextOrientation](./TsgcNavigationTabTextOrientation.md) | The captions of a side strip, ntpLeft or ntpRight. ntoHorizontal (default) stacks the tabs with flat captions, ntoVertical rotates the strip and its captions. ntpTop and ntpBottom ignore it. |
| `TabHeight: Integer` | `Integer` | The length of a stacked side tab and the thickness of a row of a MultiLine strip, in logical pixels, 36 by default. A single row strip is as thick as the control. |
| `MultiLine: Boolean` | `Boolean` | The tabs that do not fit wrap into more rows instead of scrolling, default False. The control then sizes its Height, or its Width for a rotated side strip, to show every row, except with Align alClient. See Several rows of tabs below. |
| `ShowNewButton: Boolean` | `Boolean` | Shows the new tab button after the last tab, default True. A click fires OnNewTab. |
| `ShowListButton: Boolean` | `Boolean` | Shows the list button at the right edge, default False. A click opens a popup menu with every visible tab. |
| `CloseButtons: TsgcNavigationTabCloseButtons` | [TsgcNavigationTabCloseButtons](./TsgcNavigationTabCloseButtons.md) | When a closable tab shows its close button: tcbAlways (default), tcbActive on the active tab only, tcbHover on the active tab and the tab under the cursor. |
| `HandleCloseShortcuts: Boolean` | `Boolean` | Ctrl+W and Ctrl+F4 close the active tab while the strip has the focus. |
| `Images: TCustomImageList` | `TCustomImageList` | A TCustomImageList of FMX.ImgList, Delphi XE8 or later. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | The theme of the strip, see Themes. AccentColor 0 (default) uses the accent of the theme. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | The theme of the strip, see Themes. AccentColor 0 (default) uses the accent of the theme. |
| `ActiveTabFont: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) | The font of the caption of the active tab: Size in logical pixels (13 by default), Bold (default False) and Color ($AARRGGBB, 0 uses the theme). |
| `Align` |  |  |
| `Anchors: TAnchors` | `TAnchors` |  |
| `CanFocus` |  |  |
| `ClipChildren: Boolean` | `Boolean` |  |
| `ClipParent: Boolean` | `Boolean` |  |
| `Cursor: TCursor` | `TCursor` |  |
| `Enabled: Boolean` | `Boolean` |  |
| `Locked: Boolean` | `Boolean` |  |
| `Height` |  |  |
| `HitTest` |  |  |
| `Padding` |  |  |
| `Opacity` |  |  |
| `Margins` |  |  |
| `PopupMenu` |  |  |
| `Position` |  |  |
| `Size` |  |  |
| `TabOrder: TTabOrder` | `TTabOrder` |  |
| `TabStop: Boolean` | `Boolean` |  |
| `Visible: Boolean` | `Boolean` |  |
| `Width` |  |  |
| `ParentShowHint: Boolean` | `Boolean` |  |
| `ShowHint: Boolean` | `Boolean` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `MaxFPS: Integer` | `Integer` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |  |
| `ParentBiDiMode: Boolean` | `Boolean` |  |
| `AccessibleName: string` | `string` |  |
| `AccessibleDescription: string` | `string` |  |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnTabChange: TNotifyEvent` | `TNotifyEvent` | The active tab changed, by a click, SelectTab or an assignment to ActiveIndex. |
| `OnTabChanging: TsgcNavigationTabChangingEvent` | [TsgcNavigationTabChangingEvent](./TsgcNavigationTabChangingEvent.md) | Another tab is about to become active by a click, a key, the list menu or an accessibility client. Set aAllow to False to keep the active tab. Assigning ActiveIndex does not fire it. |
| `OnTabClose: TsgcNavigationTabCloseEvent` | [TsgcNavigationTabCloseEvent](./TsgcNavigationTabCloseEvent.md) | A tab is about to close by its close button, a middle click, Delete or Ctrl+W. Set aAllow to False to keep it. The Control of the tab is not freed. |
| `OnTabMoved: TsgcNavigationTabMovedEvent` | [TsgcNavigationTabMovedEvent](./TsgcNavigationTabMovedEvent.md) | A tab was moved by a drag or by Ctrl+Shift+PgUp and PgDn. |
| `OnNewTab: TNotifyEvent` | `TNotifyEvent` | The new tab button was clicked. Add the tab in the handler. |
| `OnTabTearOff: TsgcFMXNavigationTabTearOffEvent` | [TsgcFMXNavigationTabTearOffEvent](./TsgcFMXNavigationTabTearOffEvent.md) | The screen point is a TPointF. Registered edition. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |  |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` |  |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` |  |
| `OnPainting` |  |  |
| `OnPaint` |  |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |  |
| `OnResized` |  |  |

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

