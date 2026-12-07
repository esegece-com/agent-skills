# TsgcVCLNavigationTabs

unit: sgcNavigation_Tabs_VCL

Add `sgcNavigation_Tabs_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcNavigationTabsModel (read-only)` | [TsgcNavigationTabsModel](../types/TsgcNavigationTabsModel.md) | `__property TsgcNavigationTabsModel * Model /* read-only */;` | Public. The tab strip model, also usable for the headless PNG and SVG output, and the controller with the mouse and keyboard rules. |
| `Controller: TsgcNavigationTabsController (read-only)` | [TsgcNavigationTabsController](../types/TsgcNavigationTabsController.md) | `__property TsgcNavigationTabsController * Controller /* read-only */;` | Public. The tab strip model, also usable for the headless PNG and SVG output, and the controller with the mouse and keyboard rules. |
| `ListMenu: TPopupMenu (read-only)` | `TPopupMenu` | `__property TPopupMenu * ListMenu /* read-only */;` | Public. The popup menu of the last list, nil before the first one. |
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
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | The image list of the ImageIndex of the tabs. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | The theme of the strip, see Themes. AccentColor 0 (default) uses the accent of the theme. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | The theme of the strip, see Themes. AccentColor 0 (default) uses the accent of the theme. |
| `ActiveTabFont: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * ActiveTabFont;` | The font of the caption of the active tab: Size in logical pixels (13 by default), Bold (default False) and Color ($AARRGGBB, 0 uses the theme). |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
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
| `OnTabTearOff: TsgcVCLNavigationTabTearOffEvent` | [TsgcVCLNavigationTabTearOffEvent](../types/TsgcVCLNavigationTabTearOffEvent.md) | `__property TsgcVCLNavigationTabTearOffEvent OnTabTearOff;` | A tab was dragged far outside the strip. aScreenPoint is the pointer in screen coordinates. Registered edition, see Reorder, pinned tabs and tear-off. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |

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

