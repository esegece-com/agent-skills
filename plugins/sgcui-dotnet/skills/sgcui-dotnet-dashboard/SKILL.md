---
name: sgcui-dotnet-dashboard
description: Use for the eSeGeCe sgcDashboard controls in C# or .NET (WinForms, WPF, Avalonia): dashboard, tiles, KPI cards, chart, gauge, grid, pivot and map tiles, and live WebSocket, MQTT and SSE sources.
compatibility: Requires .NET 8 to 10 or .NET Framework 4.7.2 on Windows for the WinForms and WPF controls, .NET 8 to 10 with Avalonia 12 for the Avalonia controls; the models also target .NET Standard 2.0 and .NET 6. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI .NET
---

# sgcDashboard .NET

sgcDashboard lays out tiles on a column grid and fills them with KPI cards,
charts, gauges, grids, pivots or maps, on WinForms, WPF and Avalonia. The
dashboard itself holds no data: a tile either hosts any control you put in
it, or is a built-in tile bound to a shared `TsgcDashboardDataSource`.

## When to use this skill

- Build a KPI or operations screen from tiles on a 12 column grid
- Show KPI cards with a value, a trend arrow and a sparkline
- Bind chart, gauge, grid, pivot or map tiles to one shared data source
- Let the user drag and resize tiles and save the layout to JSON
- Filter every tile by clicking a bar or a row in another tile (cross-filtering)
- Feed the tiles from a worker thread or a WebSocket, MQTT or SSE connection

For the control inside a tile, load its own skill: `sgcui-dotnet-charts`,
`sgcui-dotnet-gauges`, `sgcui-dotnet-grid`, `sgcui-dotnet-pivotgrid` or
`sgcui-dotnet-maps`. Themes are covered by `sgcui-dotnet-core`.

## Install

| Package | What it brings |
| --- | --- |
| `esegece.sgcDashboard.WinForms`, `.Wpf`, `.Avalonia` | The dashboard, the plain tile and the KPI card for that host |
| `esegece.sgcDashboard.Charts.<Host>`, `.Gauges.<Host>`, `.Grid.<Host>`, `.PivotGrid.<Host>` | The built-in data tiles (need the licence of that product) |
| `esegece.sgcDashboard.Maps.WinForms` | The map tile, WinForms only |
| `esegece.sgcDashboard.sgcWebSockets` | Live sources for KPI cards (Registered, needs sgcWebSockets) |

The Community edition uses the same ids with a `.Community` suffix, for
example `esegece.sgcDashboard.Wpf.Community`. The tile packages exist in both
editions; the sgcWebSockets bridge is Registered only. Everything lives in
the namespace `esegece.sgcDashboard`; themes come from `esegece.sgcUICore`.

In XAML the dashboard, the plain tile and the KPI card use
`xmlns:sgc="https://www.esegece.com/sgcui"`. The data tiles are in their own
assemblies that the `sgc` prefix does not map: on WPF declare
`xmlns:tiles="clr-namespace:esegece.sgcDashboard;assembly=esegece.sgcDashboard.Charts.Wpf"`,
on Avalonia `xmlns:tiles="using:esegece.sgcDashboard"`, or create them in code.

## Before you start, ask the developer

Use a structured question tool if your host has one, for example Claude Code's
`AskUserQuestion`. Otherwise ask in chat:

1. **WinForms, WPF or Avalonia?** The classes are `TsgcWinForms*`,
   `TsgcWpf*` or `TsgcAvalonia*`; the members are the same.
2. **Registered or Community?** Community has no drag and resize, no
   `SaveLayout`/`LoadLayout`, no cross-filtering, no `EditMode`, `AddTile`
   or undo, and no live sources. Code that uses them does not compile there.
3. **Where does the data come from?** Rows appended in code, a `DataTable`
   (`LoadFrom`), a worker thread, or a socket feed.
4. **Which tile contents?** Each data tile needs the package and licence of
   its product (sgcCharts, sgcGauges, sgcGrid, sgcPivotGrid, sgcMaps).
