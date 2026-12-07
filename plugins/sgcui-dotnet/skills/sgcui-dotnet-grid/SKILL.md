---
name: sgcui-dotnet-grid
description: Use for the eSeGeCe sgcGrid data grid in C# or .NET: TsgcWinFormsGrid, TsgcWpfGrid and TsgcAvaloniaGrid over the shared TsgcGridColumns and TsgcGridData model, binding, grouping, summaries, layouts, server side providers, AI assisted queries, and live feed sources over WebSocket, MQTT and SSE.
compatibility: Requires .NET 8 to 10 or .NET Framework 4.7.2 on Windows for the WinForms and WPF controls, .NET 8 to 10 with Avalonia 12 for the Avalonia controls; the models also target .NET Standard 2.0 and .NET 6. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI .NET
---

# sgcGrid .NET

sgcGrid is a data grid built for rows that change all the time. Every row has
a key, writers update a row by key and field name from any thread, changed
cells flash, and bursts of updates are coalesced into timed repaints. The
same grid also does the classic jobs: MVVM binding to an
`ObservableCollection<T>` or a `DataTable`, grouping, summaries, filters,
in-place editing, Excel export and printing. `TsgcWinFormsGrid`,
`TsgcWpfGrid` and `TsgcAvaloniaGrid` share one model and one API.

## When to use this skill

- Show a list or a table in a WinForms form, a WPF window or an Avalonia
  window
- Bind the rows to a view model (`ItemsSource`) or a `DataTable` /
  `BindingSource` (`DataSource`)
- Keep a grid current from a feed or a worker thread (prices, telemetry, logs)
- Group, sort, filter, summarize, freeze columns, show tree or detail rows
- Edit cells in place and write the changes back to the bound items
- Save and restore the column layout of the user
- Export to XLSX, CSV, PNG, SVG or PDF, and print

For the input controls used as cell editors load `sgcui-dotnet-editors`. For
the theme, print and PDF functions shared by all products load
`sgcui-dotnet-core`.

## Install

```
dotnet add package esegece.sgcGrid.WinForms
dotnet add package esegece.sgcGrid.Wpf
dotnet add package esegece.sgcGrid.Avalonia
```

Community: the same ids with `.Community` (`esegece.sgcGrid.Wpf.Community`).
Registered bridges: `esegece.sgcGrid.sgcWebSockets` (live feeds from
WebSocket, MQTT and SSE connections) and `esegece.sgcGrid.sgcHTML`. In C#:
`using esegece.sgcGrid;` and `using esegece.sgcUICore;` for the theme types.
In XAML: `xmlns:sgc="https://www.esegece.com/sgcui"`.

## Before you start, ask the developer

1. **WinForms, WPF or Avalonia?** WinForms binds with `DataSource`, WPF and
   Avalonia with `ItemsSource`. WinForms has Visual Studio designer support
   (toolbox tab "sgcUI Grid", a smart tag and a Columns editor).
2. **Where do the rows come from?** Code (`Data.AppendRow`,
   `Data.UpdateRow`), a bound collection, a `DataTable`
   (`TsgcGridSource_DataSet`), a huge table (server mode) or a live feed.
3. **Which member is the row key?** Updates, selection, flash and write back
   are keyed. With `ItemsSource`, set `KeyMember`; without it the keys are
   the item references.
4. **Must users edit cells?** In-place editing and `ItemsWriteBack` are
   Registered only.
5. **Which edition?** Community also lacks tree rows, detail bands,
   `TsgcGridDataStore`, Excel export and the bridges. Grouping, summaries,
   the footer and frozen columns are in both.

## Components in this skill

