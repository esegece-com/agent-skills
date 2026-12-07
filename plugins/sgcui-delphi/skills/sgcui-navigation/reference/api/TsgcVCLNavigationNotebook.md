# TsgcVCLNavigationNotebook

unit: sgcNavigation_Tabs_VCL

Add `sgcNavigation_Tabs_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Tabs_VCL

**TsgcVCLNavigationNotebook** is a page control for the VCL, like TPageControl, built on the TsgcVCLNavigationTabs strip. Its pages are **TsgcVCLNavigationNotebookPage** components that hold the controls you drop on them in the form designer. The notebook shows one tab per page and only the active page is visible. The tabs can sit on any edge of the notebook, rotate their captions, wrap into several rows, take a colour per page and use a bold active caption. The notebook is on the **SGC Navigation** palette page and is part of every edition. Dragging a tab to move its page needs the Registered edition.

### Design time

1. Drop a TsgcVCLNavigationNotebook on the form and set its Align, for example alClient.
2. Right click the notebook and choose **New Page**. The page is added and becomes the active page.
3. Set the Caption of the page in the Object Inspector and, if needed, its ImageIndex, TabColor and TabHint.
4. Drop controls on the page, as on a panel.
5. Click a tab in the form designer to show its page. The verbs **Next Page** and **Previous Page** browse the pages, and **Delete Page** deletes the active page.

The verbs are also on the menu of a selected page. The form file stores the pages as children of the notebook in their PageIndex order, the same way as the sheets of a TPageControl.

### Pages

Every page is a **TsgcVCLNavigationNotebookPage**, a container for controls. These properties make its tab.

| Property | Description |
| --- | --- |
| Caption | The caption of the tab. |
| ImageIndex | The image of the tab in the Images of the notebook, -1 (default) for none. |
| TabColor | The background of the tab, as $AARRGGBB, and 0 (default) uses the theme. With PageUsesTabColor on the notebook it is also the background of the page. |
| TabEnabled | The tab can be activated, default True. |
| TabVisible | The tab is shown, default True. |
| TabHint | The tooltip of the tab. |
| PageIndex | The position of the page in the notebook, -1 when it is not on one. Assigning it moves the page and its tab. |
| Notebook | Public. The notebook of the page. Assigning it moves the page into that notebook, nil removes it. |

Color, ParentColor, Font, ParentFont, Enabled, PopupMenu, ShowHint, ParentShowHint and the OnEnter, OnExit and OnResize events are also published. Align and Visible are managed by the notebook.

### Keyboard and behaviour

Ctrl+Tab and Ctrl+Shift+Tab switch the pages while the focus is inside the notebook. When a control on a hidden page is shown, for example with Show, its page becomes active. Dragging a tab moves its page (Registered edition). When the active page is freed, the notebook activates the next page with a visible tab.

### Example

The first method creates a page at run time. The handler of OnPageChanging keeps the customer page active while the name is empty.

```pascal
uses
  Classes, SysUtils, Controls, StdCtrls, Dialogs,
  sgcNavigation_Tabs, sgcNavigation_Tabs_VCL;

procedure TfrmMain.AddPage;
var
  oPage: TsgcVCLNavigationNotebookPage;
  oMemo: TMemo;
begin
  oPage := TsgcVCLNavigationNotebookPage.Create(Self);
  oPage.Caption := 'Notes';
  oPage.TabColor := $FFFBE3D6;
  oPage.Notebook := nbMain;

  oMemo := TMemo.Create(Self);
  oMemo.Parent := oPage;
  oMemo.Align := alClient;

  nbMain.ActivePage := oPage;
end;

procedure TfrmMain.nbMainPageChanging(Sender: TObject; aOldIndex,
  aNewIndex: Integer; var aAllow: Boolean);
begin
  // the customer page cannot be left while the name is empty
  if (aOldIndex = pgCustomer.PageIndex) and (Trim(edtName.Text) = '') then
  begin
    aAllow := False;
    ShowMessage('Type the name of the customer first.');
  end;
end;

procedure TfrmMain.nbMainPageChange(Sender: TObject);
begin
  if nbMain.ActivePage <> nil then
    StatusBar1.SimpleText := nbMain.ActivePage.Caption;