5. **Fixed layout or user editable?** A user editable layout needs a `Name`
   on every tile and a place to store the JSON.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcWinFormsDashboard` / `TsgcWpfDashboard` / `TsgcAvaloniaDashboard` | The grid that places, moves, resizes and saves the tiles |
| `TsgcWinFormsDashboardTile` / `TsgcWpfDashboardTile` / `TsgcAvaloniaDashboardTile` | A plain tile that hosts any control |
| `TsgcWinFormsKPICard` / `TsgcWpfKPICard` / `TsgcAvaloniaKPICard` | Title, value, trend and sparkline card |
| `...DashboardChartTile`, `...GaugeTile`, `...GridTile`, `...PivotTile` | Built-in tiles bound to a data source (`...MapTile` on WinForms only) |
| `TsgcDashboardDataSource` | Shared, thread safe rows for the built-in tiles |
| `TsgcWinFormsDashboardDesignPanel` (and WPF, Avalonia) | Ready made runtime designer (Registered) |
| `TsgcWinFormsDashboardAI` (and WPF, Avalonia) | Routes a typed question to the tile it is about |
| `TsgcDashboardSource_WebSocket`, `_MQTT`, `_SSE` | Push a JSON value from a live connection into a KPI card (Registered) |

## Quickstart, WinForms

```csharp
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcDashboard;
using esegece.sgcUICore;

namespace Sample
{
    public class DashboardForm : Form
    {
        private readonly TsgcWinFormsDashboard FDashboard;
        private readonly TsgcWinFormsKPICard FRevenue;
        private readonly TsgcDashboardDataSource FSales;

        public DashboardForm()
        {
            Text = "Sales";
            Width = 1100;
            Height = 680;

            // a 12 column grid that fills the form
            FDashboard = new TsgcWinFormsDashboard();
            FDashboard.Dock = DockStyle.Fill;
            FDashboard.Columns = 12;
            FDashboard.RowHeight = 110;
            Controls.Add(FDashboard);

            // a tile at column 0, row 0, 3 columns wide and 2 rows high
            TsgcWinFormsDashboardTile oTile = new TsgcWinFormsDashboardTile();
            oTile.Name = "tileRevenue";
            oTile.Col = 0;
            oTile.Row = 0;
            oTile.ColSpan = 3;
            oTile.RowSpan = 2;
            oTile.ShowHeader = false; // the card draws its own title
            FRevenue = new TsgcWinFormsKPICard();
            FRevenue.Dock = DockStyle.Fill;
            FRevenue.Title = "Revenue";
            FRevenue.Value = "12,480 USD";
            FRevenue.Trend = TsgcDashboardKPITrend.ktUp;
            FRevenue.TrendValue = "+4.2 %";
            FRevenue.FooterText = "vs last week";
            FRevenue.AddValue(11200); // the sparkline
            FRevenue.AddValue(11900);
            FRevenue.AddValue(12480);
            oTile.Controls.Add(FRevenue);
            FDashboard.Controls.Add(oTile);

            // shared rows: a chart groups them, a gauge aggregates a column
            FSales = new TsgcDashboardDataSource();
            FSales.Columns.Add("Region");
            FSales.Columns.Add("Amount");
            FSales.BeginUpdate();
            try
            {
                FSales.AppendRow("West", 1200.0);
                FSales.AppendRow("East", 800.0);
                FSales.AppendRow("West", 450.0);
            }
            finally
            {
                FSales.EndUpdate();
            }

            TsgcWinFormsDashboardChartTile oChart = new TsgcWinFormsDashboardChartTile();
            oChart.Name = "tileSalesByRegion";
            oChart.Title = "Sales by region";
            oChart.Col = 3;
            oChart.Row = 0;
            oChart.ColSpan = 6;
            oChart.RowSpan = 3;
            oChart.DataSource = FSales;
            oChart.ArgumentColumn = "Region";
            oChart.ValueColumns.Add("Amount");
            oChart.ChartKind = TsgcChartTableLinkKind.tlkBar;
            FDashboard.Controls.Add(oChart);

            // the range first: a value bound before it is clamped
            TsgcWinFormsDashboardGaugeTile oGauge = new TsgcWinFormsDashboardGaugeTile();
            oGauge.Name = "tileTotal";
            oGauge.Title = "Total sales";
            oGauge.Col = 9;
            oGauge.Row = 0;
            oGauge.ColSpan = 3;
            oGauge.RowSpan = 3;
            oGauge.Minimum = 0;
            oGauge.Maximum = 5000;
            oGauge.GaugeKind = TsgcDashboardGaugeKind.dgkRadial;
            oGauge.DataSource = FSales;
            oGauge.ValueColumn = "Amount";
            oGauge.Aggregate = TsgcDashboardAggregate.dagSum;
            FDashboard.Controls.Add(oGauge);

            // one property themes the dashboard, the tiles and the hosted controls
            FDashboard.Theme = TsgcUITheme.utDark;
        }
    }
}
```

A tile whose `Col` and `Row` stay at -1 is placed by auto-flow in the first
free slot.

## Quickstart, WPF

```xml
<Window x:Class="Sample.DashboardWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        xmlns:tiles="clr-namespace:esegece.sgcDashboard;assembly=esegece.sgcDashboard.Charts.Wpf"
        Title="Sales" Width="1100" Height="680">
    <sgc:TsgcWpfDashboard x:Name="Dashboard" Columns="12" RowHeight="110">
        <sgc:TsgcWpfDashboardTile x:Name="tileRevenue" Col="0" Row="0" ColSpan="3" RowSpan="2" ShowHeader="False">
            <sgc:TsgcWpfKPICard x:Name="kpiRevenue" Title="Revenue" Value="12,480 USD" Trend="ktUp"
                                TrendValue="+4.2 %" FooterText="vs last week" />
        </sgc:TsgcWpfDashboardTile>
        <tiles:TsgcWpfDashboardChartTile x:Name="tileSalesByRegion" Title="Sales by region"
                                         Col="3" Row="0" ColSpan="9" RowSpan="3"
                                         ArgumentColumn="Region" ChartKind="tlkBar" />
    </sgc:TsgcWpfDashboard>