| Class | Use it for |
| --- | --- |
| `TsgcWinFormsGrid` / `TsgcWpfGrid` / `TsgcAvaloniaGrid` | The grid control |
| `TsgcWpfGridColumn` / `TsgcAvaloniaGridColumn` | A column declared in XAML (WinForms: `Columns.Add` or the designer) |
| `TsgcGridColumns`, `TsgcGridData` | The model: columns and keyed, thread safe rows, shared by the three hosts |
| `TsgcGridSource_DataSet` | Fills and synchronises a grid from a `DataTable` |
| `TsgcGridServerProvider_Callback` | Server mode with your own async page fetch |
| `TsgcGridFeedSource_WebSocket`, `_MQTT`, `_SSE` | JSON messages from sgcWebSockets clients into rows (Registered bridge) |
| `TsgcGridAI`, `TsgcGridAIQuery` | Plain language sort, filter and highlight |

## Quickstart, WinForms with live rows

```csharp
using System;
using System.Drawing;
using System.Windows.Forms;
using esegece.sgcGrid;

public class TQuotesForm : Form
{
    private static readonly string[] CS_SYMBOLS = { "AAPL", "MSFT", "NVDA" };
    private readonly TsgcWinFormsGrid FGrid = new TsgcWinFormsGrid();
    private readonly Random FRandom = new Random();
    private readonly System.Threading.Timer FFeed;

    public TQuotesForm()
    {
        Text = "Quotes";
        ClientSize = new Size(640, 320);
        FGrid.Dock = DockStyle.Fill;
        // field name, caption, data type
        FGrid.Columns.Add("symbol", "Symbol");
        FGrid.Columns.Add("price", "Price", TsgcGridDataType.gdtFloat).DisplayFormat = "#,##0.00";
        FGrid.Columns.Add("change", "Change", TsgcGridDataType.gdtFloat).DisplayFormat = "+0.00;-0.00;0.00";
        FGrid.FlashChanges = true;
        // $AARRGGBB: the whole row tinted while the change is negative
        FGrid.FormatRules.Add("change", TsgcGridFormatOperator.gfoLess, "0", 0x30E53935).ApplyToRow = true;
        // per cell style in code: a delegate property, assigned with =
        FGrid.OnGetCellStyle = (object aSender, int aRow, int aCol, ref uint aBack, ref uint aFore,
            ref bool aBold) =>
        {
            if (aCol == 0)
                aBold = true;
        };
        // one row per key, the values follow the column order
        foreach (string vSymbol in CS_SYMBOLS)
            FGrid.Data.AppendRow(vSymbol, vSymbol, 100.0, 0.0);
        // aRow is a view row: it moves with sorting and filtering, the key does not
        FGrid.OnCellClick += (aSender, aRow, aCol) =>
            Text = FGrid.Data.KeyOf(aRow) + ": " + Convert.ToString(FGrid.Data.Cells(aRow, aCol));
        Controls.Add(FGrid);
        // TsgcGridData is thread safe: the timer thread writes, the grid repaints on the UI thread
        FFeed = new System.Threading.Timer(aState => DoFeed(), null, 250, 250);
    }

    private void DoFeed()
    {
        string vSymbol = CS_SYMBOLS[FRandom.Next(CS_SYMBOLS.Length)];
        double vChange = Math.Round(FRandom.NextDouble() * 4 - 2, 2);
        // only the named fields change, and they flash
        FGrid.Data.UpdateRow(vSymbol, new[] { "price", "change" }, new object[] { 100.0 + vChange, vChange });
    }

    protected override void OnFormClosed(FormClosedEventArgs e)
    {
        FFeed.Dispose();
        base.OnFormClosed(e);
    }
}
```

`OnCellClick` is a C# event (`+=`); `OnGetCellStyle` is a delegate property
(`=`, one handler). For a bulk load, one notification and one repaint:

```csharp
using esegece.sgcGrid;

public static class TQuotesSnapshot
{
    public static void Load(TsgcWinFormsGrid aGrid)
    {
        // repaint at most 30 times per second, however fast the data changes
        aGrid.MaxFPS = 30;
        // one notification and one repaint for the whole batch
        aGrid.Data.BeginUpdate();
        try
        {
            aGrid.Data.Clear();
            for (int i = 1; i <= 1000; i++)
                aGrid.Data.AppendRow("S" + i, "S" + i, 100.0, 0.0);
        }
        finally
        {
            aGrid.Data.EndUpdate();
        }
    }
}
```

## Quickstart, WPF with MVVM

