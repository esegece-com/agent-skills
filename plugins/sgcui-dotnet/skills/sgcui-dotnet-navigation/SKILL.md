---
name: sgcui-dotnet-navigation
description: Use for the eSeGeCe sgcNavigation controls in C# or .NET (WinForms, WPF, Avalonia): navigation bar, navigation tabs, breadcrumb, command palette and the dock manager.
compatibility: Requires .NET 8 to 10 or .NET Framework 4.7.2 on Windows for the WinForms and WPF controls, .NET 8 to 10 with Avalonia 12 for the Avalonia controls; the models also target .NET Standard 2.0 and .NET 6. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI .NET
---

# sgcNavigation .NET

sgcNavigation gives a .NET desktop application its shell: a navigation bar
(sidebar, accordion or tree, with a collapsible rail and a search box), a tab
strip, a breadcrumb, a docking manager and a command palette. Each control
owns a framework neutral model (`TsgcNavigationModel`,
`TsgcNavigationTabsModel`, `TsgcNavigationBreadcrumbModel`,
`TsgcDockManagerModel`, `TsgcCommandPaletteModel`) and the WinForms, WPF and
Avalonia hosts only paint it and route input, so the code that fills the
items is the same on the three hosts.

## When to use this skill

- Add a sidebar with icons, badges, a footer section and a collapsed rail
- Show a tree or an accordion of pages, with a filter box
- Open pages as tabs that can be closed, reordered and pinned
- Show the path of the current page as a breadcrumb that follows the bar
- Build an IDE style shell with dockable tool panels and document tabs
- Give the user a Ctrl+Shift+P command palette over the shell commands
- Bind navigation items to `ICommand` objects of a view model

For toolbars, a ribbon and a status bar, load `sgcui-dotnet-toolbar`. For
step by step flows, load `sgcui-dotnet-wizard`. Themes, the application
theme and high contrast are in `sgcui-dotnet-core`.

## Install

| Package | What it gives you |
| --- | --- |
| `esegece.sgcNavigation` | the models, every host references it |
| `esegece.sgcNavigation.WinForms` | `TsgcWinFormsNavigationBar`, `...NavigationTabs`, `...NavigationBreadcrumb`, `TsgcWinFormsDockManager`, `TsgcWinFormsCommandPalette` |
| `esegece.sgcNavigation.Wpf` | the `TsgcWpf*` controls |
| `esegece.sgcNavigation.Avalonia` | the `TsgcAvalonia*` controls |

The Community packages have the same ids with a `.Community` suffix, for
example `esegece.sgcNavigation.Wpf.Community`. Every type is in the
`esegece.sgcNavigation` namespace on the three hosts. In XAML, WPF and
Avalonia use one namespace for every sgcUI product:

```
xmlns:sgc="https://www.esegece.com/sgcui"
```

The WinForms and WPF hosts target net472 and net8.0-windows to
net10.0-windows. The Avalonia host targets net8.0 to net10.0 (Avalonia 12).

## Before you start, ask the developer

If your host offers a structured question tool, for example Claude Code's
`AskUserQuestion`, use it. Otherwise ask in chat before writing code:

1. **WinForms, WPF or Avalonia?** The models and their members are the same,
   only the control prefix and the start up code differ.
2. **Which edition?** Community has the bar (sidebar, accordion, tree,
   search, rail), the tab strip and the breadcrumb. The Registered edition adds
   the docking manager, the command palette, tab reorder by drag, pinned
   tabs, tear-off, `SaveLayout` / `LoadLayout` of the tabs, breadcrumb path
   editing and the `Command` binding of the items.
3. **Which .NET version?** WinForms and WPF need Windows; Avalonia also runs
   on Linux and macOS.
4. **What is the shell?** A sidebar that swaps pages, tabs per open page, or
   dockable panels around documents.

## Components in this skill

| WinForms | WPF | Avalonia | Use it for |
| --- | --- | --- | --- |
| `TsgcWinFormsNavigationBar` | `TsgcWpfNavigationBar` | `TsgcAvaloniaNavigationBar` | Sidebar, accordion or tree (`Mode`: `nbmSidebar`, `nbmAccordion`, `nbmTree`) |
| `TsgcWinFormsNavigationTabs` | `TsgcWpfNavigationTabs` | `TsgcAvaloniaNavigationTabs` | Closable tab strip with new and list buttons |
| `TsgcWinFormsNavigationBreadcrumb` | `TsgcWpfNavigationBreadcrumb` | `TsgcAvaloniaNavigationBreadcrumb` | Path of the current page, linked to a bar by `NavigationBar` |
| `TsgcWinFormsDockManager` | `TsgcWpfDockManager` | `TsgcAvaloniaDockManager` | Docked, auto hide and floating panels and document tabs (Registered) |
| `TsgcWinFormsCommandPalette` | `TsgcWpfCommandPalette` | `TsgcAvaloniaCommandPalette` | Fuzzy searched list of commands (Registered) |