</Window>
```

```csharp
using System.Windows;
using esegece.sgcDashboard;

namespace Sample
{
    public partial class DashboardWindow : Window
    {
        private readonly TsgcDashboardDataSource FSales = new TsgcDashboardDataSource();

        public DashboardWindow()
        {
            InitializeComponent();
            FSales.Columns.Add("Region");
            FSales.Columns.Add("Amount");
            FSales.AppendRow("West", 1200.0);
            FSales.AppendRow("East", 800.0);
            tileSalesByRegion.DataSource = FSales;
            tileSalesByRegion.ValueColumns.Add("Amount");
            kpiRevenue.AddValue(11200);
            kpiRevenue.AddValue(12480);
        }
    }
}
```

## Quickstart, Avalonia

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        xmlns:tiles="using:esegece.sgcDashboard"
        x:Class="Sample.DashboardAvaloniaWindow"
        Title="Sales" Width="1100" Height="680">
    <sgc:TsgcAvaloniaDashboard x:Name="Dashboard" Columns="12" RowHeight="110">
        <sgc:TsgcAvaloniaDashboardTile x:Name="tileRevenue" Col="0" Row="0" ColSpan="3" RowSpan="2" ShowHeader="False">
            <sgc:TsgcAvaloniaKPICard x:Name="kpiRevenue" Title="Revenue" Value="12,480 USD" Trend="ktUp"
                                     TrendValue="+4.2 %" FooterText="vs last week" />
        </sgc:TsgcAvaloniaDashboardTile>
        <tiles:TsgcAvaloniaDashboardChartTile x:Name="tileSalesByRegion" Title="Sales by region"
                                              Col="3" Row="0" ColSpan="9" RowSpan="3"
                                              ArgumentColumn="Region" ChartKind="tlkBar" />
    </sgc:TsgcAvaloniaDashboard>
</Window>
```