The view model, shared with the Avalonia example below:

```csharp
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Threading.Tasks;

namespace GridMvvm
{
    public class TOrder : INotifyPropertyChanged
    {
        private double FAmount;

        public event PropertyChangedEventHandler PropertyChanged;

        public int Id { get; set; }
        public string Customer { get; set; } = "";

        public double Amount
        {
            get { return FAmount; }
            set
            {
                if (FAmount == value)
                    return;
                FAmount = value;
                PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Amount)));
            }
        }
    }

    public class TOrdersViewModel : INotifyPropertyChanged
    {
        private TOrder FSelected;

        public event PropertyChangedEventHandler PropertyChanged;

        public ObservableCollection<TOrder> Orders { get; } = new ObservableCollection<TOrder>();

        public TOrder Selected
        {
            get { return FSelected; }
            set
            {
                FSelected = value;
                PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Selected)));
            }
        }

        public TOrdersViewModel()
        {
            Orders.Add(new TOrder { Id = 1, Customer = "Contoso", Amount = 120 });
            Orders.Add(new TOrder { Id = 2, Customer = "Fabrikam", Amount = 75.5 });
        }

        // an item property may change on any thread: the grid repaints on its UI thread
        public Task RepriceOnWorkerAsync(TOrder aOrder, double aAmount)
        {
            return Task.Run(() => aOrder.Amount = aAmount);
        }
    }
}
```

The window declares the grid and its columns; the code behind only calls
`InitializeComponent`:

```xml
<Window x:Class="GridMvvm.TOrdersWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        xmlns:local="clr-namespace:GridMvvm"
        Title="Orders" Width="640" Height="360">
    <Window.DataContext>
        <local:TOrdersViewModel />
    </Window.DataContext>
    <sgc:TsgcWpfGrid ItemsSource="{Binding Orders}" SelectedItem="{Binding Selected}"
                     KeyMember="Id" AutoGenerateColumns="False" ShowFooter="True">
        <sgc:TsgcWpfGridColumn FieldName="Id" Caption="Order" Width="80" />
        <sgc:TsgcWpfGridColumn FieldName="Customer" Caption="Customer" Width="180" />
        <sgc:TsgcWpfGridColumn FieldName="Amount" Caption="Amount" DisplayFormat="#,##0.00"
                               SummaryType="gsuSum" />
    </sgc:TsgcWpfGrid>
</Window>
```

```csharp
using System.Windows;

namespace GridMvvm
{
    public partial class TOrdersWindow : Window
    {
        public TOrdersWindow()
        {
            InitializeComponent();
        }
    }
}
```

`SelectedItem` binds two way. WPF reads the rows through the collection view
of the source, so a `CollectionViewSource` with a sort, a filter or a
`PropertyGroupDescription` shapes the grid, and `IsSynchronizedWithCurrentItem`
works as on a `ListBox`.

## Quickstart, Avalonia with MVVM

Avalonia 12 compiles the bindings, so the window declares `x:DataType`:

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        xmlns:local="using:GridMvvm"
        x:Class="GridMvvm.TOrdersWindow"
        x:DataType="local:TOrdersViewModel"
        Title="Orders" Width="640" Height="360">
    <Window.DataContext>
        <local:TOrdersViewModel />
    </Window.DataContext>
    <sgc:TsgcAvaloniaGrid ItemsSource="{Binding Orders}" SelectedItem="{Binding Selected}"
                          KeyMember="Id" AutoGenerateColumns="False" ShowFooter="True">
        <sgc:TsgcAvaloniaGridColumn FieldName="Id" Caption="Order" Width="80" />
        <sgc:TsgcAvaloniaGridColumn FieldName="Customer" Caption="Customer" Width="180" />
        <sgc:TsgcAvaloniaGridColumn FieldName="Amount" Caption="Amount" DisplayFormat="#,##0.00"
                                    SummaryType="gsuSum" />
    </sgc:TsgcAvaloniaGrid>
</Window>
```

```csharp
using Avalonia.Controls;
using Avalonia.Markup.Xaml;

