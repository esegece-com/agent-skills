---
name: sgcui-toolbar
description: Use for the eSeGeCe sgcToolbar components in Delphi or C++Builder: toolbar, status bar, ribbon and ribbon backstage.
compatibility: Requires Delphi 7 to Delphi 13 (FireMonkey from Delphi XE6), or C++Builder 2007 to 13. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI
---

# sgcToolbar

sgcToolbar draws the command surfaces of an sgcUI application: a toolbar, a
status bar with text, progress and indicator panels, and an Office style
ribbon with a backstage, a Quick Access Toolbar and KeyTips. Everything is
drawn on the sgcUICore canvas, so it looks the same at every DPI and in every
theme, on VCL and on FireMonkey.

## When to use this skill

- Add a toolbar with buttons, toggles, radio groups, dropdowns and spacers
- Show status text, a progress bar or an OK, warning or error lamp at the bottom of a form
- Update the status bar from a worker thread
- Replace the main menu and the toolbars with a ribbon
- Add a backstage (the File view) behind the application button
- Make every ribbon command reachable from the keyboard with KeyTips
- Save and restore the Quick Access Toolbar and the minimized state

For a sidebar, tabs, a breadcrumb, the command palette or docking, load
`sgcui-navigation` instead. For themes shared by every sgcUI product, load
`sgcui-core`.

## Install and uses clause

The components are on the SGC Toolbar palette page.

| Unit | What it gives you |
| --- | --- |
| `sgcToolbar_VCL` / `sgcToolbar_FMX` | `TsgcVCLToolbar`, `TsgcVCLStatusBar` and their FMX twins |
| `sgcToolbar_Model` | `TsgcToolbarItem`, `tikButton` to `tikLabel`, `TsgcStatusBarPanel`, `spkText`, `spkProgress`, `spkIndicator`, `sisOff` to `sisError` |
| `sgcToolbar_Ribbon_VCL` / `sgcToolbar_Ribbon_FMX` | `TsgcVCLRibbon`, `TsgcVCLRibbonBackstage`, `TsgcVCLRibbonBackstagePage` and their FMX twins |
| `sgcToolbar_Ribbon_Model` | `TsgcRibbonTab`, `TsgcRibbonGroup`, `TsgcRibbonItem`, `rikButton` to `rikLabel`, `risLarge`, `risSmall`, `rbkCommand`, `rbkPage`, `rbkSeparator` |
| `sgcUICore_Theme` | `TsgcUITheme` values such as `utDark` |

FireMonkey controls exist from Delphi XE6. On FireMonkey the `Images`
property needs XE8 and the hints need 10.1 Berlin.

## Before you start, ask the developer

If your host offers a structured question tool, for example Claude Code's
`AskUserQuestion`, use it. Otherwise ask in chat before writing code:

1. **VCL or FireMonkey?** Class names and units differ. The ribbon KeyTips
   work on the FireMonkey desktop only, not on iOS or Android.
2. **Which edition?** sgcToolbar is in the Standard licence bundle and above.
   The Community edition has no ribbon, no overflow menu (`OverflowMenu` does
   not exist, items that do not fit are clipped) and no `Action` property on
   the items.
3. **Toolbar or ribbon?** A ribbon replaces the toolbars and usually the main
   menu. If the form keeps a `TMainMenu`, the menu wins the Alt key and the
   letters it claims, so the KeyTips lose them.
4. **Is the form the main form?** The backstage covers the whole client area
   of its form, so the ribbon must sit on the form itself, not in a frame, a
   panel or an MDI child.
5. **Will threads update the status bar?** Only three setters are thread safe,
   see below.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcVCLToolbar` | Button bar with toggles, radio groups, dropdowns, badges, overflow |
| `TsgcVCLStatusBar` | Text, progress and indicator panels, size grip, thread safe setters |
| `TsgcVCLRibbon` | Tabs of grouped commands that reduce with the width, QAT, KeyTips |
| `TsgcVCLRibbonBackstage` | The full form view behind the application button, holding `TsgcVCLRibbonBackstagePage` pages |

Every VCL control has a `TsgcFMX*` twin with the same members.

## Quickstart, toolbar and status bar

```pascal
uses
  SysUtils, Classes, Controls, StdCtrls, Forms,
  sgcUICore_Theme, sgcToolbar_Model, sgcToolbar_VCL;

procedure TForm1.FormCreate(Sender: TObject);
var
  oItem: TsgcToolbarItem;
  oPanel: TsgcStatusBarPanel;
