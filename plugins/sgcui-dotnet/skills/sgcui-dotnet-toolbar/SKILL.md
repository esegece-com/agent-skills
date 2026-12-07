---
name: sgcui-dotnet-toolbar
description: Use for the eSeGeCe sgcToolbar controls in C# or .NET (WinForms, WPF, Avalonia): toolbar, status bar, ribbon and ribbon backstage.
compatibility: Requires .NET 8 to 10 or .NET Framework 4.7.2 on Windows for the WinForms and WPF controls, .NET 8 to 10 with Avalonia 12 for the Avalonia controls; the models also target .NET Standard 2.0 and .NET 6. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI .NET
---

# sgcToolbar .NET

sgcToolbar gives a .NET desktop application its command surface: a toolbar
with buttons, toggles, dropdowns and an overflow menu, a status bar with text,
progress and indicator panels, and an Office style ribbon with tabs, groups,
galleries, a quick access toolbar, a backstage and KeyTips. Every control
paints a framework neutral model (`TsgcToolbarModel`, `TsgcStatusBarModel`,
`TsgcRibbonModel`), so the code that builds the items is the same on
WinForms, WPF and Avalonia.

## When to use this skill

- Add a toolbar with icons, captions, toggle groups and badges
- Show progress and connection state in a status bar, from a worker thread
- Build a ribbon with contextual tabs, galleries, combo boxes and a backstage
- Declare the whole ribbon in XAML on WPF or Avalonia
- Let the keyboard drive the ribbon with Alt and KeyTips
- Bind toolbar and ribbon items to `ICommand` objects of a view model

For the navigation bar, tabs, docking and the command palette, load
`sgcui-dotnet-navigation`. Themes and high contrast are in
`sgcui-dotnet-core`.

## Install

| Package | What it gives you |
| --- | --- |
| `esegece.sgcToolbar` | the models, every host references it |
| `esegece.sgcToolbar.WinForms` | `TsgcWinFormsToolbar`, `TsgcWinFormsStatusBar`, `TsgcWinFormsRibbon` |
| `esegece.sgcToolbar.Wpf` | `TsgcWpfToolbar`, `TsgcWpfStatusBar`, `TsgcWpfRibbon` and its XAML declarations |
| `esegece.sgcToolbar.Avalonia` | `TsgcAvaloniaToolbar`, `TsgcAvaloniaStatusBar`, `TsgcAvaloniaRibbon` and its XAML declarations |

Community packages add `.Community` to the id, for example
`esegece.sgcToolbar.WinForms.Community`. The namespace is
`esegece.sgcToolbar` on every host, and the XAML namespace is the sgcUI one:

```
xmlns:sgc="https://www.esegece.com/sgcui"
```

## Before you start, ask the developer

If your host offers a structured question tool, for example Claude Code's
`AskUserQuestion`, use it. Otherwise ask in chat before writing code:

1. **WinForms, WPF or Avalonia?** The item model is the same; WPF and Avalonia
   can also declare the ribbon in XAML.
2. **Which edition?** Community has the toolbar and the status bar. The
   ribbon, the toolbar overflow menu and the `Command` binding of the items
   are Registered only.
3. **Toolbar or ribbon?** A ribbon replaces the menu and the toolbar of a
   document style application; a toolbar fits a tool window or a dialog.
4. **Does a background job report progress?** Then plan the status bar panels
   and use the thread safe setters shown below.

## Components in this skill

| WinForms | WPF | Avalonia | Use it for |
| --- | --- | --- | --- |
| `TsgcWinFormsToolbar` | `TsgcWpfToolbar` | `TsgcAvaloniaToolbar` | Buttons, toggles, dropdowns, labels, separators, spacers (`TsgcToolbarItemKind`) |
| `TsgcWinFormsStatusBar` | `TsgcWpfStatusBar` | `TsgcAvaloniaStatusBar` | Text, progress and indicator panels (`TsgcStatusPanelKind`) |
| `TsgcWinFormsRibbon` | `TsgcWpfRibbon` | `TsgcAvaloniaRibbon` | Tabs, groups, items, galleries, QAT, backstage, KeyTips (Registered) |

Toolbar items are `TsgcToolbarItem` objects in `Items`, status panels are
`TsgcStatusBarPanel` objects in `Panels`. The ribbon model is `Model.Tabs`,
each `TsgcRibbonTab` has `Groups`, each `TsgcRibbonGroup` has `Items`
(`TsgcRibbonItem`, kinds `rikButton` to `rikLabel`, sizes `risLarge` and
`risSmall`).