namespace GridMvvm
{
    public partial class TOrdersWindow : Window
    {
        public TOrdersWindow()
        {
            AvaloniaXamlLoader.Load(this);
        }
    }
}
```

Avalonia has no collection view: the rows come in the order of the
collection. The same window runs on Windows, Linux and macOS; a touch contact
pans the grid and a tap selects.

## Live data from a worker thread

Two ways in, both safe:

- `TsgcGridData` is thread safe. Call `Data.UpdateRow` or `Data.UpdateCell`
  from any thread, as the WinForms quickstart does; the grid only marks
  itself dirty and repaints on the UI thread at most `MaxFPS` times per
  second. Do not marshal these calls to the UI thread yourself.
- With a bound collection, item property changes (`INotifyPropertyChanged`)
  may come from any thread (`RepriceOnWorkerAsync` above). Adds and removes
  of an `ObservableCollection<T>` must run on the UI thread on WPF
  (`Dispatcher.BeginInvoke`); WinForms and Avalonia deliver a change raised
  on a worker thread to the UI thread themselves. More than 1000 pending
  changes are applied as one reload.

For logs, `MaxRows` drops the oldest rows and `TailMode` keeps the newest in
view.

## Layout, editing and export

The layout JSON is the same on every host (and on the Delphi grids):

```csharp
using System.IO;
using esegece.sgcGrid;

public static class TOrdersLayout
{
    // the same JSON on the WinForms, WPF and Avalonia grids (and the Delphi ones)
    public static void Save(TsgcAvaloniaGrid aGrid, string aFileName)
    {
        File.WriteAllText(aFileName, aGrid.SaveLayoutToString());
    }

    public static void Load(TsgcAvaloniaGrid aGrid, string aFileName)
    {
        if (File.Exists(aFileName))
            aGrid.LoadLayoutFromString(File.ReadAllText(aFileName));
    }
}
```

Editing and Excel export are Registered only. Guard them when one project
builds both editions:

```csharp
using esegece.sgcGrid;

public static class TOrdersEditing
{
    public static void Enable(TsgcWinFormsGrid aGrid)
    {
#if !SGC_COMMUNITY
        // Registered: in-place editing, written back to the bound items
        aGrid.ReadOnly = false;
        aGrid.ItemsWriteBack = true;
#endif
    }

    public static void ExportToExcel(TsgcWinFormsGrid aGrid, string aFileName)
    {
#if !SGC_COMMUNITY
        // Registered: the Community packages have no XLSX writer
        aGrid.SaveToXLSX(aFileName);
#endif
    }
}
```

## Things that catch people out

- Row indexes in events and in `Data.Cells(row, col)`, `Data.KeyOf(row)` are
  view rows. Keep the key (`Data.KeyOf`, `SelectedKey`), not the index.
- `AppendRow(key, values...)` takes the values in column order; `UpdateRow`
  takes field names. Wrap bulk loads in `Data.BeginUpdate` /
  `Data.EndUpdate`.
- `ReadOnly` is true by default: no editing until you set it false
  (Registered).
- A column bound to `Address.City` changes when the item raises
  `PropertyChanged` for `Address`, not when `City` changes inside the same
  object. Replace the nested object.
- `AutoGenerateColumns` is true: a bound source with no declared columns gets
  one column per member. Declared columns win.
- C# has no named indexed properties: `RowSelected(row)` and
  `SetRowSelected(row, value)`, `SelectedRows()`, `Filter.Active()` are
  methods.
- On WPF the grid declares its own `FontSize`, on Avalonia its own `Theme`,
  both with `new`; through a `Control` reference you get the framework one.
- `TsgcWinFormsGrid` uses the native scroll bars; the WPF and Avalonia grids
  draw their own (`VertBarVisible`, `HorzBarVisible`).
- `Theme`, `AccentColor` and every colour are `uint` ARGB. `Theme = utDefault`
  follows the application theme.
- Printing is `Print(true)`, `ShowPrintPreview()` and `ExportToPDF(file)`;
  see `sgcui-dotnet-core` for page settings and the PDF package.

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