The items of the bar are `TsgcNavigationItem` objects in `Items`, the tabs
are `TsgcNavigationTab` objects in `Tabs`, the panels are `TsgcDockPanel`
objects in `Panels`. The collections are filled in code on every host; the
XAML declares the controls and their scalar properties.

## Quickstart, WinForms

```csharp
using System.Drawing;
using System.Windows.Forms;
using esegece.sgcNavigation;

namespace NavSample
{
    public class TShellForm : Form
    {
        private readonly TsgcWinFormsNavigationBar FNav;
        private readonly TsgcWinFormsNavigationTabs FTabs;
        private readonly TsgcWinFormsNavigationBreadcrumb FCrumbs;
        private readonly Label FPage;

        public TShellForm()
        {
            Text = "Shell";
            ClientSize = new Size(1000, 640);

            FNav = new TsgcWinFormsNavigationBar();
            FNav.Dock = DockStyle.Left;
            FNav.Mode = TsgcNavigationMode.nbmTree;
            FNav.ShowSearch = true;
            FNav.ShowMenuButton = true; // folds the bar into the icon rail
            // a flat list: an item followed by deeper items is their parent
            DoAddItem("Sales", 0);
            DoAddItem("Orders", 1);
            DoAddItem("Customers", 1);
            DoAddItem("Reports", 0);
            TsgcNavigationItem oSettings = FNav.Items.Add();
            oSettings.Caption = "Settings";
            oSettings.Placement = TsgcNavigationItemPlacement.nipFooter;
            FNav.OnItemClick = NavItemClick;

            FCrumbs = new TsgcWinFormsNavigationBreadcrumb();
            FCrumbs.Dock = DockStyle.Top;
            FCrumbs.NavigationBar = FNav; // follows the selected item and its parents

            FTabs = new TsgcWinFormsNavigationTabs();
            FTabs.Dock = DockStyle.Top;
            FTabs.OnTabChange = TabsChange;
            FTabs.OnTabClose = TabsClose;

            FPage = new Label();
            FPage.Dock = DockStyle.Fill;
            FPage.Padding = new Padding(16);

            // WinForms docks the last added control first
            Controls.Add(FPage);
            Controls.Add(FTabs);
            Controls.Add(FCrumbs);
            Controls.Add(FNav);
        }

        private void DoAddItem(string aCaption, int aDepth)
        {
            TsgcNavigationItem oItem = FNav.Items.Add();
            oItem.Caption = aCaption;
            oItem.Depth = aDepth;
        }

        private void NavItemClick(object Sender, TsgcNavigationItem aItem)
        {
            // one tab per page: activate it when it is already open
            int vIndex = FTabs.Tabs.IndexOfName(aItem.Caption);
            if (vIndex < 0)
            {
                TsgcNavigationTab oTab = FTabs.Tabs.AddTab(aItem.Caption);
                oTab.Name = aItem.Caption;
                vIndex = oTab.Index;
            }
            FTabs.ActiveIndex = vIndex;
        }

        private void TabsChange(object Sender)
        {
            FPage.Text = FTabs.ActiveIndex >= 0 ? FTabs.Tabs[FTabs.ActiveIndex].Caption : "";
        }

        private void TabsClose(object Sender, int aIndex, ref bool aAllow)
        {
            // keep a tab with unsaved changes open
            aAllow = !FTabs.Tabs[aIndex].Modified;
        }
    }
}
```

A tab can also own its page: set `TsgcNavigationTab.Control` to a control and
the strip shows it while the tab is active and hides it otherwise. You still
place that control on the form yourself.

## Quickstart, WPF

```xml
<Window x:Class="NavSample.TShellWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        Title="Shell" Width="1000" Height="640">
    <DockPanel>
        <sgc:TsgcWpfNavigationBar x:Name="Nav" DockPanel.Dock="Left" Mode="nbmTree"
                                  ShowSearch="True" ShowMenuButton="True" AnimateCollapse="True" />
        <sgc:TsgcWpfNavigationBreadcrumb x:Name="Crumbs" DockPanel.Dock="Top" Height="32" />
        <sgc:TsgcWpfNavigationTabs x:Name="Tabs" DockPanel.Dock="Top" Height="34" />
        <ContentControl x:Name="Page" Margin="16" />
    </DockPanel>
</Window>
```

