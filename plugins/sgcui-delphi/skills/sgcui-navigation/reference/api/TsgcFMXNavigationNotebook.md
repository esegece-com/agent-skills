# TsgcFMXNavigationNotebook

unit: sgcNavigation_Tabs_FMX

Add `sgcNavigation_Tabs_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Pages[aIndex: Integer]: TsgcFMXNavigationNotebookPage (read-only)` | [TsgcFMXNavigationNotebookPage](../types/TsgcFMXNavigationNotebookPage.md) | `__property TsgcFMXNavigationNotebookPage * Pages[aIndex: Integer] /* read-only */;` | Public. The pages in their order and their number. |
| `PageCount: Integer (read-only)` | `Integer` | `__property int PageCount /* read-only */;` |  |
| `ActivePageIndex: Integer` | `Integer` | `__property int ActivePageIndex;` |  |
| `TabStrip: TsgcFMXNavigationTabs (read-only)` | [TsgcFMXNavigationTabs](../types/TsgcFMXNavigationTabs.md) | `__property TsgcFMXNavigationTabs * TabStrip /* read-only */;` | Public. The internal TsgcFMXNavigationTabs, owned by the notebook and never stored in the form file. Its tabs are rebuilt from the pages. |
| `ActivePage: TsgcFMXNavigationNotebookPage` | [TsgcFMXNavigationNotebookPage](../types/TsgcFMXNavigationNotebookPage.md) | `__property TsgcFMXNavigationNotebookPage * ActivePage;` |  |
| `PageUsesTabColor: Boolean` | `Boolean` | `__property bool PageUsesTabColor;` | A page whose TabColor is set paints that colour as its background, default False. |
| `TabPosition: TsgcNavigationTabPosition` | [TsgcNavigationTabPosition](../types/TsgcNavigationTabPosition.md) | `__property TsgcNavigationTabPosition TabPosition;` |  |
| `TabTextOrientation: TsgcNavigationTabTextOrientation` | [TsgcNavigationTabTextOrientation](../types/TsgcNavigationTabTextOrientation.md) | `__property TsgcNavigationTabTextOrientation TabTextOrientation;` |  |
| `TabHeight: Integer` | `Integer` | `__property int TabHeight;` |  |
| `MultiLine: Boolean` | `Boolean` | `__property bool MultiLine;` |  |
| `TabSizing: TsgcNavigationTabSizing` | [TsgcNavigationTabSizing](../types/TsgcNavigationTabSizing.md) | `__property TsgcNavigationTabSizing TabSizing;` |  |
| `TabMinWidth: Integer` | `Integer` | `__property int TabMinWidth;` |  |
| `TabMaxWidth: Integer` | `Integer` | `__property int TabMaxWidth;` |  |
| `ShowListButton: Boolean` | `Boolean` | `__property bool ShowListButton;` |  |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | A TCustomImageList of FMX.ImgList, Delphi XE8 or later. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |  |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |  |
| `ActiveTabFont: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * ActiveTabFont;` |  |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Height` |  | `__property Height;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Margins` |  | `__property Margins;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `Padding` |  | `__property Padding;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` | Delphi 10.1 Berlin and later. |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnPageChanging: TsgcNavigationTabChangingEvent` | [TsgcNavigationTabChangingEvent](../types/TsgcNavigationTabChangingEvent.md) | `__property TsgcNavigationTabChangingEvent OnPageChanging;` | Another page is about to become active by a tap, a click, a key, the list menu or SelectNextPage. Set aAllow to False to keep the active page. |
| `OnPageChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnPageChange;` | The active page changed, for any reason. |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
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

