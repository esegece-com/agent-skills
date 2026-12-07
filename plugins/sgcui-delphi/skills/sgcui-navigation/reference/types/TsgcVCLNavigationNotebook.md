# TsgcVCLNavigationNotebook

kind: class
unit: sgcNavigation_Tabs_VCL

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

| Delphi | Type | Description |
| --- | --- | --- |
| `Pages[aIndex: Integer]: TsgcVCLNavigationNotebookPage (read-only)` | [TsgcVCLNavigationNotebookPage](./TsgcVCLNavigationNotebookPage.md) | Public. The pages in their order and their number. |
| `PageCount: Integer (read-only)` | `Integer` | Public. The pages in their order and their number. |
| `ActivePageIndex: Integer` | `Integer` | Public. The index of the active page, -1 when no page is active. |
| `TabStrip: TsgcVCLNavigationTabs (read-only)` | [TsgcVCLNavigationTabs](./TsgcVCLNavigationTabs.md) | Public. The internal TsgcVCLNavigationTabs, owned by the notebook and never stored in the form file, for the settings the notebook does not publish. Its tabs are rebuilt from the pages, so change the pages and not its tabs. |
| `ActivePage: TsgcVCLNavigationNotebookPage` | [TsgcVCLNavigationNotebookPage](./TsgcVCLNavigationNotebookPage.md) | The page that is shown. Assigning it activates the page and fires OnPageChange, but not OnPageChanging. |
| `PageUsesTabColor: Boolean` | `Boolean` | A page whose TabColor is set paints that colour as its background, default False. |
| `TabPosition: TsgcNavigationTabPosition` | [TsgcNavigationTabPosition](./TsgcNavigationTabPosition.md) | The edge of the tabs, the captions of side tabs, the height of a row and the rows of tabs, see TsgcVCLNavigationTabs. The strip is aligned to the edge of TabPosition and is as thick as its rows need. |
| `TabTextOrientation: TsgcNavigationTabTextOrientation` | [TsgcNavigationTabTextOrientation](./TsgcNavigationTabTextOrientation.md) | The edge of the tabs, the captions of side tabs, the height of a row and the rows of tabs, see TsgcVCLNavigationTabs. The strip is aligned to the edge of TabPosition and is as thick as its rows need. |
| `TabHeight: Integer` | `Integer` | The edge of the tabs, the captions of side tabs, the height of a row and the rows of tabs, see TsgcVCLNavigationTabs. The strip is aligned to the edge of TabPosition and is as thick as its rows need. |
| `MultiLine: Boolean` | `Boolean` | The edge of the tabs, the captions of side tabs, the height of a row and the rows of tabs, see TsgcVCLNavigationTabs. The strip is aligned to the edge of TabPosition and is as thick as its rows need. |
| `TabSizing: TsgcNavigationTabSizing` | [TsgcNavigationTabSizing](./TsgcNavigationTabSizing.md) | The width of the tabs and the list button, see TsgcVCLNavigationTabs. |
| `TabMinWidth: Integer` | `Integer` | The width of the tabs and the list button, see TsgcVCLNavigationTabs. |
| `TabMaxWidth: Integer` | `Integer` | The width of the tabs and the list button, see TsgcVCLNavigationTabs. |
| `ShowListButton: Boolean` | `Boolean` | The width of the tabs and the list button, see TsgcVCLNavigationTabs. |
| `Images: TCustomImageList` | `TCustomImageList` | The image list of the ImageIndex of the pages. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | The theme of the tabs, see Themes. AccentColor 0 (default) uses the accent of the theme. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | The theme of the tabs, see Themes. AccentColor 0 (default) uses the accent of the theme. |
| `ActiveTabFont: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) | The font of the caption of the active tab: Size, Bold and Color, where Color 0 uses the theme. |
| `TabStop: Boolean` | `Boolean` | The Tab key reaches the tabs, default True. |
| `Align` |  |  |
| `Anchors: TAnchors` | `TAnchors` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |  |
| `Enabled: Boolean` | `Boolean` |  |
| `ParentShowHint: Boolean` | `Boolean` |  |
| `PopupMenu` |  |  |
| `ShowHint: Boolean` | `Boolean` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |  |
| `Visible: Boolean` | `Boolean` |  |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnPageChanging: TsgcNavigationTabChangingEvent` | [TsgcNavigationTabChangingEvent](./TsgcNavigationTabChangingEvent.md) | Another page is about to become active by a click, a key, the list menu or SelectNextPage. Set aAllow to False to keep the active page. |
| `OnPageChange: TNotifyEvent` | `TNotifyEvent` | The active page changed, for any reason. |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |  |

## Methods

```pascal
procedure GetChildren(Proc: TGetChildProc; Root: TComponent);
procedure SelectNextPage(aGoForward: Boolean);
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