end;
```

### Porting from TOvcNotebook

A form with an Orpheus TOvcNotebook moves to TsgcVCLNavigationNotebook with these names. Colours are $AARRGGBB values and not TColor values, for example $FFDCEBFA is an opaque light blue.

| TOvcNotebook | TsgcVCLNavigationNotebook |
| --- | --- |
| Pages designed in the form | TsgcVCLNavigationNotebookPage children of the notebook, with the New Page, Delete Page, Next Page and Previous Page verbs. A click on a tab in the form designer activates its page. |
| TabOrientation | TabPosition: ntpTop, ntpBottom, ntpLeft or ntpRight. |
| TabTextOrientation | TabTextOrientation: ntoHorizontal stacks the side tabs with flat captions, ntoVertical rotates the strip and its captions. Top and bottom tabs ignore it. |
| TabRowCount | MultiLine set to True wraps the tabs into as many rows as they need. |
| TabColor of a page | TabColor of each TsgcVCLNavigationNotebookPage. |
| PageUsesTabColor | PageUsesTabColor of the notebook. |
| ActiveTabFont | ActiveTabFont: Size, Bold and Color. |
| TabHeight | TabHeight. |
| OnPageChange with AllowChange | OnPageChanging(Sender, aOldIndex, aNewIndex, var aAllow) before the change, OnPageChange(Sender) after it. |
| PageIndex | ActivePageIndex or ActivePage. |

The Notebook demo of sgcNavigation is a form ported this way, see Demos.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Pages[aIndex: Integer]: TsgcVCLNavigationNotebookPage (read-only)` | [TsgcVCLNavigationNotebookPage](../types/TsgcVCLNavigationNotebookPage.md) | `__property TsgcVCLNavigationNotebookPage * Pages[aIndex: Integer] /* read-only */;` | Public. The pages in their order and their number. |
| `PageCount: Integer (read-only)` | `Integer` | `__property int PageCount /* read-only */;` | Public. The pages in their order and their number. |
| `ActivePageIndex: Integer` | `Integer` | `__property int ActivePageIndex;` | Public. The index of the active page, -1 when no page is active. |
| `TabStrip: TsgcVCLNavigationTabs (read-only)` | [TsgcVCLNavigationTabs](../types/TsgcVCLNavigationTabs.md) | `__property TsgcVCLNavigationTabs * TabStrip /* read-only */;` | Public. The internal TsgcVCLNavigationTabs, owned by the notebook and never stored in the form file, for the settings the notebook does not publish. Its tabs are rebuilt from the pages, so change the pages and not its tabs. |
| `ActivePage: TsgcVCLNavigationNotebookPage` | [TsgcVCLNavigationNotebookPage](../types/TsgcVCLNavigationNotebookPage.md) | `__property TsgcVCLNavigationNotebookPage * ActivePage;` | The page that is shown. Assigning it activates the page and fires OnPageChange, but not OnPageChanging. |
| `PageUsesTabColor: Boolean` | `Boolean` | `__property bool PageUsesTabColor;` | A page whose TabColor is set paints that colour as its background, default False. |
| `TabPosition: TsgcNavigationTabPosition` | [TsgcNavigationTabPosition](../types/TsgcNavigationTabPosition.md) | `__property TsgcNavigationTabPosition TabPosition;` | The edge of the tabs, the captions of side tabs, the height of a row and the rows of tabs, see TsgcVCLNavigationTabs. The strip is aligned to the edge of TabPosition and is as thick as its rows need. |
| `TabTextOrientation: TsgcNavigationTabTextOrientation` | [TsgcNavigationTabTextOrientation](../types/TsgcNavigationTabTextOrientation.md) | `__property TsgcNavigationTabTextOrientation TabTextOrientation;` | The edge of the tabs, the captions of side tabs, the height of a row and the rows of tabs, see TsgcVCLNavigationTabs. The strip is aligned to the edge of TabPosition and is as thick as its rows need. |
| `TabHeight: Integer` | `Integer` | `__property int TabHeight;` | The edge of the tabs, the captions of side tabs, the height of a row and the rows of tabs, see TsgcVCLNavigationTabs. The strip is aligned to the edge of TabPosition and is as thick as its rows need. |
| `MultiLine: Boolean` | `Boolean` | `__property bool MultiLine;` | The edge of the tabs, the captions of side tabs, the height of a row and the rows of tabs, see TsgcVCLNavigationTabs. The strip is aligned to the edge of TabPosition and is as thick as its rows need. |
| `TabSizing: TsgcNavigationTabSizing` | [TsgcNavigationTabSizing](../types/TsgcNavigationTabSizing.md) | `__property TsgcNavigationTabSizing TabSizing;` | The width of the tabs and the list button, see TsgcVCLNavigationTabs. |
| `TabMinWidth: Integer` | `Integer` | `__property int TabMinWidth;` | The width of the tabs and the list button, see TsgcVCLNavigationTabs. |
| `TabMaxWidth: Integer` | `Integer` | `__property int TabMaxWidth;` | The width of the tabs and the list button, see TsgcVCLNavigationTabs. |
| `ShowListButton: Boolean` | `Boolean` | `__property bool ShowListButton;` | The width of the tabs and the list button, see TsgcVCLNavigationTabs. |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | The image list of the ImageIndex of the pages. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | The theme of the tabs, see Themes. AccentColor 0 (default) uses the accent of the theme. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | The theme of the tabs, see Themes. AccentColor 0 (default) uses the accent of the theme. |
| `ActiveTabFont: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * ActiveTabFont;` | The font of the caption of the active tab: Size, Bold and Color, where Color 0 uses the theme. |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` | The Tab key reaches the tabs, default True. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnPageChanging: TsgcNavigationTabChangingEvent` | [TsgcNavigationTabChangingEvent](../types/TsgcNavigationTabChangingEvent.md) | `__property TsgcNavigationTabChangingEvent OnPageChanging;` | Another page is about to become active by a click, a key, the list menu or SelectNextPage. Set aAllow to False to keep the active page. |
| `OnPageChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnPageChange;` | The active page changed, for any reason. |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |

## Methods

Delphi

```pascal
procedure GetChildren(Proc: TGetChildProc; Root: TComponent);
procedure SelectNextPage(aGoForward: Boolean);
```

C++Builder

```cpp
void __fastcall GetChildren(TGetChildProc Proc, TComponent * Root);
void __fastcall SelectNextPage(bool aGoForward);
```

| Methods | Description |
| --- | --- |
| `SelectNextPage` | Activates the next or the previous page whose tab is visible and enabled, and goes round at the end, as Ctrl+Tab and Ctrl+Shift+Tab do. OnPageChanging can refuse. |

## Method details

### SelectNextPage

Activates the next or the previous page whose tab is visible and enabled, and goes round at the end, as Ctrl+Tab and Ctrl+Shift+Tab do. OnPageChanging can refuse.

```pascal
procedure SelectNextPage(aGoForward: Boolean);
```

```cpp
void __fastcall SelectNextPage(bool aGoForward);
```