## Quickstart, WinForms

```csharp
using System.Drawing;
using System.Windows.Forms;
using esegece.sgcToolbar;

namespace ToolbarSample
{
    public class TEditorForm : Form
    {
        private readonly TsgcWinFormsToolbar FTools;
        private readonly TsgcWinFormsStatusBar FStatus;
        private readonly TextBox FMemo;

        public TEditorForm()
        {
            Text = "Editor";
            ClientSize = new Size(900, 600);
            FMemo = new TextBox();
            FMemo.Multiline = true;
            FMemo.Dock = DockStyle.Fill;

            FTools = new TsgcWinFormsToolbar();
            FTools.Dock = DockStyle.Top;
            FTools.ShowCaptions = true;
            DoAddButton("New", TsgcToolbarItemKind.tikButton);
            DoAddButton("Save", TsgcToolbarItemKind.tikButton);
            FTools.Items.Add().Kind = TsgcToolbarItemKind.tikSeparator;
            DoAddButton("Wrap", TsgcToolbarItemKind.tikToggle).Down = true;
            FTools.OnItemClick = ToolsItemClick;

            FStatus = new TsgcWinFormsStatusBar();
            FStatus.Dock = DockStyle.Bottom;
            TsgcStatusBarPanel oPanel = FStatus.Panels.Add();
            oPanel.Text = "Ready";
            oPanel.Spring = true; // takes the free width
            oPanel = FStatus.Panels.Add();
            oPanel.Kind = TsgcStatusPanelKind.spkProgress;
            oPanel.Width = 120;
            oPanel = FStatus.Panels.Add();
            oPanel.Kind = TsgcStatusPanelKind.spkIndicator;
            oPanel.Text = "Online";
            oPanel.IndicatorState = TsgcStatusIndicatorState.sisOk;

            Controls.Add(FMemo);
            Controls.Add(FTools);
            Controls.Add(FStatus);
        }

        private TsgcToolbarItem DoAddButton(string aCaption, TsgcToolbarItemKind aKind)
        {
            TsgcToolbarItem oItem = FTools.Items.Add();
            oItem.Caption = aCaption;
            oItem.Kind = aKind;
            oItem.Hint = aCaption;
            return oItem;
        }

        private void ToolsItemClick(object Sender, TsgcToolbarItem aItem)
        {
            if (aItem.Caption == "Wrap")
                FMemo.WordWrap = aItem.Down;
            FStatus.SetPanelText(0, aItem.Caption);
        }
    }
}
```

A toggle with a `GroupIndex` above 0 behaves as a radio group: one item of the
group is `Down` at a time. `Images` (an `ImageList` on WinForms,
`IList<ImageSource>` on WPF, `IList<IImage>` on Avalonia) is indexed by
`ImageIndex`; `Glyph` draws a character of an icon font instead.

## Quickstart, WPF

The controls go in XAML, the items in code:

```xml
<Window x:Class="ToolbarSample.TEditorWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        Title="Editor" Width="900" Height="600">
    <DockPanel>
        <sgc:TsgcWpfToolbar x:Name="Tools" DockPanel.Dock="Top" ShowCaptions="True" />
        <sgc:TsgcWpfStatusBar x:Name="Status" DockPanel.Dock="Bottom" />
        <TextBox x:Name="Memo" AcceptsReturn="True" />
    </DockPanel>
</Window>
```

```csharp
using System.Threading;
using System.Threading.Tasks;
using System.Windows;
using esegece.sgcToolbar;

namespace ToolbarSample
{
    public partial class TEditorWindow : Window
    {
        public TEditorWindow()
        {
            InitializeComponent();
            Tools.Items.Add().Caption = "Export";
            Tools.OnItemClick = ToolsItemClick;
            TsgcStatusBarPanel oPanel = Status.Panels.Add();
            oPanel.Text = "Ready";
            oPanel.Spring = true;
            oPanel = Status.Panels.Add();
            oPanel.Kind = TsgcStatusPanelKind.spkProgress;
            oPanel.Width = 160;
        }

        private void ToolsItemClick(object Sender, TsgcToolbarItem aItem)
        {
            // the panel setters are thread safe: no Dispatcher call is needed
            Task.Run(() =>
            {
                for (int i = 0; i <= 100; i += 10)
                {
                    Status.SetPanelText(0, "Exporting " + i + "%");
                    Status.SetProgress(1, i);
                    Thread.Sleep(100);
                }
                Status.SetPanelText(0, "Done");
            });
        }
    }
}
```

