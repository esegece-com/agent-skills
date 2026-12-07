---
name: sgcui-dotnet-pivotgrid
description: Use for the eSeGeCe sgcPivotGrid controls in C# or .NET (WinForms, WPF, Avalonia): pivot grid, pivot field list, the shared pivot engine and sources, and AI assisted pivot queries.
compatibility: Requires .NET 8 to 10 or .NET Framework 4.7.2 on Windows for the WinForms and WPF controls, .NET 8 to 10 with Avalonia 12 for the Avalonia controls; the models also target .NET Standard 2.0 and .NET 6. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI .NET
---

# sgcPivotGrid .NET

sgcPivotGrid summarises rows into a cross tab: fields on the rows, the columns
and the filters, aggregated values in the cells. Each grid owns its engine,
`Pivot`, a `TsgcPivotEngine` that also works without any UI, so the same
layout code drives the WinForms, WPF and Avalonia grids and headless exports.

## When to use this skill

- Summarise sales, orders or log rows by two or more dimensions
- Let the user drag fields between rows, columns, filters and values
- Pivot an `ObservableCollection`, a `DataTable` or a `List<T>` and follow its changes
- Group dates by year, quarter, month, week or day
- Show Top N members, percentages of a total, or calculated fields
- Export the pivot to CSV, JSON, HTML, XLSX, PNG or SVG

For a flat editable table load `sgcui-dotnet-grid`. For a chart of the pivot
load `sgcui-dotnet-charts`. A pivot inside a dashboard tile is covered by
`sgcui-dotnet-dashboard`.

## Install

| Package | What it brings |
| --- | --- |
| `esegece.sgcPivotGrid.WinForms`, `.Wpf`, `.Avalonia` | The pivot grid and the field list for that host |
| `esegece.sgcPivotGrid` | The engine alone, for services and headless exports |
| `esegece.sgcPivotGrid.sgcWebSockets` | Question to pivot layout through `TsgcAIChat` (Registered) |

Community ids carry a `.Community` suffix, for example
`esegece.sgcPivotGrid.Avalonia.Community`. The namespace is
`esegece.sgcPivotGrid` on every host. XAML uses
`xmlns:sgc="https://www.esegece.com/sgcui"`.

## Before you start, ask the developer

Use a structured question tool if your host has one, for example Claude Code's
`AskUserQuestion`. Otherwise ask in chat:

1. **WinForms, WPF or Avalonia?** `TsgcWinFormsPivotGrid`, `TsgcWpfPivotGrid`
   or `TsgcAvaloniaPivotGrid`; the `Pivot` code is identical.
2. **Where are the rows?** A bound collection (`DataSource` on WinForms,
   `ItemsSource` on WPF and Avalonia) or rows appended in code.
3. **How many rows?** Up to a few hundred thousand load fine inside
   `BeginLoad`/`EndLoad`. More may need the async calculation (Registered).
4. **Registered or Community?** Calculated fields, show values as, Top N,
   layout persistence (`SaveLayoutToString`) and XLSX export are Registered.
5. **Fixed layout or user editable?** A user editable layout needs a field
   list next to the grid.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcWinFormsPivotGrid` / `TsgcWpfPivotGrid` / `TsgcAvaloniaPivotGrid` | The pivot grid, with its engine in `Pivot` |
| `TsgcWinFormsPivotFieldList` / `TsgcWpfPivotFieldList` / `TsgcAvaloniaPivotFieldList` | Drag and drop field list, `PivotGrid` names its grid |
| `TsgcWpfPivotField` / `TsgcAvaloniaPivotField` | A field declared in XAML inside the grid |
| `TsgcPivotEngine` | The engine: columns, rows, fields, result, exports |
| `TsgcPivotSource_Table` | Loads any `IsgcUITable`, for example an sgcGrid grid |
| `TsgcPivotChartTable` | Feeds an sgcCharts chart from the pivot (Registered) |

## Quickstart, WinForms with rows in code

```csharp
using System;
using System.Windows.Forms;
using esegece.sgcPivotGrid;

namespace Sample
{
    public class PivotForm : Form
    {
        public PivotForm()
        {
            Width = 1000;
            Height = 600;
            TsgcWinFormsPivotGrid oGrid = new TsgcWinFormsPivotGrid();
            oGrid.Dock = DockStyle.Fill;
            TsgcWinFormsPivotFieldList oList = new TsgcWinFormsPivotFieldList();
            oList.Dock = DockStyle.Right;
            oList.Width = 260;
            Controls.Add(oGrid);
            Controls.Add(oList);
            oList.PivotGrid = oGrid;

            // the source rows: one recalculation at EndLoad
            oGrid.Pivot.BeginLoad();
            try
            {
                oGrid.Pivot.DefineColumn("Region", TsgcPivotDataType.pvtText);
                oGrid.Pivot.DefineColumn("Product", TsgcPivotDataType.pvtText);
                oGrid.Pivot.DefineColumn("Date", TsgcPivotDataType.pvtDateTime);
                oGrid.Pivot.DefineColumn("Sales", TsgcPivotDataType.pvtFloat);
                oGrid.Pivot.AppendRow("North", "Bikes", new DateTime(2025, 1, 14), 1200.0);
                oGrid.Pivot.AppendRow("North", "Helmets", new DateTime(2025, 2, 3), 310.5);
                oGrid.Pivot.AppendRow("South", "Bikes", new DateTime(2026, 4, 22), 980.0);
            }
            finally
            {
                oGrid.Pivot.EndLoad();
            }

            // the layout: one recalculation at EndUpdate
            oGrid.Pivot.BeginUpdate();
            try
            {
                oGrid.Pivot.AddField("Region", TsgcPivotArea.pvaRow);
                oGrid.Pivot.AddField("Product", TsgcPivotArea.pvaRow);
                oGrid.Pivot.AddField("Date", TsgcPivotArea.pvaColumn, TsgcPivotDateGrouping.pvdYear);
                oGrid.Pivot.AddDataField("Sales", TsgcPivotAggregation.pvfSum).DisplayFormat = "#,##0.00";
            }
            finally
            {
                oGrid.Pivot.EndUpdate();
            }
        }
    }
}
```

## Quickstart, WPF bound to a collection

The fields are declared inside the grid and name members of the bound items:

```xml
<Window x:Class="Sample.PivotWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        Title="Sales pivot" Width="1000" Height="600">
    <DockPanel>
        <sgc:TsgcWpfPivotFieldList x:Name="FieldList" DockPanel.Dock="Right" Width="260" />
        <sgc:TsgcWpfPivotGrid x:Name="Pivot" ItemsSource="{Binding Sales}">
            <sgc:TsgcWpfPivotField FieldName="Region" Area="pvaRow" />
            <sgc:TsgcWpfPivotField FieldName="Product" Area="pvaColumn" />
            <sgc:TsgcWpfPivotField FieldName="Amount" Area="pvaData" Aggregation="pvfSum" DisplayFormat="#,##0.00" />
        </sgc:TsgcWpfPivotGrid>
    </DockPanel>
