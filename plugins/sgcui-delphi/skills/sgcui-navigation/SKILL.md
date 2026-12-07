---
name: sgcui-navigation
description: Use for the eSeGeCe sgcNavigation components in Delphi or C++Builder: navigation bar, navigation tabs, breadcrumb, command palette with action list command source, and the dock manager.
compatibility: Requires Delphi 7 to Delphi 13 (FireMonkey from Delphi XE6), or C++Builder 2007 to 13. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI
---

# sgcNavigation

sgcNavigation is the navigation layer of an sgcUI application: a navigation
bar that works as a sidebar, an accordion or a tree, a tab strip, a
breadcrumb, a command palette and a docking manager. Each one is a framework
neutral model with a VCL control and a FireMonkey control on top, so the
behaviour is the same on both.

## When to use this skill

- Put a sidebar, or a collapsible icon rail, on the left of a form
- Show a menu as an accordion of groups, or as a multi level tree with search
- Open pages as tabs, with close buttons, pinned tabs, drag reorder and tear off
- Show the current location as a breadcrumb that follows the navigation bar
- Give the user a Ctrl+Shift+P command palette over the commands of the application
- Build an IDE style shell with docked, tabbed, auto hidden and floating panels
- Save and restore the tab or the docking layout as JSON

For a toolbar, a status bar or a ribbon, load `sgcui-toolbar` instead. For
the themes and helpers shared by every sgcUI product, load `sgcui-core`. For
dashboard tiles hosted next to the bar, load `sgcui-dashboard`.

## Install and uses clause

The installer registers every component on the SGC Navigation palette page.
The VCL and the FireMonkey controls live in different units, and the items,
tabs, commands and panels live in the framework neutral model units:

| Unit | What it gives you |
| --- | --- |
| `sgcNavigation_VCL` / `sgcNavigation_FMX` | `TsgcVCLNavigationBar` / `TsgcFMXNavigationBar` |
| `sgcNavigation_Tabs_VCL` / `sgcNavigation_Tabs_FMX` | the tabs and the breadcrumb controls |
| `sgcNavigation_Palette_VCL` / `sgcNavigation_Palette_FMX` | the command palette and the action list command source |
| `sgcNavigation_Dock_VCL` / `sgcNavigation_Dock_FMX` | the docking manager |
| `sgcNavigation_Model` | `TsgcNavigationItem`, `nbmSidebar`, `nbmAccordion`, `nbmTree` |
| `sgcNavigation_Tabs` | `TsgcNavigationTab` |
| `sgcNavigation_Palette` | `TsgcCommandPaletteCommand` |
| `sgcNavigation_Dock` | `TsgcDockPanel`, `dplLeft` to `dplFloat`, `dpkTool`, `dpkDocument` |
| `sgcUICore_Theme` | `TsgcUITheme` values such as `utDark` |
| `sgcUICore_Commands` | `TsgcUICommandInfo`, the parameter of the palette `OnExecute` |

FireMonkey controls exist from Delphi XE6. On FireMonkey the `Images`
property needs XE8 and the item hints need 10.1 Berlin.

## Before you start, ask the developer

If your host offers a structured question tool, for example Claude Code's
`AskUserQuestion`, use it. Otherwise ask in chat before writing code:

1. **VCL or FireMonkey?** The class names differ (`TsgcVCL*`, `TsgcFMX*`),
   and so do `Align` values and the units.
2. **Which edition?** sgcNavigation is in the Standard licence bundle and
   above. The Community edition has the bar, the basic tabs and the basic
   breadcrumb only: no command palette, no docking manager, no tab reorder,
   pinned tabs, tear off or `SaveLayout`, no breadcrumb edit mode and no
   `Action` property on the items. Code that uses them does not compile there.
3. **Which bar mode?** `nbmSidebar` is a flat list with group headers,
   `nbmAccordion` expands and collapses groups, `nbmTree` nests items by
   `Depth`. The breadcrumb works best with the tree.
4. **How are pages shown?** One tab per opened item, a single content area
   that is swapped, or documents in a docking manager.
5. **Should the layout survive a restart?** Tabs and the dock manager save
   JSON with `SaveLayout`; decide where the file lives.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcVCLNavigationBar` | Sidebar, accordion or tree, with search, badges and a collapsed icon rail |
| `TsgcVCLNavigationTabs` | Document tabs: sizing, close buttons, list and new tab buttons, reorder, pin, tear off |
| `TsgcVCLNavigationBreadcrumb` | Segment path with chevrons, linked to a bar or filled from `Path` |
| `TsgcVCLCommandPalette` | Fuzzy search popup over commands, with recently used entries |
| `TsgcVCLActionListCommandSource` | Feeds the actions of a `TActionList` to the palette |
| `TsgcVCLDockManager` | IDE style dock site with a document area and JSON layouts |

Every VCL control has a `TsgcFMX*` twin with the same members.

## Quickstart, VCL

A tree bar on the left, a breadcrumb that follows it and a tab per opened item:

```pascal
uses
  SysUtils, Classes, Controls, Forms,
  sgcUICore_Theme, sgcNavigation_Model, sgcNavigation_VCL,
  sgcNavigation_Tabs, sgcNavigation_Tabs_VCL;

