# TsgcVCLNavigationTabs

kind: class
unit: sgcNavigation_Tabs_VCL

## Overview

**Unit:** sgcNavigation_Tabs_VCL

**TsgcVCLNavigationTabs** is the VCL tab strip, for Windows, Win32 and Win64, every Delphi version. It owns a TsgcNavigationTabsModel and its controller, publishes the properties of the model and paints it with the same renderer as the FireMonkey and .NET strips. Every tab can show a page: the **Control** of the active tab is shown and the controls of the other tabs are hidden. The strip is on the **SGC Navigation** palette page and is aligned to the top by default. See Tabs for the layout and the keyboard.

To design the pages in the form, like the sheets of a TPageControl, use TsgcVCLNavigationNotebook, a notebook built on this strip.

### Example

```pascal
uses
  Classes, Controls, ExtCtrls, Dialogs,
  sgcUICore_Theme, sgcNavigation_Tabs, sgcNavigation_Tabs_VCL;

procedure TfrmMain.CreateTabs;
var
  oTab: TsgcNavigationTab;
begin
  FTabs := TsgcVCLNavigationTabs.Create(Self);
  FTabs.Parent := Self;
  FTabs.ShowListButton := True;
  FTabs.CloseButtons := tcbHover;

  oTab := FTabs.Tabs.AddTab('Orders', 'O');
  oTab.Name := 'orders';
  oTab.Control := pnlOrders;
  oTab := FTabs.Tabs.AddTab('Customers', 'C');
  oTab.Name := 'customers';
  oTab.Control := pnlCustomers;

  FTabs.ActiveIndex := 0;
  FTabs.OnTabClose := OnTabsClose;
  FTabs.OnNewTab := OnTabsNewTab;
end;

procedure TfrmMain.OnTabsClose(Sender: TObject; aIndex: Integer;
  var aAllow: Boolean);
begin
  // a modified tab asks first
  if FTabs.Tabs[aIndex].Modified then
    aAllow := MessageDlg('Discard the changes?', mtConfirmation,
      [mbYes, mbNo], 0) = mrYes;
end;

procedure TfrmMain.OnTabsNewTab(Sender: TObject);
begin
  FTabs.Tabs.AddTab('New document');
  FTabs.ActiveIndex := FTabs.Tabs.Count - 1;
end;
```

### Tab position and rotated text

TabPosition puts the strip on any edge of the page. On ntpBottom the active tab opens upwards, towards the page above the strip. On ntpLeft and ntpRight the first tab is at the top, the buttons are at the bottom, and the Up and Down keys move between the tabs. TabTextOrientation chooses how a side strip shows the captions. ntoHorizontal stacks the tabs, every tab TabHeight logical pixels long and as wide as the control, with flat captions. ntoVertical rotates the strip, so the captions read from top to bottom on the right edge and from bottom to top on the left edge, and the icons stay upright. In right to left a side strip is not mirrored, so a strip on the left stays on the left.

```pascal
// stacked tabs on the left
FTabs.Align := alLeft;
FTabs.Width := 160;
FTabs.TabPosition := ntpLeft;
FTabs.TabTextOrientation := ntoHorizontal;
FTabs.TabHeight := 40;

// or a narrow strip on the right with rotated captions
FTabs.Align := alRight;
FTabs.Width := 36;
FTabs.TabPosition := ntpRight;
FTabs.TabTextOrientation := ntoVertical;
```

### Several rows of tabs

With MultiLine set to True, the tabs that do not fit wrap into more rows instead of scrolling. It works on ntpTop, ntpBottom and a rotated side strip (ntoVertical). The stacked side tabs ignore it. Every row is TabHeight logical pixels thick and the rows keep the order of the tabs, so a click never moves a row. The first row is the farthest from the page and the last row touches the page. A tab keeps its content width between TabMinWidth and TabMaxWidth and is never shrunk. The list button closes the first row and the new tab button follows the last tab. After a resize or a change of the tabs, the control sizes its Height, or its Width for a rotated side strip, so every row is shown. With Align alClient it keeps its size. Model.RowCount is the number of rows.

```pascal
FTabs.Align := alTop;
FTabs.MultiLine := True;
FTabs.TabHeight := 32;
```

### Tab colours and the active tab font

The Color of a tab paints its background, as $AARRGGBB, and 0 (default) uses the theme. The caption and the marks of a coloured tab use a contrast colour, so they stay readable. ActiveTabFont is the font of the active caption: Size, Bold and Color, where Color 0 uses the theme. The active caption is measured with this font, so with tsFit a bold or larger caption gets the width it needs. High contrast ignores both colours.

```pascal
FTabs.Tabs[0].Color := $FFDCEBFA;
FTabs.Tabs[1].Color := $FFFBE3D6;
FTabs.ActiveTabFont.Bold := True;
FTabs.ActiveTabFont.Size := 14;
```

### Cancelling a tab change

OnTabChanging is fired before a click, a key, the list menu or an accessibility client activates another tab. aOldIndex is the active tab and aNewIndex the tab that is about to become active. Set aAllow to False to keep the active tab, the focus and the scroll position. Assigning ActiveIndex, CloseTab and LoadLayout do not fire the event, so your code can still change the active tab.

```pascal
procedure TfrmMain.OnTabsChanging(Sender: TObject; aOldIndex,
  aNewIndex: Integer; var aAllow: Boolean);
begin
  // the order must be saved before another tab opens
  if (aOldIndex = 0) and FTabs.Tabs[0].Modified then
  begin
    aAllow := False;
    ShowMessage('Save the order first.');
  end;
end;

// FTabs.OnTabChanging := OnTabsChanging;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Model: TsgcNavigationTabsModel (read-only)` | [TsgcNavigationTabsModel](./TsgcNavigationTabsModel.md) | Public. The tab strip model, also usable for the headless PNG and SVG output, and the controller with the mouse and keyboard rules. |
| `Controller: TsgcNavigationTabsController (read-only)` | [TsgcNavigationTabsController](./TsgcNavigationTabsController.md) | Public. The tab strip model, also usable for the headless PNG and SVG output, and the controller with the mouse and keyboard rules. |
| `ListMenu: TPopupMenu (read-only)` | `TPopupMenu` | Public. The popup menu of the last list, nil before the first one. |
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
| `Images: TCustomImageList` | `TCustomImageList` | The image list of the ImageIndex of the tabs. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | The theme of the strip, see Themes. AccentColor 0 (default) uses the accent of the theme. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | The theme of the strip, see Themes. AccentColor 0 (default) uses the accent of the theme. |
| `ActiveTabFont: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) | The font of the caption of the active tab: Size in logical pixels (13 by default), Bold (default False) and Color ($AARRGGBB, 0 uses the theme). |
| `Align` |  |  |
| `Anchors: TAnchors` | `TAnchors` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |  |
| `Enabled: Boolean` | `Boolean` |  |
| `ParentShowHint: Boolean` | `Boolean` |  |
| `PopupMenu` |  |  |
| `ShowHint: Boolean` | `Boolean` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |  |
| `TabStop: Boolean` | `Boolean` |  |
| `Visible: Boolean` | `Boolean` |  |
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
| `OnTabTearOff: TsgcVCLNavigationTabTearOffEvent` | [TsgcVCLNavigationTabTearOffEvent](./TsgcVCLNavigationTabTearOffEvent.md) | A tab was dragged far outside the strip. aScreenPoint is the pointer in screen coordinates. Registered edition, see Reorder, pinned tabs and tear-off. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |  |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |  |

## Methods

```pascal
function SaveLayout: string;
function LoadLayout(const aJSON: string): Boolean;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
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