</Window>
```

```csharp
using System.Collections.ObjectModel;
using System.Windows;

namespace Sample
{
    public class TSale
    {
        public string Region { get; set; }
        public string Product { get; set; }
        public double Amount { get; set; }
    }

    public partial class PivotWindow : Window
    {
        public ObservableCollection<TSale> Sales { get; } = new ObservableCollection<TSale>();

        public PivotWindow()
        {
            InitializeComponent();
            FieldList.PivotGrid = Pivot;
            Sales.Add(new TSale { Region = "North", Product = "Bikes", Amount = 1200 });
            Sales.Add(new TSale { Region = "South", Product = "Helmets", Amount = 310.5 });
            DataContext = this;
        }

        // later changes reload and recalculate the pivot once per 100 ms, on the UI thread
        public void AddSale(TSale aSale)
        {
            Sales.Add(aSale);
        }
    }
}
```

## Quickstart, Avalonia

`TSale` is the class of the WPF sample.

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        x:Class="Sample.PivotAvaloniaWindow"
        Title="Sales pivot" Width="1000" Height="600">
    <DockPanel>
        <sgc:TsgcAvaloniaPivotFieldList x:Name="FieldList" DockPanel.Dock="Right" Width="260" />
        <sgc:TsgcAvaloniaPivotGrid x:Name="Pivot">
            <sgc:TsgcAvaloniaPivotField FieldName="Region" Area="pvaRow" />
            <sgc:TsgcAvaloniaPivotField FieldName="Product" Area="pvaColumn" />
            <sgc:TsgcAvaloniaPivotField FieldName="Amount" Area="pvaData" Aggregation="pvfSum" />
        </sgc:TsgcAvaloniaPivotGrid>
    </DockPanel>
</Window>
```

```csharp
using System.Collections.ObjectModel;
using Avalonia.Controls;

namespace Sample
{
    public partial class PivotAvaloniaWindow : Window
    {
        private readonly ObservableCollection<TSale> FSales = new ObservableCollection<TSale>();

        public PivotAvaloniaWindow()
        {
            InitializeComponent();
            FieldList.PivotGrid = Pivot;
            FSales.Add(new TSale { Region = "North", Product = "Bikes", Amount = 1200 });
            FSales.Add(new TSale { Region = "South", Product = "Helmets", Amount = 310.5 });
            Pivot.ItemsSource = FSales;
        }
    }
}
```

On WinForms the same binding is `oGrid.DataSource = vList;` (a `DataTable`,
a `BindingSource`, a `BindingList<T>` or any `IEnumerable`, plus
`DataMember` for a `DataSet`), with the fields added through `oGrid.Pivot`.

## Exports and headless use

Exports are methods of the grid and of the engine:
`Pivot.SaveToCSV("pivot.csv")`, `SaveToJSON`, `SaveToHTML`, and on the grid
`SaveToPNG` and `SaveToSVG`; `SaveToXLSX("pivot.xlsx", "Sales")` is
Registered. A service can build a `new TsgcPivotEngine(null)`, load it with
`BeginLoad`, `DefineColumn`, `AppendRow` and `EndLoad`, add the fields and save
the result without any window. Set `Pivot.EmptyText = "-"` to show a dash in
empty cells; `Pivot.AddField("Region", TsgcPivotArea.pvaRow).TopN = 5` keeps
the top five members (Registered).

## Things that catch people out

- `AppendRow` or `DefineColumn` outside a `BeginLoad`/`EndLoad` bracket
  recalculates after every call. Always load inside the bracket.
- A column without `DefineColumn` takes its type from the first value. A
  first value that is a string makes a text column: dates stop grouping and
  numbers sort as text.
- A row, column or filter field whose name matches no source column is
  silently ignored. Names are compared ignoring case.
- `EsgcPivotError` about too many cells means the layout exceeded
  `MaxCells`. Group the dates, move a field to the filters or use Top N.
- In the Community build `CalculatedFields`, `ShowAs`, `TopN`,
  `SaveLayoutToString` and `SaveToXLSX` do not exist; code that uses them
  does not compile there.
- A bound collection must change on the UI thread (WinForms `BeginInvoke`,
  WPF `Dispatcher.BeginInvoke`, Avalonia `Dispatcher.UIThread.Post`).
- Totals are computed from the source rows. An average total is the average
  of the rows, not of the cells.
- Another thread may read `Result` only between `Lock` and `Unlock` of the
  engine.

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