procedure TForm1.FormCreate(Sender: TObject);
begin
  FNav := TsgcVCLNavigationBar.Create(Self);
  FNav.Parent := Self;
  FNav.Align := alLeft;
  FNav.Mode := nbmTree;
  FNav.Items.BeginUpdate;
  try
    // Caption and Glyph (a letter or a short symbol drawn in the icon slot)
    FNav.Items.AddItem('Sales', 'S');
    FNav.Items.AddItem('Orders', 'O').Depth := 1;
    FNav.Items.AddItem('Customers', 'C').Depth := 1;
    FNav.Items.AddItem('Inbox', 'I').Badge := '12';
    FNav.Items.AddItem('Settings', 'G');
  finally
    FNav.Items.EndUpdate;
  end;
  FNav.OnItemClick := NavItemClick;

  // the breadcrumb follows the selected item of the bar
  FCrumb := TsgcVCLNavigationBreadcrumb.Create(Self);
  FCrumb.Parent := Self;
  FCrumb.Align := alTop;
  FCrumb.NavigationBar := FNav;

  // one tab per opened item
  FTabs := TsgcVCLNavigationTabs.Create(Self);
  FTabs.Parent := Self;
  FTabs.Align := alTop;
  FTabs.Theme := utDark;
  FNav.Theme := utDark;
  FCrumb.Theme := utDark;
end;

procedure TForm1.NavItemClick(Sender: TObject; aItem: TsgcNavigationItem);
var
  vIndex: Integer;
  oTab: TsgcNavigationTab;
begin
  vIndex := FTabs.Tabs.IndexOfName('item' + IntToStr(aItem.Index));
  if vIndex < 0 then
  begin
    oTab := FTabs.Tabs.AddTab(aItem.Caption, aItem.Glyph);
    oTab.Name := 'item' + IntToStr(aItem.Index);
    vIndex := oTab.Index;
  end;
  FTabs.ActiveIndex := vIndex;
end;
```

`Glyph` is a letter or a short symbol drawn in the icon slot. Assign `Images`
and `ImageIndex` for real icons. A tab can show a page of its own: set its
`Control` to a panel and the strip shows and hides that control.

## Quickstart, FireMonkey

```pascal
uses
  System.Classes, FMX.Types, FMX.Forms,
  sgcUICore_Theme, sgcNavigation_Model, sgcNavigation_FMX;

procedure TForm2.FormCreate(Sender: TObject);
begin
  FNav := TsgcFMXNavigationBar.Create(Self);
  FNav.Parent := Self;
  FNav.Align := TAlignLayout.Left;
  FNav.Mode := nbmAccordion;
  // a group header, then its items
  FNav.Items.AddItem('Main', '', True);
  FNav.Items.AddItem('Dashboard', 'D');
  FNav.Items.AddItem('Reports', 'R');
  FNav.Items.AddItem('System', '', True);
  FNav.Items.AddItem('Settings', 'S');
  FNav.Theme := utDark;
  FNav.OnItemClick := NavItemClick;
end;

procedure TForm2.NavItemClick(Sender: TObject; aItem: TsgcNavigationItem);
begin
  Caption := aItem.Caption;
end;
```

## Building an IDE style shell

The docking manager and the command palette are designed to be used together.
Every dock panel becomes a "Window" command, so the palette doubles as the
window switcher. Registered edition only:

```pascal
uses
  SysUtils, Classes, Controls, ExtCtrls, Forms,
  sgcUICore_Commands, sgcNavigation_Palette, sgcNavigation_Palette_VCL,
  sgcNavigation_Dock, sgcNavigation_Dock_VCL;

procedure TForm1.FormCreate(Sender: TObject);
var
  oPanel: TsgcDockPanel;
  oCommand: TsgcCommandPaletteCommand;
