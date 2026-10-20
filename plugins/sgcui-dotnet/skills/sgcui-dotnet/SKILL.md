---
name: sgcui-dotnet
description: Index of the eSeGeCe sgcUI visual component suite for C# and .NET (WinForms, WPF and Avalonia): grid, editors, navigation, toolbar and ribbon, charts, gauges, dashboard, pivot grid, planner, diagram, wizard, maps, PDF, reports and rich text editor. Use to find which sgcUI product, assembly and class does a job, how a Delphi sgcUI component is named in .NET, or what changed in a release.
compatibility: Requires .NET 8 to 10 or .NET Framework 4.7.2 on Windows for the WinForms and WPF controls, .NET 8 to 10 with Avalonia 12 for the Avalonia controls; the models also target .NET Standard 2.0 and .NET 6. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI .NET
---

# sgcUI .NET

sgcUI is the eSeGeCe suite of visual components for .NET: grids, editors,
navigation, toolbars and ribbons, charts, gauges, dashboards, pivot grids,
planners, diagrams, wizards, maps, PDF, reports and rich text. Every product
ships a WinForms, a WPF and an Avalonia control over one shared model. This
skill is the map of the suite. It tells you which product does a job, which
skill holds its API, and how the shared layer (sgcUICore) works, because
themes, fonts, languages, accessibility and printing are set once for the
whole application, not per control.

## When to use this skill

- Decide which sgcUI product and control fits a task, on which host
- Set up a new application that uses several sgcUI products
- Make every sgcUI control follow the light or dark theme of the application,
  or pin one
- Set the application font or the language of every sgcUI text
- Share one data and configuration layer between WinForms, WPF and Avalonia
  front ends
- Find the NuGet package and the edition of a product
- Read what changed in a release (`reference/history.md`)

The API of a control lives in its product skill, not here. Once you know the
product, load that skill. For the shared functions themselves (presets,
accent, high contrast, validator, printing, PDF export, smart paste, AI query
bar) load `sgcui-dotnet-core`. Delphi and C++Builder developers have their own
plugin, `sgcui-delphi`.

## Which skill to load

| Product | Skill | WinForms / WPF / Avalonia |
| --- | --- | --- |
| sgcUICore (shared layer) | `sgcui-dotnet-core` | `TsgcWinFormsValidator`, `TsgcWpfValidator`, `TsgcAvaloniaValidator`, smart paste, AI query bar |
| sgcGrid | `sgcui-dotnet-grid` | `TsgcWinFormsGrid` / `TsgcWpfGrid` / `TsgcAvaloniaGrid` |
| sgcEditors | `sgcui-dotnet-editors` | `TsgcWinFormsDatePicker`, `TsgcWpfSpinEdit`, `TsgcAvaloniaLookupEdit` and the other 17 per host |
| sgcNavigation | `sgcui-dotnet-navigation` | `TsgcWinFormsNavigationBar`, `...NavigationTabs`, `...NavigationBreadcrumb`, `...DockManager` |
| sgcToolbar | `sgcui-dotnet-toolbar` | `TsgcWinFormsRibbon`, `...Toolbar`, `...StatusBar` |
| sgcCharts | `sgcui-dotnet-charts` | `TsgcWinFormsChart` / `TsgcWpfChart` / `TsgcAvaloniaChart`, plus `...ChartEditor` |
| sgcGauges | `sgcui-dotnet-gauges` | `TsgcWinFormsRadialGauge`, `...LinearGauge` and 8 more kinds |
| sgcDashboard | `sgcui-dotnet-dashboard` | `TsgcWinFormsDashboard`, `...KPICard`, the tile controls |
| sgcPivotGrid | `sgcui-dotnet-pivotgrid` | `TsgcWinFormsPivotGrid`, `...PivotFieldList` |
| sgcPlanner | `sgcui-dotnet-planner` | `TsgcWinFormsScheduler`, `...Gantt`, `...Kanban` |
| sgcDiagram | `sgcui-dotnet-diagram` | `TsgcWinFormsDiagramView`, `...DiagramPalette`, `...DiagramMinimap` |
| sgcWizard | `sgcui-dotnet-wizard` | `TsgcWinFormsWizard`, `...Stepper` |
| sgcMaps | `sgcui-dotnet-maps` | `SgcMapControl` (WinForms) / `TsgcWpfMap` / `TsgcAvaloniaMap` |
| sgcPDF | `sgcui-dotnet-pdf` | `TsgcPDFDocument`, `TsgcPDFViewerControl` (WinForms) / `TsgcWpfPDFViewer` / `TsgcAvaloniaPDFViewer` |
| sgcReports | `sgcui-dotnet-reports` | `TsgcReport`, `TsgcReportPreviewVCL` (a WinForms panel) / `TsgcWpfReportPreview` / `TsgcAvaloniaReportPreview`, `...ReportDesigner` |
| sgcRichEdit | `sgcui-dotnet-richedit` | `TsgcWinFormsRichEdit` / `TsgcWpfRichEdit` / `TsgcAvaloniaRichEdit` |

