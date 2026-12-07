# TsgcFMXNavigationNotebook

kind: class
unit: sgcNavigation_Tabs_FMX

## Overview

**Unit:** sgcNavigation_Tabs_FMX

**TsgcFMXNavigationNotebook** is the FireMonkey notebook, from Delphi XE6 on (SGC_NAVIGATION_FMX), for Windows, macOS, iOS, Android and Linux with FMXLinux. It is a page control built on the TsgcFMXNavigationTabs strip, with the same pages, properties, methods and events as TsgcVCLNavigationNotebook. Its pages are **TsgcFMXNavigationNotebookPage** components that hold the FireMonkey controls you drop on them in the form designer. The notebook shows one tab per page and only the active page is visible. Sizes are logical units multiplied by the scale of the form. The differences from the VCL notebook are listed in the section Differences from the VCL notebook.

### Design time

1. Drop a TsgcFMXNavigationNotebook on the form and set its Align, for example Client.
2. Right click the notebook and choose **New Page**. The page is added and becomes the active page.
3. Set the Caption of the page in the Object Inspector and, if needed, its ImageIndex, TabColor and TabHint.
4. Drop controls on the page.
5. Click a tab in the form designer to show its page. The verbs **Next Page** and **Previous Page** browse the pages, and **Delete Page** deletes the active page. To select the notebook itself, click outside the strip, on the page area or in the structure view.

### Pages

| Property | Description |
| --- | --- |
| Caption | The caption of the tab. |
| ImageIndex | The image of the tab in the Images of the notebook, -1 (default) for none. |
| TabColor | The background of the tab, as $AARRGGBB, and 0 (default) uses the theme. With PageUsesTabColor on the notebook it is also the background of the page. |
| Color, ParentColor, Font, ParentFont | Not published. The background of the page is the Surface colour of the theme, or its TabColor when PageUsesTabColor is True. |
| ClipChildren, Enabled, HitTest, Padding, PopupMenu, ShowHint, ParentShowHint, OnEnter, OnExit, OnResize | Other published members of the page. ShowHint and ParentShowHint exist in Delphi 10.1 Berlin and later. |
| TabEnabled, TabVisible | The tab can be activated and the tab is shown, both True by default. |
| TabHint | The tooltip of the tab. |
| PageIndex | The position of the page in the notebook, -1 when it is not on one. Assigning it moves the page and its tab. |
| Notebook | Public. The notebook of the page. Assigning it moves the page into that notebook, nil removes it. |

### Differences from the VCL notebook

- The page has no Color, ParentColor, Font or ParentFont. Its background is the Surface colour of the theme, or its TabColor when PageUsesTabColor is True.
- Images exists only in Delphi XE8 and later, like in TsgcFMXNavigationTabs.
- TabStop exists only in Delphi 10.1 Berlin and later.
- Showing a control on a hidden page, by code or in the designer, does not activate that page, because there is nothing like ShowControl. Set ActivePage instead.
- In the form designer, a click on a tab activates its page and marks the form as modified. The whole internal strip takes the clicks, so click outside the strip, on the page area or in the structure view, to select the notebook itself.

### Example

```pascal
uses
  System.Classes, System.SysUtils, FMX.Types, FMX.Controls, FMX.Memo,
  FMX.Dialogs, sgcNavigation_Tabs, sgcNavigation_Tabs_FMX;

procedure TfrmMain.AddPage;
var
  oPage: TsgcFMXNavigationNotebookPage;
  oMemo: TMemo;
begin
  oPage := TsgcFMXNavigationNotebookPage.Create(Self);
  oPage.Caption := 'Notes';
  oPage.Notebook := nbMain;

  oMemo := TMemo.Create(Self);
  oMemo.Parent := oPage;
  oMemo.Align := TAlignLayout.Client;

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
```