`SetPanelText`, `SetProgress`, `SetIndicator` and `SetPanelVisible` may be
called from any thread on the three hosts: the model guards the values and
the control repaints on the UI thread. Writing `Panels[i].Text` directly is a
UI thread operation.

## Quickstart, Avalonia

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        x:Class="ToolbarSample.TEditorAvaloniaWindow"
        Title="Editor" Width="900" Height="600">
    <DockPanel>
        <sgc:TsgcAvaloniaToolbar x:Name="Tools" DockPanel.Dock="Top" ShowCaptions="True" />
        <sgc:TsgcAvaloniaStatusBar x:Name="Status" DockPanel.Dock="Bottom" />
        <TextBox AcceptsReturn="True" />
    </DockPanel>
</Window>
```

```csharp
using Avalonia.Controls;
using esegece.sgcToolbar;

namespace ToolbarSample
{
    public partial class TEditorAvaloniaWindow : Window
    {
        public TEditorAvaloniaWindow()
        {
            InitializeComponent();
            Tools.Items.Add().Caption = "Open";
            Tools.Items.Add().Caption = "Save";
            Tools.OnItemClick = (s, aItem) => Status.SetPanelText(0, aItem.Caption);
            Status.Panels.Add().Spring = true;
            TsgcStatusBarPanel oPanel = Status.Panels.Add();
            oPanel.Kind = TsgcStatusPanelKind.spkIndicator;
            oPanel.Text = "Server";
            oPanel.IndicatorState = TsgcStatusIndicatorState.sisWarning;
        }
    }
}
```

## A ribbon declared in XAML (Registered)

On WPF the tabs, groups, items, gallery items and backstage commands are
declarations (`TsgcWpfRibbonTab`, `TsgcWpfRibbonGroup`, `TsgcWpfRibbonItem`,
`TsgcWpfRibbonGalleryItem`, `TsgcWpfRibbonBackstageCommand`,
`TsgcWpfRibbonBackstagePage`). Avalonia has the same set with the
`TsgcAvalonia` prefix and the same attributes.

```xml
<Window x:Class="ToolbarSample.TRibbonWindow_reg"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        Title="Ribbon" Width="1000" Height="640">
    <DockPanel>
        <sgc:TsgcWpfRibbon x:Name="Ribbon" DockPanel.Dock="Top" ApplicationButtonCaption="File"
                           QuickAccessNames="Save,Undo">
            <sgc:TsgcWpfRibbonTab Caption="Home" KeyTip="H">
                <sgc:TsgcWpfRibbonGroup Caption="Clipboard">
                    <sgc:TsgcWpfRibbonItem Name="Paste" Caption="Paste" Size="risLarge" KeyTip="V" />
                    <sgc:TsgcWpfRibbonItem Name="Cut" Caption="Cut" KeyTip="X" />
                    <sgc:TsgcWpfRibbonItem Name="Copy" Caption="Copy" KeyTip="C" />
                </sgc:TsgcWpfRibbonGroup>
                <sgc:TsgcWpfRibbonGroup Caption="Font">
                    <sgc:TsgcWpfRibbonItem Name="Bold" Kind="rikToggle" Caption="Bold" KeyTip="1" />
                    <sgc:TsgcWpfRibbonItem Name="Italic" Kind="rikToggle" Caption="Italic" KeyTip="2" />
                </sgc:TsgcWpfRibbonGroup>
            </sgc:TsgcWpfRibbonTab>
            <sgc:TsgcWpfRibbonTab Caption="View" KeyTip="W">
                <sgc:TsgcWpfRibbonGroup Caption="Theme">
                    <sgc:TsgcWpfRibbonItem Name="Light" Kind="rikToggle" GroupIndex="1" Caption="Light" Down="True" />
                    <sgc:TsgcWpfRibbonItem Name="Dark" Kind="rikToggle" GroupIndex="1" Caption="Dark" />
                </sgc:TsgcWpfRibbonGroup>
                <sgc:TsgcWpfRibbonGroup Caption="Document" Visible="False">
                    <sgc:TsgcWpfRibbonItem Name="Save" Caption="Save" />
                    <sgc:TsgcWpfRibbonItem Name="Undo" Caption="Undo" />
                </sgc:TsgcWpfRibbonGroup>
            </sgc:TsgcWpfRibbonTab>
            <sgc:TsgcWpfRibbon.BackstageCommands>
                <sgc:TsgcWpfRibbonBackstageCommand Name="Open" Caption="Open" KeyTip="O" />
                <sgc:TsgcWpfRibbonBackstageCommand Name="Info" Caption="Info" Kind="rbkPage" PageIndex="0" />
            </sgc:TsgcWpfRibbon.BackstageCommands>
            <sgc:TsgcWpfRibbon.BackstagePages>
                <sgc:TsgcWpfRibbonBackstagePage>
                    <TextBlock Margin="24" Text="Document information" />
                </sgc:TsgcWpfRibbonBackstagePage>
            </sgc:TsgcWpfRibbon.BackstagePages>
        </sgc:TsgcWpfRibbon>
        <TextBox x:Name="Memo" AcceptsReturn="True" />
    </DockPanel>