The rule of thumb: the same control is `TsgcWinForms<Name>`, `TsgcWpf<Name>`
and `TsgcAvalonia<Name>`, with the same members. The exceptions are in the
table: the WinForms map, the WinForms PDF viewer and report preview, and the
Dashboard map tile, which exists on WinForms only.
`reference/components-index.md` lists every class with its host and skill.

## Install

Every product is a set of NuGet packages. Add the package of the host; the
model, the rendering and the sgcUICore packages come with it:

```
dotnet add package esegece.sgcGrid.WinForms
dotnet add package esegece.sgcGrid.Wpf
dotnet add package esegece.sgcGrid.Avalonia
```

The ids follow `esegece.<Product>.WinForms`, `.Wpf` and `.Avalonia`, and the
Community build of each one has the suffix `.Community`
(`esegece.sgcGrid.Wpf.Community`). Reference the Registered or the Community
packages, never both: they hold the same types in the same namespace. Bridge
packages such as `esegece.sgcGrid.sgcWebSockets` and the PDF export bridge
`esegece.sgcUICore.sgcPDF` are Registered only. sgcRichEdit has no Community
edition.

Targets: WinForms and WPF packages `net472`, `net8.0-windows`,
`net9.0-windows`, `net10.0-windows`. Avalonia packages `net8.0` to `net10.0`
on Avalonia 12 (12.0 or later, tested with 12.1.4); an Avalonia 11 application
moves to 12 first. The models target `netstandard2.0` as well.

C# namespaces are one per product (`esegece.sgcGrid`, `esegece.sgcCharts`,
...), the same on every host, plus `esegece.sgcUICore` for the themes. XAML on
WPF and Avalonia has one namespace for every product:

```
xmlns:sgc="https://www.esegece.com/sgcui"
```

sgcReports has no entry in it; map it with `clr-namespace:` (WPF) or `using:`
(Avalonia). The WinForms and WPF packages add their controls to the Visual
Studio toolbox ("sgcUI Grid", "sgcUI Planner" ...); Avalonia is declared in
XAML.

## Before you start, ask the developer

1. **WinForms, WPF or Avalonia?** The control type, the binding member
   (`DataSource` or `ItemsSource`) and the UI thread call differ. Avalonia is
   the host that also runs on Linux and macOS.
2. **Which products does the licence own, and which edition?** Standard holds
   Grid, Navigation, Toolbar and Editors. Professional adds Charts, Dashboard
   and Gauges. Enterprise adds PivotGrid, Planner, Diagram, Wizard, Maps, PDF,
   Reports and RichEdit. Community leaves out features per product (grid
   editing, the WinForms data-aware editor properties, PDF export, the
   sgcWebSockets bridges). Do not write code for a product they do not have.
3. **Which .NET version?** Following the WPF theme (`Application.ThemeMode`)
   and the WinForms colour mode (`Application.SetColorMode`) needs .NET 9 or
   later; on .NET Framework 4.7.2 and .NET 8 those hosts report light.
4. **Classic or Fluent?** Classic is the default look, Fluent the Windows 11
   one. Changing it later restyles every control at once.
5. **Follow the framework theme, the operating system, or a fixed theme?**
6. **Which languages must the UI texts show?**

## Shared concepts (sgcUICore)