```csharp
using Avalonia.Controls;
using esegece.sgcDashboard;

namespace Sample
{
    public partial class DashboardAvaloniaWindow : Window
    {
        private readonly TsgcDashboardDataSource FSales = new TsgcDashboardDataSource();

        public DashboardAvaloniaWindow()
        {
            InitializeComponent();
            FSales.Columns.Add("Region");
            FSales.Columns.Add("Amount");
            FSales.AppendRow("West", 1200.0);
            FSales.AppendRow("East", 800.0);
            tileSalesByRegion.DataSource = FSales;
            tileSalesByRegion.ValueColumns.Add("Amount");
        }
    }
}
```

In code, WPF adds a tile with `Dashboard.Tiles.Add(oTile)` and Avalonia the
same; a tile's hosted control is its `Content`, on WinForms it goes into
the tile's `Controls`.

## Live data from a worker thread

`TsgcDashboardDataSource` is thread safe: append rows from any thread and
every data tile bound to it rebinds once on its UI thread. A KPI card is a
control, so its texts change on the UI thread only:

```csharp
using System;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcDashboard;

namespace Sample
{
    public class LiveDashboardFeed : IDisposable
    {
        private readonly Control FOwner;
        private readonly TsgcDashboardDataSource FSales;
        private readonly TsgcWinFormsKPICard FCard;
        private readonly System.Threading.Timer FTimer;
        private readonly Random FRandom = new Random();
        private double FTotal;

        public LiveDashboardFeed(Control aOwner, TsgcDashboardDataSource aSales, TsgcWinFormsKPICard aCard)
        {
            FOwner = aOwner;
            FSales = aSales;
            FCard = aCard;
            FTimer = new System.Threading.Timer(DoTick, null, 1000, 1000);
        }

        // runs on a thread pool thread
        private void DoTick(object aState)
        {
            double vAmount = 100 + FRandom.Next(900);
            FTotal += vAmount;
            FSales.AppendRow(FRandom.Next(2) == 0 ? "West" : "East", vAmount); // any thread
            double vTotal = FTotal;
            FOwner.BeginInvoke(new Action(() =>
            {
                // UI thread: Dispatcher.BeginInvoke on WPF, Dispatcher.UIThread.Post on Avalonia
                FCard.Value = vTotal.ToString("#,##0") + " USD";
                FCard.AddValue(vTotal);
            }));
        }

        public void Dispose()
        {
            FTimer.Dispose();
        }
    }
}
```

To let the user arrange the tiles (Registered), set `AllowDrag = true` and
`AllowResize = true`, then `FDashboard.SaveLayoutToFile(vFile)` and later
`FDashboard.LoadLayoutFromFile(vFile)`. `SaveLayout()` and `LoadLayout(json)`
work on a string. The bridge `TsgcDashboardSource_WebSocket` (package
`esegece.sgcDashboard.sgcWebSockets`) takes a `Client`, a `Card` and the JSON
paths `ValuePath`, `TrendValuePath` and `TitlePath`, plus `ValueFormat`, and
updates the card from every message once `Active` is true.

## Things that catch people out

- Community builds without `AllowDrag`, `AllowResize`, `SaveLayout*`,
  `LoadLayout*`, `EditMode`, `AddTile`, `RemoveTile`, `Undo`, the filter bar
  and the design panels. Code that references them does not compile there.
- A layout names the tile kind. The tile class of that kind must be
  registered before `LoadLayout` runs: the data tiles register themselves when
  their assembly loads, and `TsgcWinFormsDashboardChartTile.Register()` (each
  data tile has one) does it explicitly when nothing else touched the assembly.
- Give every tile and data source a `Name`. The layout refers to them by name.
- Set `Maximum` of a gauge tile before you bind its data, or the first value
  is clamped to the old range.
- The XAML prefix `sgc` maps the dashboard assembly only. The chart, gauge,
  grid and pivot tiles need their own `clr-namespace` (WPF) or `using:`
  (Avalonia) prefix.
- The map tile exists on WinForms only.
- The theme reaches a hosted control only through its own `Theme` property.
  Controls nested inside a panel of a tile keep their own colours.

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