begin
  // aligned to the top by default
  FToolbar := TsgcVCLToolbar.Create(Self);
  FToolbar.Parent := Self;
  FToolbar.ShowHint := True;
  FToolbar.OnItemClick := ToolbarItemClick;
  oItem := FToolbar.Items.Add;
  oItem.Caption := 'New';
  oItem.Glyph := 'N';
  oItem.Hint := 'Create a new document';
  oItem := FToolbar.Items.Add;
  oItem.Caption := 'Save';
  oItem.Glyph := 'S';
  FToolbar.Items.Add.Kind := tikSeparator;
  oItem := FToolbar.Items.Add;
  oItem.Kind := tikToggle;
  oItem.Caption := 'Bold';
  oItem.Glyph := 'B';
  // a spacer takes the free width and pushes the next items to the right
  FToolbar.Items.Add.Kind := tikSpacer;
  oItem := FToolbar.Items.Add;
  oItem.Caption := 'Help';
  oItem.Glyph := '?';

  // aligned to the bottom by default: text, progress, indicator
  FStatusBar := TsgcVCLStatusBar.Create(Self);
  FStatusBar.Parent := Self;
  oPanel := FStatusBar.Panels.Add;
  oPanel.Spring := True;
  oPanel.Text := 'Ready';
  oPanel := FStatusBar.Panels.Add;
  oPanel.Kind := spkProgress;
  oPanel.Width := 120;
  oPanel := FStatusBar.Panels.Add;
  oPanel.Kind := spkIndicator;
  oPanel.AutoSize := True;
  oPanel.Text := 'Saved';
  oPanel.IndicatorState := sisOk;

  FMemo := TMemo.Create(Self);
  FMemo.Parent := Self;
  FMemo.Align := alClient;
  FToolbar.Theme := utDark;
  FStatusBar.Theme := utDark;
end;

procedure TForm1.ToolbarItemClick(Sender: TObject; aItem: TsgcToolbarItem);
begin
  FStatusBar.SetPanelText(0, aItem.Caption + ' clicked');
end;
```

A toggle with `GroupIndex` above 0 is a radio button. `Glyph` is a letter or
a short symbol; assign `Images` and `ImageIndex` for icons.

## Quickstart, FireMonkey

```pascal
uses
  System.Classes, FMX.Types, FMX.Forms,
  sgcUICore_Theme, sgcToolbar_Model, sgcToolbar_FMX;

procedure TForm2.FormCreate(Sender: TObject);
var
  oItem: TsgcToolbarItem;
begin
  FToolbar := TsgcFMXToolbar.Create(Self);
  FToolbar.Parent := Self;
  FToolbar.Align := TAlignLayout.Top;
  oItem := FToolbar.Items.Add;
  oItem.Caption := 'Open';
  oItem.Glyph := 'O';
  FToolbar.OnItemClick := ToolbarItemClick;
  FStatusBar := TsgcFMXStatusBar.Create(Self);
  FStatusBar.Parent := Self;
  FStatusBar.Align := TAlignLayout.Bottom;
  FStatusBar.Panels.Add.Spring := True;
  FToolbar.Theme := utDark;
  FStatusBar.Theme := utDark;
end;

procedure TForm2.ToolbarItemClick(Sender: TObject; aItem: TsgcToolbarItem);
begin
  FStatusBar.SetPanelText(0, aItem.Caption);
end;
```

## A ribbon with a backstage and KeyTips

Registered edition only. Fill the tabs inside `Model.BeginUpdate` and
`EndUpdate` so the layout is computed once:

```pascal
uses
  Classes, Controls, StdCtrls, Forms,
  sgcToolbar_Ribbon_Model, sgcToolbar_Ribbon_VCL;

procedure TForm1.FormCreate(Sender: TObject);
var
  oTab: TsgcRibbonTab;
  oGroup: TsgcRibbonGroup;
  oItem: TsgcRibbonItem;
  oPage: TsgcVCLRibbonBackstagePage;
  oLabel: TLabel;
  oCommand: TsgcRibbonBackstageCommand;
begin
  FRibbon := TsgcVCLRibbon.Create(Self);
  FRibbon.Parent := Self; // Align is alTop
  FRibbon.Model.BeginUpdate;
  try
    oTab := FRibbon.Tabs.Add;
    oTab.Caption := 'Home';
    oTab.KeyTip := 'H';
    oGroup := oTab.Groups.Add;
    oGroup.Caption := 'Clipboard';
    oItem := oGroup.Items.Add;
    oItem.Name := 'Paste'; // the Name is used by the QAT and SaveLayout
    oItem.Caption := 'Paste';
    oItem.Glyph := 'P';
    oItem.KeyTip := 'V';
    oItem := oGroup.Items.Add;
    oItem.Name := 'Bold';
    oItem.Caption := 'Bold';
    oItem.Kind := rikToggle;
    oItem.Size := risSmall;
    oItem.KeyTip := '1';
    FRibbon.QuickAccess.Add.ItemName := 'Paste';
  finally
    FRibbon.Model.EndUpdate;
  end;
  FRibbon.OnItemClick := RibbonItemClick;

  // the backstage covers the form: a child of the form, not of a panel
  FBackstage := TsgcVCLRibbonBackstage.Create(Self);
  FBackstage.Parent := Self;
  oPage := TsgcVCLRibbonBackstagePage.Create(Self);
  oPage.Parent := FBackstage; // PageIndex 0
  oLabel := TLabel.Create(Self);
  oLabel.Parent := oPage;
  oLabel.Caption := 'Document information';
  FRibbon.Backstage := FBackstage;
  oCommand := FRibbon.BackstageCommands.Add;
  oCommand.Caption := 'Info';
  oCommand.Kind := rbkPage;
  oCommand.PageIndex := 0;
  FRibbon.BackstageCommands.Add.Kind := rbkSeparator;
  oCommand := FRibbon.BackstageCommands.Add;
  oCommand.Name := 'Exit';
  oCommand.Caption := 'Exit';
  oCommand.Kind := rbkCommand;
  FRibbon.OnBackstageCommand := RibbonBackstageCommand;