| Concept | How (namespace `esegece.sgcUICore`) |
| --- | --- |
| Light or dark | Controls with `Theme = utDefault` follow the host theme by default (`sgcUIApplication.ThemeFollow = utfHost`): WPF `ThemeMode`, WinForms colour mode, Avalonia `ActualThemeVariant`. `utfSystem` follows the OS, `utfNone` stays light. `sgcUIApplication.SetTheme(TsgcUITheme.utDark)` pins a theme, `SetTheme(utDefault)` unpins it |
| Preset | `sgcUIApplication.ThemePreset = sgcUICore_Theme.CS_UI_THEME_FLUENT`; `CS_UI_THEME_CLASSIC` is the default |
| Accent | `sgcUIApplication.AccentColor` (`0xAARRGGBB`, 0 = host or preset accent); every control also has `Theme` and `AccentColor` |
| Default font | `sgcUIFont.SetDefaultFontName("Segoe UI")`, `SetDefaultFontFiles`, `ResetDefaultFont` |
| Language | `sgcUILang.SetLanguage("auto")` or one of `en br de es fr it ja ko nl pl tr zh`; `LoadFile`, `SaveTemplate` for your own pack |
| Accessibility | On by default (UI Automation). The name is the framework's own: `AccessibleName` on WinForms, `AutomationProperties.Name` on WPF and Avalonia. `sgcUIApplication.AccessibilityEnabled = false` switches it off |
| High contrast | Followed automatically; `sgcUIApplication.HighContrastMode` |
| Right to left | `sgcUIApplication.SetRightToLeft(true)` |
| Printing | `PrintSettings`, `Print`, `ShowPrintPreview`, `ExportToPDF`, `CreatePrintSource` on every printable control |
| Binding | `ItemsSource` (WPF, Avalonia) or `DataSource` and `DataMember` (WinForms) on the data controls; two way value properties on the editors |

## Quickstart, application setup

Call this once, on the UI thread, before the first window shows. It is the
same on the three hosts and needs no control:

```csharp
using esegece.sgcUICore;

public static class TAppLook
{
    // call once on the UI thread, before the first window is shown; the same code on every host
    public static void Setup()
    {
        // Fluent: Windows 11 shapes and colours and the Windows accent; Classic is the default
        sgcUIApplication.ThemePreset = sgcUICore_Theme.CS_UI_THEME_FLUENT;
        // light or dark as the operating system says (the default, utfHost, follows the UI framework)
        sgcUIApplication.ThemeFollow = TsgcUIThemeFollow.utfSystem;
        // one font for every sgcUI control; false, and no change, when it is not installed
        if (!sgcUIFont.SetDefaultFontName("Segoe UI"))
            sgcUIFont.ResetDefaultFont();
        // menus, dialogs, print preview and validation texts in the language of the OS
        sgcUILang.SetLanguage("auto");
    }
}
```

On Avalonia the application theme decides light or dark when `ThemeFollow`
stays on its default, `utfHost`:

```csharp
using Avalonia;
using Avalonia.Styling;
using Avalonia.Themes.Fluent;

public class TThemedApp : Application
{
    public override void Initialize()
    {
        Styles.Add(new FluentTheme());
        // Default follows the operating system; sgcUI controls whose Theme is utDefault
        // follow ActualThemeVariant and the platform accent, live
        RequestedThemeVariant = ThemeVariant.Default;
    }

    public static void UseDark(bool aDark)
    {
        if (Current != null)
            Current.RequestedThemeVariant = aDark ? ThemeVariant.Dark : ThemeVariant.Light;
    }
}
```

On WPF (.NET 9 or later) set `ThemeMode="System"` (or `Light`, `Dark`) on the
`Application` in App.xaml. On WinForms (.NET 9 or later) call
`Application.SetColorMode(SystemColorMode.System)` before `Application.Run`.
The sgcUI controls on `utDefault` switch live with them, without code.

## One model, three hosts

Each product has a framework neutral model (`TsgcGridColumns`,
`TsgcGridData`, `TsgcChart`, `TsgcPlannerData`, `TsgcPivotEngine`,
`TsgcDiagramDocument`) and the host control is a thin view over it. Code
written against the model compiles unchanged for every host, so it can live
in a class library that the WinForms, WPF and Avalonia projects share:

```csharp
using esegece.sgcGrid;

// written once, compiled into the WinForms, WPF and Avalonia projects
public static class TOrderColumns
{
    public static void Configure(TsgcGridColumns aColumns)
    {
        aColumns.BeginUpdate();
        try
        {
            aColumns.Clear();
            // field name, caption, data type
            aColumns.Add("Id", "Order", TsgcGridDataType.gdtInteger).Width = 80;
            aColumns.Add("Customer", "Customer").Width = 180;
            TsgcGridColumn oAmount = aColumns.Add("Amount", "Amount", TsgcGridDataType.gdtFloat);
            oAmount.DisplayFormat = "#,##0.00";
            oAmount.SummaryType = TsgcGridSummaryType.gsuSum;
        }
        finally
        {
            aColumns.EndUpdate();
        }
    }
}
```

Each host then needs only its control type and its binding member. WinForms:

```csharp
using System.Collections;
using esegece.sgcGrid;

public static class TOrdersWinForms
{
    public static void Show(TsgcWinFormsGrid aGrid, IList aOrders)
    {
        TOrderColumns.Configure(aGrid.Columns);
        aGrid.ShowFooter = true;
        // WinForms binds with DataSource (and DataMember)
        aGrid.DataSource = aOrders;
    }
}
```