To port a form from TOvcNotebook, see the table in TsgcVCLNavigationNotebook. The names are the same in FireMonkey.

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Pages[aIndex: Integer]: TsgcFMXNavigationNotebookPage (read-only)` | [TsgcFMXNavigationNotebookPage](./TsgcFMXNavigationNotebookPage.md) | Public. The pages in their order and their number. |
| `PageCount: Integer (read-only)` | `Integer` | Public. The pages in their order and their number. |
| `ActivePageIndex: Integer` | `Integer` | The page that is shown and its index, -1 when no page is active. Assigning them fires OnPageChange, but not OnPageChanging. |
| `TabStrip: TsgcFMXNavigationTabs (read-only)` | [TsgcFMXNavigationTabs](./TsgcFMXNavigationTabs.md) | Public. The internal TsgcFMXNavigationTabs, owned by the notebook and never stored in the form file. Its tabs are rebuilt from the pages. |
| `ActivePage: TsgcFMXNavigationNotebookPage` | [TsgcFMXNavigationNotebookPage](./TsgcFMXNavigationNotebookPage.md) | The page that is shown and its index, -1 when no page is active. Assigning them fires OnPageChange, but not OnPageChanging. |
| `PageUsesTabColor: Boolean` | `Boolean` | A page whose TabColor is set paints that colour as its background, default False. |
| `TabPosition: TsgcNavigationTabPosition` | [TsgcNavigationTabPosition](./TsgcNavigationTabPosition.md) | Forwarded to the strip, see TsgcFMXNavigationTabs. |
| `TabTextOrientation: TsgcNavigationTabTextOrientation` | [TsgcNavigationTabTextOrientation](./TsgcNavigationTabTextOrientation.md) | Forwarded to the strip, see TsgcFMXNavigationTabs. |
| `TabHeight: Integer` | `Integer` | Forwarded to the strip, see TsgcFMXNavigationTabs. |
| `MultiLine: Boolean` | `Boolean` | Forwarded to the strip, see TsgcFMXNavigationTabs. |
| `TabSizing: TsgcNavigationTabSizing` | [TsgcNavigationTabSizing](./TsgcNavigationTabSizing.md) | Forwarded to the strip, see TsgcFMXNavigationTabs. |
| `TabMinWidth: Integer` | `Integer` | Forwarded to the strip, see TsgcFMXNavigationTabs. |
| `TabMaxWidth: Integer` | `Integer` | Forwarded to the strip, see TsgcFMXNavigationTabs. |
| `ShowListButton: Boolean` | `Boolean` | Forwarded to the strip, see TsgcFMXNavigationTabs. |
| `Images: TCustomImageList` | `TCustomImageList` | A TCustomImageList of FMX.ImgList, Delphi XE8 or later. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | Forwarded to the strip, see TsgcFMXNavigationTabs. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | Forwarded to the strip, see TsgcFMXNavigationTabs. |
| `ActiveTabFont: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) | Forwarded to the strip, see TsgcFMXNavigationTabs. |
| `Align` |  | The usual FireMonkey layout, visibility and key members. There is no OnContextPopup and no Constraints. |
| `Anchors: TAnchors` | `TAnchors` |  |
| `ClipChildren: Boolean` | `Boolean` | The usual FireMonkey layout, visibility and key members. There is no OnContextPopup and no Constraints. |
| `Enabled: Boolean` | `Boolean` | The usual FireMonkey layout, visibility and key members. There is no OnContextPopup and no Constraints. |
| `Height` |  |  |
| `HitTest` |  | The usual FireMonkey layout, visibility and key members. There is no OnContextPopup and no Constraints. |
| `Margins` |  | The usual FireMonkey layout, visibility and key members. There is no OnContextPopup and no Constraints. |
| `Opacity` |  | The usual FireMonkey layout, visibility and key members. There is no OnContextPopup and no Constraints. |
| `Padding` |  | The usual FireMonkey layout, visibility and key members. There is no OnContextPopup and no Constraints. |
| `PopupMenu` |  |  |
| `Position` |  | The usual FireMonkey layout, visibility and key members. There is no OnContextPopup and no Constraints. |
| `Size` |  | The usual FireMonkey layout, visibility and key members. There is no OnContextPopup and no Constraints. |
| `TabOrder: TTabOrder` | `TTabOrder` |  |
| `TabStop: Boolean` | `Boolean` | Delphi 10.1 Berlin and later. |
| `Visible: Boolean` | `Boolean` | The usual FireMonkey layout, visibility and key members. There is no OnContextPopup and no Constraints. |
| `Width` |  |  |
| `ParentShowHint: Boolean` | `Boolean` |  |
| `ShowHint: Boolean` | `Boolean` |  |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnPageChanging: TsgcNavigationTabChangingEvent` | [TsgcNavigationTabChangingEvent](./TsgcNavigationTabChangingEvent.md) | Another page is about to become active by a tap, a click, a key, the list menu or SelectNextPage. Set aAllow to False to keep the active page. |
| `OnPageChange: TNotifyEvent` | `TNotifyEvent` | The active page changed, for any reason. |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | The usual FireMonkey layout, visibility and key members. There is no OnContextPopup and no Constraints. |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | The usual FireMonkey layout, visibility and key members. There is no OnContextPopup and no Constraints. |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | The usual FireMonkey layout, visibility and key members. There is no OnContextPopup and no Constraints. |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | The usual FireMonkey layout, visibility and key members. There is no OnContextPopup and no Constraints. |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | The usual FireMonkey layout, visibility and key members. There is no OnContextPopup and no Constraints. |

## Methods

```pascal
procedure GetChildren(Proc: TGetChildProc; Root: TComponent);
procedure SelectNextPage(aGoForward: Boolean);
```

| Methods | Description |
| --- | --- |
| `SelectNextPage` | Activates the next or the previous page whose tab is visible and enabled, and goes round at the end. OnPageChanging can refuse. |

## Method details

### SelectNextPage

Activates the next or the previous page whose tab is visible and enabled, and goes round at the end. OnPageChanging can refuse.

```pascal
procedure SelectNextPage(aGoForward: Boolean);
```

```cpp
void __fastcall SelectNextPage(bool aGoForward);
```