begin
  FLayoutFile := ChangeFileExt(ParamStr(0), '.layout.json');
  FDock := TsgcVCLDockManager.Create(Self);
  FDock.Parent := Self;
  FDock.Align := alClient;
  FDock.Model.BeginUpdate;
  try
    oPanel := FDock.Panels.Add;
    oPanel.Name := 'Explorer'; // the key of the saved layout
    oPanel.Caption := 'Explorer';
    oPanel.Control := DoCreateContent('Explorer');
    oPanel := FDock.Panels.Add;
    oPanel.Name := 'Output';
    oPanel.Caption := 'Output';
    oPanel.Placement := dplBottom;
    oPanel.DockSize := 160;
    oPanel.Control := DoCreateContent('Output');
    oPanel := FDock.Panels.Add;
    oPanel.Name := 'Doc1';
    oPanel.Caption := 'Untitled';
    oPanel.Kind := dpkDocument;
    oPanel.Placement := dplDocument;
    oPanel.Control := DoCreateContent('Document');
  finally
    FDock.Model.EndUpdate;
  end;
  // keep the built-in arrangement, then restore the user's one
  FDefaultLayout := FDock.SaveLayout;
  if FileExists(FLayoutFile) then
    FDock.LoadLayoutFromFile(FLayoutFile);

  // owned by the form: Ctrl+Shift+P opens it
  FPalette := TsgcVCLCommandPalette.Create(Self);
  oCommand := FPalette.Commands.AddCommand('Reset layout', 'Window');
  oCommand.Name := 'window.reset';
  oCommand.OnExecute := ResetLayoutExecute;
  // one "Window" command per dock panel
  FPalette.Sources.AddSource(FDock);
end;

function TForm1.DoCreateContent(const aCaption: string): TPanel;
begin
  // the dock manager parents and sizes the control, it never frees it
  Result := TPanel.Create(Self);
  Result.Caption := aCaption;
end;

procedure TForm1.ResetLayoutExecute(Sender: TObject);
begin
  FDock.LoadLayout(FDefaultLayout);
end;

procedure TForm1.FormDestroy(Sender: TObject);
begin
  FDock.SaveLayoutToFile(FLayoutFile);
end;
```

- `Name` is the key of the saved layout. Panels that a loaded layout does not
  mention are placed by `Placement`, `DockSize` and `GroupName`; panels of one
  side with the same `GroupName` share a tabbed group.
- `DockPanel`, `FloatPanel`, `ClosePanel`, `ShowPanel` and `ActivatePanel` do
  in code what the user does with the mouse. `OnPanelDock` and `OnPanelClose`
  can refuse the change.
- Other command sources plug in the same way. For the actions of the form:
  `cmdActions.ActionList := ActionList1;` and
  `FPalette.Sources.AddSource(cmdActions);`, where `cmdActions` is a
  `TsgcVCLActionListCommandSource`. A navigation bar is a source too.
- Store the recent commands with `FPalette.SaveRecent` and restore them with
  `LoadRecent`. Give own commands a `Name`, because the recent list keys on it
  and captions get translated.

## Things that catch people out

- The tabs and the dock manager never free the `Control` you give them. They
  set its `Parent`, bounds and `Visible`; you own it. Hide a closed tab's page
  in `OnTabClose` if you do not free it yourself.
- Group headers (`IsGroup`) are never selected. In sidebar mode they are
  labels, in accordion mode a click toggles the group. Use a normal item for
  a page.
- `AllowMultiExpand` is False by default, so opening one accordion group
  closes the others.
- An item linked to an `Action` follows the action's `Enabled`. If it does not
  react to clicks, check the action's `OnUpdate`. `Action` does not exist in
  the Community edition; use `OnItemClick` or the item `OnClick` there.
- The palette hooks the keys of its owner form. Create it with the form as
  owner, or it never sees Ctrl+Shift+P. On Android and iOS there is no
  shortcut: call `Show`.
- The collapse animation (`AnimateCollapse`) only runs at run time. At design
  time the width changes at once.
- Floating dock windows do not exist on iOS and Android and are off by default
  on FireMonkey for Linux.

## Routing

- **Find a component**: `reference/components-index.md` lists every component and its `unit`, grouped by module.
- **Uses clause**: add the component's `unit:` value (shown on its API page) to your `uses` clause. Nothing compiles without it.
- **API detail**: `reference/api/<Component>.md` has the Properties, Events and Methods, each in both Delphi and C++Builder form. Where the help documents a component, the page also opens with an `Overview` section (what it is and how to set it up) and ends with `Method details` (parameters, return value, remarks and examples for each documented method).
- **Option / enum / event types**: property and event types link to `reference/types/<TypeName>.md`, which documents the sub-properties of option classes, the values of enums, and the parameter list of event handlers.
- **Examples**: `examples/index.md` is the full demo catalog; `examples/<Component>.md` is a focused, real usage snippet.
- **Concepts**: `concepts/overview.md` (getting started + uses-clause rule).
- **Version history**: `reference/history.md` lists what changed in each sgcUI release.

Only public and published members are documented. Method bodies, private fields and protected members are intentionally not included.