end;

procedure TForm1.RibbonItemClick(Sender: TObject; aItem: TsgcRibbonItem);
begin
  Caption := aItem.Name;
end;

procedure TForm1.RibbonBackstageCommand(Sender: TObject;
  aCommand: TsgcRibbonBackstageCommand);
begin
  if aCommand.Name = 'Exit' then
    Close;
end;
```

- Alt or F10 shows the KeyTips of the tabs, the application button and the
  QAT; typing a tab's KeyTip shows the KeyTips of its items. An empty
  `KeyTip` is assigned automatically from the caption, the result is in
  `EffectiveKeyTip`. Give an explicit `KeyTip` to items whose caption is not
  in a Latin script, because the user cannot type those letters.
- The application button opens the backstage when the ribbon has
  `BackstageCommands` or backstage pages, otherwise it opens
  `ApplicationMenu`. `ShowBackstage` and `HideBackstage` do it from code.
- `Images` holds the 16 x 16 icons and `LargeImages` the 32 x 32 ones
  (`LargeImageIndex`). Without `LargeImages` a large button scales the small
  image up, which looks soft.
- `SaveLayout` and `LoadLayout` (also to a file or a stream) store the
  minimized state, the QAT position and commands and the active tab as JSON.
  The QAT refers to items by their `Name`.

## Updating the status bar from a worker thread

`SetPanelText`, `SetProgress` and `SetIndicator` are the only thread safe
members. Any other property, and adding panels, belongs to the main thread:

```pascal
uses
  Windows, SysUtils, Classes,
  sgcToolbar_Model, sgcToolbar_VCL;

type
  TExportThread = class(TThread)
  private
    FStatusBar: TsgcVCLStatusBar;
  protected
    procedure Execute; override;
  public
    constructor Create(aStatusBar: TsgcVCLStatusBar);
  end;

constructor TExportThread.Create(aStatusBar: TsgcVCLStatusBar);
begin
  FStatusBar := aStatusBar;
  FreeOnTerminate := True;
  inherited Create(False);
end;

procedure TExportThread.Execute;
var
  i: Integer;
begin
  // panel 0 is text, panel 1 is spkProgress, panel 2 is spkIndicator
  FStatusBar.SetIndicator(2, sisWarning);
  for i := 1 to 100 do
  begin
    Sleep(20); // one unit of real work
    FStatusBar.SetProgress(1, i);
    FStatusBar.SetPanelText(0, Format('Exporting row %d of 100', [i]));
  end;
  FStatusBar.SetPanelText(0, 'Export done');
  FStatusBar.SetIndicator(2, sisOk);
end;
```

## Things that catch people out

- The height of a toolbar is `ButtonSize` plus two times `Padding`. Setting
  `Height` has no effect.
- A radio toggle (`GroupIndex` above 0) cannot be switched off by a click. Set
  `Down` to False from code, or use `GroupIndex` 0.
- An item linked to an `Action` follows the action's `Enabled`; check its
  `OnUpdate` when a button stays disabled. Separators, spacers and labels are
  never clicked.
- On FireMonkey the popup menu of a dropdown item is modal. Code placed after
  `ClickItem`, or in `OnItemClick` after the menu was shown, runs only when the
  menu closes. Do the work in the `OnClick` of the menu entries.
- The ribbon has a fixed height (158 logical pixels with the QAT row, 132
  without, 52 minimized). It is a normal control at the top of the client
  area, it does not draw into the window caption.
- Backstage pages are created with the "New Page" verb at design time, or in
  code by setting the page `Parent` to the backstage. They are never on the
  palette.
- The size grip resizes the form on VCL only, and only when the form has a
  sizeable border and is not maximized.

## Routing

- **Find a component**: `reference/components-index.md` lists every component and its `unit`, grouped by module.
- **Uses clause**: add the component's `unit:` value (shown on its API page) to your `uses` clause. Nothing compiles without it.
- **API detail**: `reference/api/<Component>.md` has the Properties, Events and Methods, each in both Delphi and C++Builder form. Where the help documents a component, the page also opens with an `Overview` section (what it is and how to set it up) and ends with `Method details` (parameters, return value, remarks and examples for each documented method).
- **Option / enum / event types**: property and event types link to `reference/types/<TypeName>.md`, which documents the sub-properties of option classes, the values of enums, and the parameter list of event handlers.
- **Examples**: `examples/index.md` is the full demo catalog; `examples/<Component>.md` is a focused, real usage snippet.
- **Concepts**: `concepts/overview.md` (getting started + uses-clause rule).
- **Version history**: `reference/history.md` lists what changed in each sgcUI release.

Only public and published members are documented. Method bodies, private fields and protected members are intentionally not included.