```csharp
using System.Windows;
using System.Windows.Controls;
using esegece.sgcNavigation;

namespace NavSample
{
    public partial class TShellWindow : Window
    {
        public TShellWindow()
        {
            InitializeComponent();
            DoAddItem("Sales", 0);
            DoAddItem("Orders", 1);
            DoAddItem("Customers", 1);
            DoAddItem("Reports", 0);
            Nav.OnItemClick = NavItemClick;
            Crumbs.NavigationBar = Nav;
            Tabs.OnTabChange = TabsChange;
        }

        private void DoAddItem(string aCaption, int aDepth)
        {
            TsgcNavigationItem oItem = Nav.Items.Add();
            oItem.Caption = aCaption;
            oItem.Depth = aDepth;
        }

        private void NavItemClick(object Sender, TsgcNavigationItem aItem)
        {
            int vIndex = Tabs.Tabs.IndexOfName(aItem.Caption);
            if (vIndex < 0)
            {
                TsgcNavigationTab oTab = Tabs.Tabs.AddTab(aItem.Caption);
                oTab.Name = aItem.Caption;
                vIndex = oTab.Index;
            }
            Tabs.ActiveIndex = vIndex;
        }

        private void TabsChange(object Sender)
        {
            Page.Content = Tabs.ActiveIndex >= 0
                ? new TextBlock { Text = Tabs.Tabs[Tabs.ActiveIndex].Caption } : null;
        }
    }
}
```

The images of the bar and the tabs are `Images` (an `IList<ImageSource>` on
WPF, `IList<IImage>` on Avalonia, an `ImageList` on WinForms) indexed by
`ImageIndex`.

## Quickstart, Avalonia

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        x:Class="NavSample.TShellAvaloniaWindow"
        Title="Shell" Width="1000" Height="640">
    <DockPanel>
        <sgc:TsgcAvaloniaNavigationBar x:Name="Nav" DockPanel.Dock="Left" Mode="nbmSidebar"
                                       ShowMenuButton="True" />
        <sgc:TsgcAvaloniaNavigationTabs x:Name="Tabs" DockPanel.Dock="Top" Height="34" />
        <ContentControl x:Name="Page" Margin="16" />
    </DockPanel>
</Window>
```

```csharp
using Avalonia.Controls;
using esegece.sgcNavigation;

namespace NavSample
{
    public partial class TShellAvaloniaWindow : Window
    {
        public TShellAvaloniaWindow()
        {
            InitializeComponent();
            Nav.Items.Add().Caption = "Inbox";
            Nav.Items.Add().Caption = "Calendar";
            TsgcNavigationItem oItem = Nav.Items.Add();
            oItem.Caption = "Tasks";
            oItem.Badge = "3";
            Nav.OnItemClick = NavItemClick;
            Nav.SelectedIndex = 0;
        }

        private void NavItemClick(object Sender, TsgcNavigationItem aItem)
        {
            int vIndex = Tabs.Tabs.IndexOfName(aItem.Caption);
            if (vIndex < 0)
            {
                TsgcNavigationTab oTab = Tabs.Tabs.AddTab(aItem.Caption);
                oTab.Name = aItem.Caption;
                vIndex = oTab.Index;
            }
            Tabs.ActiveIndex = vIndex;
            Page.Content = aItem.Caption;
        }
    }
}
```

## Building an IDE style shell (Registered)

The docking manager hosts tool panels on the four sides, a document area with
its own tab strip, auto hide flyouts and floating windows. The command palette
lists the commands of any `IsgcUICommandSource` you add to `Sources` (the dock
manager, the navigation bar, the toolbar and the ribbon of `sgcToolbar`) plus
its own `Commands`. Both are Registered only: in a Community build the classes
do not exist.

```csharp
// Registered edition: TsgcWpfDockManager and TsgcWpfCommandPalette
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using esegece.sgcNavigation;

namespace NavSample
{
    public class TIdeWindow : Window
    {
        private readonly TsgcWpfDockManager FDock;
        private readonly TsgcWpfCommandPalette FPalette;
        private readonly string FDefaultLayout;