WPF:

```csharp
using System.Collections;
using esegece.sgcGrid;

public static class TOrdersWpf
{
    public static void Show(TsgcWpfGrid aGrid, IEnumerable aOrders)
    {
        TOrderColumns.Configure(aGrid.Columns);
        aGrid.ShowFooter = true;
        // WPF binds with ItemsSource, a dependency property
        aGrid.ItemsSource = aOrders;
    }
}
```

Avalonia:

```csharp
using System.Collections;
using esegece.sgcGrid;

public static class TOrdersAvalonia
{
    public static void Show(TsgcAvaloniaGrid aGrid, IEnumerable aOrders)
    {
        TOrderColumns.Configure(aGrid.Columns);
        aGrid.ShowFooter = true;
        // Avalonia binds with ItemsSource, a styled property
        aGrid.ItemsSource = aOrders;
    }
}
```

The grid layout JSON (`SaveLayoutToString`, `LoadLayoutFromString`) is the
same text on every host, so a saved layout moves with the user between them.

## MVVM and threads, the short version

- WPF and Avalonia: bind `ItemsSource` to an `ObservableCollection<T>` of the
  view model; items that raise `INotifyPropertyChanged` repaint the changed
  cells. WPF reads through the collection view, so its sort, filter and
  grouping apply; Avalonia has no collection view.
- WinForms: `DataSource` takes a `DataTable`, `DataView`, `BindingSource`,
  `BindingList<T>` or any list, through the `CurrencyManager` of the form.
- Avalonia 12 compiles the XAML bindings: a window that binds declares
  `x:DataType`.
- Item property changes may come from any thread. Collection adds and removes
  must happen on the UI thread on WPF; WinForms and Avalonia deliver them to
  the UI thread themselves. The post call differs per host:
  `Control.BeginInvoke`, `Dispatcher.BeginInvoke`, `Dispatcher.UIThread.Post`.

The product skills have the complete examples.

## Printing and PDF export across products

The grid, chart, pivot grid, planner, diagram, gauges, dashboard and map
controls print the same way: set `PrintSettings`, then call `Print(true)`
(dialog), `ShowPrintPreview()` or `ExportToPDF("out.pdf")`. Printing and the
preview are in every edition. `ExportToPDF` needs the Registered package
`esegece.sgcUICore.sgcPDF` in the project; without it the call raises
`EsgcUIPDFExportUnavailable`. Avalonia prints through the operating system.
`sgcui-dotnet-core` has the full example.

## Things that catch people out

- The `sgcUIApplication`, `sgcUIFont` and `sgcUILang` members are UI thread
  only; they notify every registered control, which repaints on that thread.
- A control with an explicit `Theme = TsgcUITheme.utDark` stops following the
  application. Leave `utDefault` unless one control must differ.
- On Avalonia every control already has a `Theme` (its `ControlTheme`). The
  sgcUI controls declare their own `Theme` with `new`; through a reference
  typed as `Control` you get the Avalonia one.
- Colours are `uint` ARGB (`0xFF2A78D6`), not `System.Drawing.Color` or a WPF
  brush. 0 means the theme colour.
- WPF `ThemeMode` and WinForms `SetColorMode` are marked experimental in
  .NET 9 (warnings WPF0001 and WFO5001); suppress the warning around the call.
- Code that uses a Registered only member must also compile against the
  Community packages if you ship both: define your own `SGC_COMMUNITY`
  constant in the Community build and guard it with `#if !SGC_COMMUNITY`.
- sgcPDF, sgcReports and sgcMaps keep their own target frameworks and do not
  all follow the sgcUICore rules above; read their skills.

## Routing

- **Find a component**: `reference/components-index.md` lists every component the assemblies expose, its host and the skill that documents it.
- **Delphi parity**: `concepts/coverage.md` maps every Delphi component name to its .NET classes and lists the Delphi only ones.
- **Version history**: `reference/history.md`.
- **Getting started**: `concepts/overview.md` covers the packages, the namespaces, the host naming rule and XAML.

## What is documented

Public instance properties, events and methods declared anywhere in the
library's own class chain. Members inherited from the .NET base classes are
left out, as are internals, so a page shows the surface a caller writes
against and nothing else.

If a component you need is not here, read `concepts/coverage.md` before
assuming a different name for it.
The .NET assemblies carry fewer components than the Delphi library, and saying
so is more useful than guessing an API that does not exist.