</Window>
```

```csharp
// Registered edition: the ribbon is not compiled in Community
using System.Windows;
using System.Windows.Input;
using esegece.sgcToolbar;

namespace ToolbarSample
{
    public partial class TRibbonWindow_reg : Window
    {
        public TRibbonWindow_reg()
        {
            InitializeComponent();
            Ribbon.OnItemClick = RibbonItemClick;
            Ribbon.OnBackstageCommand = (s, aCommand) => Title = "Ribbon: " + aCommand.Caption;
        }

        private void RibbonItemClick(object Sender, TsgcRibbonItem aItem)
        {
            switch (aItem.Name)
            {
                case "Bold":
                    Memo.FontWeight = aItem.Down ? FontWeights.Bold : FontWeights.Normal;
                    break;
                case "Copy":
                    Memo.Copy();
                    break;
            }
        }

        // MVVM: run a view model command instead of a click handler
        public void BindPaste(ICommand aPaste)
        {
            TsgcRibbonItem oItem = Ribbon.Model.FindItem("Paste");
            if (oItem != null)
                oItem.Command = aPaste;
        }
    }
}
```

On WinForms there is no XAML: build the same model in code.

```csharp
// Registered edition: the ribbon is not compiled in Community
using System.Windows.Forms;
using esegece.sgcToolbar;

namespace ToolbarSample
{
    public class TRibbonForm : Form
    {
        private readonly TsgcWinFormsRibbon FRibbon;

        public TRibbonForm()
        {
            FRibbon = new TsgcWinFormsRibbon();
            FRibbon.Dock = DockStyle.Top;
            TsgcRibbonTab oTab = FRibbon.Model.Tabs.Add();
            oTab.Caption = "Home";
            oTab.KeyTip = "H";
            TsgcRibbonGroup oGroup = oTab.Groups.Add();
            oGroup.Caption = "Clipboard";
            TsgcRibbonItem oItem = oGroup.Items.Add();
            oItem.Name = "Paste";
            oItem.Caption = "Paste";
            oItem.Size = TsgcRibbonItemSize.risLarge;
            oItem = oGroup.Items.Add();
            oItem.Name = "Bold";
            oItem.Caption = "Bold";
            oItem.Kind = TsgcRibbonItemKind.rikToggle;
            FRibbon.OnItemClick = (s, aItem) => Text = aItem.Name;
            Controls.Add(FRibbon);
        }
    }
}
```

## Things that catch people out

- The ribbon, the toolbar overflow menu and `Command` / `CommandParameter` of
  toolbar and ribbon items compile only in the Registered edition. A project
  that builds both editions puts that code under `#if !SGC_COMMUNITY`.
- Find ribbon items by `Name` with `Model.FindItem`; the declarations and the
  model objects are different objects, and the model is rebuilt when a
  declaration is added or removed.
- `QuickAccessNames` lists item names. An item that must be in the quick
  access toolbar but in no tab goes in a group with `Visible="False"`.
- KeyTips hook the window keys while the ribbon is loaded (a bare Alt or F10
  shows them). A WPF `Menu` with access keys in the same window does not work
  together with the KeyTips.
- The events are delegate properties (`OnItemClick = handler`), not C#
  events: a second assignment replaces the first handler.
- Only the status bar setters (`SetPanelText`, `SetProgress`, `SetIndicator`,
  `SetPanelVisible`) are thread safe. Add or change toolbar items, ribbon items
  and panels on the UI thread.
- Colours such as `BadgeColor` and `AccentColor` are ARGB `uint` values, not
  `Color` or `Brush`.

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