        public TIdeWindow()
        {
            Title = "IDE";
            Width = 1100;
            Height = 720;
            FDock = new TsgcWpfDockManager();
            Content = FDock;

            FDock.Panels.BeginUpdate();
            try
            {
                DoAddTool("Explorer", TsgcDockPlacement.dplLeft, 240, new TreeView());
                DoAddTool("Output", TsgcDockPlacement.dplBottom, 160, new TextBox());
                TsgcDockPanel oDocument = FDock.Panels.Add();
                oDocument.Name = "main.cs";
                oDocument.Caption = "main.cs";
                oDocument.Kind = TsgcDockPanelKind.dpkDocument;
                oDocument.Control = new TextBox { AcceptsReturn = true };
            }
            finally
            {
                FDock.Panels.EndUpdate();
            }
            FDock.Model.SetAutoHide(FDock.Model.FindPanel("Output"), true);
            // the layout is JSON: keep the default to reset, save the user's on close
            FDefaultLayout = FDock.SaveLayout();

            FPalette = new TsgcWpfCommandPalette();
            FPalette.OwnerWindow = this;
            FPalette.Sources.AddSource(FDock); // every panel becomes a command
            FPalette.Commands.AddCommand("Reset layout", "View").OnExecute =
                s => FDock.LoadLayout(FDefaultLayout);
        }

        private void DoAddTool(string aName, TsgcDockPlacement aPlacement, int aSize, UIElement aControl)
        {
            // Name identifies the panel in the saved layout: keep it stable
            TsgcDockPanel oPanel = FDock.Panels.Add();
            oPanel.Name = aName;
            oPanel.Caption = aName;
            oPanel.Placement = aPlacement;
            oPanel.DockSize = aSize;
            oPanel.Control = aControl;
        }

        // MVVM: an item of the bar runs a view model command (Registered)
        public static void BindCommand(TsgcWpfNavigationBar aNav, ICommand aOpen)
        {
            TsgcNavigationItem oItem = aNav.Items.Add();
            oItem.Caption = "Orders";
            oItem.Command = aOpen;
            oItem.CommandParameter = "orders";
        }
    }
}
```

`SaveLayout` / `LoadLayout` (also `SaveLayoutToFile` / `LoadLayoutFromFile`)
store the dock state, the floating windows and the auto hide panels as JSON;
a panel is matched by `Name` when the layout loads. `OnRestorePanel` lets you
recreate a panel that the saved layout names but the application has not
created yet. The tab strip has its own `SaveLayout` / `LoadLayout` for the tab
order, the pinned tabs and the active tab (tabs with a `Name`).

On WinForms set `TsgcWinFormsCommandPalette.OwnerForm`, on Avalonia
`TsgcAvaloniaCommandPalette.Owner` (a `TopLevel`). `ShortCut` is the key
gesture that opens the palette, and `Show()` opens it from code.

## Things that catch people out

- The bar is a flat list. `Depth` makes the tree: an item followed by items
  with a greater `Depth` is their parent. In accordion mode a top item with
  `IsGroup = true` is a group header.
- `Placement = nipFooter` only works on a top level item; it pins the item and
  its children at the bottom of the bar.
- `Command` and `CommandParameter` of an item compile only in the Registered
  edition; in Community use `OnItemClick` or the item `OnClick`.
- In Community, `Pinned` always reads false, drag reorder and tear-off are
  off, `SaveLayout` / `LoadLayout` of the tabs and the breadcrumb edit mode do
  not exist, and the dock manager and the palette classes are not compiled.
  Code that uses them needs `#if !SGC_COMMUNITY` when one project builds both
  editions.
- `OnTabClose` gets the index and a `ref bool aAllow`; set it false to keep
  the tab. It also fires for Ctrl+W and Ctrl+F4 when `HandleCloseShortcuts` is
  true.
- The events are delegate properties, not C# events: assign with `=`, and a
  second assignment replaces the first handler.
- The models are not thread safe. Change items, tabs and panels on the UI
  thread (`Control.BeginInvoke`, `Dispatcher.BeginInvoke`,
  `Dispatcher.UIThread.Post`).
- `Width`, `ExpandedWidth` and `CollapsedWidth` of the bar are device
  independent units on WPF and Avalonia; `Collapsed` switches between the two
  widths, animated when `AnimateCollapse` is true.

## Routing

- **API detail**: `reference/api/<Component>.md` has the properties, events and methods, each with its C# signature and, where the help documents it, a description. A documented component also has an `## Overview` section and a `## Method details` section with each method's parameters, return value, remarks and C# example.
- **Option / enum / delegate types**: property and event types link to `reference/types/<TypeName>.md`.
- **Examples**: `examples/<Component>.md` is a trimmed snippet from the shipped demo; `examples/index.md` maps every component to its demo.
- **Getting started**: `concepts/overview.md` covers the packages, the namespaces, the host naming rule and XAML.

## What is documented

Public instance properties, events and methods declared anywhere in the
library's own class chain. Members inherited from the .NET base classes are
left out, as are internals, so a page shows the surface a caller writes
against and nothing else.

If a component you need is not here, read `concepts/coverage.md` in the
`sgcui-dotnet` skill before assuming a different name for it.
The .NET assemblies carry fewer components than the Delphi library, and saying
so is more useful than guessing an API that does not exist.
