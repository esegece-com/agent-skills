---
name: sgcui-dotnet-charts
description: Use for the eSeGeCe sgcCharts live data charts in C# or .NET: the shared TsgcChart model with TsgcWinFormsChart, TsgcWpfChart and TsgcAvaloniaChart, line, area, bar, scatter, pie, radar, heatmap, treemap, funnel, financial candlestick and OHLC series, indicators, data sources and live WebSocket, MQTT, SSE and Binance feeds.
compatibility: Requires .NET 8 to 10 or .NET Framework 4.7.2 on Windows for the WinForms and WPF controls, .NET 8 to 10 with Avalonia 12 for the Avalonia controls; the models also target .NET Standard 2.0 and .NET 6. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI .NET
---

# sgcCharts .NET

sgcCharts is a live data charting library for .NET. A series keeps its points
in a ring buffer, a data source appends to that buffer from any thread, and a
view draws a decimated snapshot at most `MaxFPS` times a second, so a feed of
100,000 points a second still renders smoothly. The model (`TsgcChart`) holds
the axes, series, annotations and legend and draws nothing by itself; a
WinForms, WPF or Avalonia view or the headless `TsgcChartRenderer` paints it.

## When to use this skill

- Draw line, area, bar, scatter, bubble, box plot, waterfall, range area,
  candlestick, OHLC, pie, radar, funnel, treemap or heatmap charts
- Bind a series to an `ObservableCollection`, a `BindingList`, a `DataTable`
  or a WPF `ICollectionView` with MVVM
- Chart a live feed from a worker thread, a socket or MQTT without flooding
  the UI thread
- Keep only the newest N points (a sliding window)
- Mark limits, bands and the last value with annotations
- Let the end user restyle a chart with the runtime editor
- Render PNG or SVG in a service with no window

For dashboards made of chart tiles, load `sgcui-dotnet-dashboard`. For single
value dials and meters, load `sgcui-dotnet-gauges`. For the sgcWebSockets
clients that feed the bridge data sources, load `sgcwebsockets-dotnet`.

## Install

| Package | What it gives you |
| --- | --- |
| `esegece.sgcCharts` | `TsgcChart`, the 17 series, buffers, data sources, annotations, editor model |
| `esegece.sgcCharts.Rendering` | `TsgcChartRenderer` (SkiaSharp), PNG and SVG with no window |
| `esegece.sgcCharts.WinForms` | `TsgcWinFormsChart`, `TsgcWinFormsChartSeries`, the editor |
| `esegece.sgcCharts.Wpf` | `TsgcWpfChart`, `TsgcWpfChartSeries`, `TsgcWpfChartAxis` |
| `esegece.sgcCharts.Avalonia` | `TsgcAvaloniaChart`, `TsgcAvaloniaChartSeries`, `TsgcAvaloniaChartAxis` |
| `esegece.sgcCharts.sgcWebSockets` | MQTT, WebSocket, SSE and Binance data sources (Registered only) |

Community packages add `.Community` to the id, for example
`esegece.sgcCharts.Wpf.Community`; the sgcWebSockets bridge has no Community
package. Every type is in the `esegece.sgcCharts` namespace. XAML uses the
sgcUI namespace:

```
xmlns:sgc="https://www.esegece.com/sgcui"
```

## Before you start, ask the developer

If your host offers a structured question tool, for example Claude Code's
`AskUserQuestion`, use it. Otherwise ask in chat before writing code:

1. **WinForms, WPF, Avalonia or headless?** The model and the series are the
   same; pick `TsgcWinFormsChart`, `TsgcWpfChart`, `TsgcAvaloniaChart` or
   `TsgcChartRenderer`.
2. **Which edition?** Community has the 17 series, the views, the renderer,
   the buffers, the data sources, annotations, interaction and the editor. The
   financial pack (panes, indicators, volume, aggregator, drawing tools), the
   table link chart shaping and the sgcWebSockets bridge are Registered only.
3. **Where does the data come from?** A bound collection (declared series), a
   worker thread or socket (`TsgcChartDataSource_Manual`), a `DataTable`, JSON
   or CSV, or an sgcWebSockets client.
4. **How much history?** Each X/Y series keeps `Capacity` points and, with
   `BufferMode = cbmOverwrite`, drops the oldest. `cbmGrow` keeps everything.
5. **Is X a time?** Then set `AxisType = TsgcChartAxisType.catDateTime` on the
   X axis and pass `DateTime.ToOADate()` values.

## Components in this skill

| Type | Use it for |
| --- | --- |
| `TsgcChart` | The model: `Axes` (an `X` and a `Y` axis exist from the start), `Title`, `Subtitle`, `Legend`, `Annotations`, `Theme`, `MaxFPS` |
| `TsgcWinFormsChart`, `TsgcWpfChart`, `TsgcAvaloniaChart` | Views with zoom, pan, crosshair, tooltips, `SaveToPNG`, `SaveToSVG`, `Print`, `ExportToPDF` and the editor |
| `TsgcChartRenderer` | PNG or SVG with no window |
| `TsgcChartSeries_<Name>` | Line, FastLine, StepLine, Area, RangeArea, Bar, Scatter, Bubble, BoxPlot, Waterfall, Candlestick, OHLC, Pie, Radar, Funnel, Treemap, Heatmap |
| `TsgcWinFormsChartSeries`, `TsgcWpfChartSeries`, `TsgcAvaloniaChartSeries` | A declared series bound to a list through member paths (`XMember`, `YMember`, `OpenMember` to `CloseMember`, `LabelMember`) |
| `TsgcChartDataSource_Items` | The binding source behind a declared series, usable from code |
| `TsgcChartDataSource_Manual` | Thread safe appends with throttled repaints |
| `TsgcChartDataSource_DataSet`, `_Table`, `_JSON`, `_CSV` | ADO.NET data, other sgcUI tables, documents and files |
| `TsgcChartDataSource_MQTT`, `_WebSocket`, `_SSE`, `_Binance` | Live feeds from sgcWebSockets clients (Registered) |

## Quickstart, WinForms

```csharp
using System;
using System.Windows.Forms;
using esegece.sgcCharts;

namespace ChartsSample
{
    public class TSineForm : Form
    {
        private readonly TsgcChart FChart;
        private readonly TsgcChartSeries_Line FLine;
        private readonly TsgcWinFormsChart FView;

        public TSineForm()
        {
            // the model: axes X and Y exist already, it draws nothing by itself
            FChart = new TsgcChart();
            FChart.Title.Text = "Sine";
            // a series is linked to the model through Chart
            FLine = new TsgcChartSeries_Line();
            FLine.Chart = FChart;
            FLine.Title = "sin(x)";
            for (int i = 0; i < 100; i++)
                FLine.AddXY(i, Math.Sin(i / 10.0) * 50 + 50);
            // the view repaints whenever the model changes
            FView = new TsgcWinFormsChart();
            FView.Dock = DockStyle.Fill;
            FView.Chart = FChart;
            Controls.Add(FView);
        }

        protected override void Dispose(bool disposing)
        {
            if (disposing)
            {
                FView.Chart = null;
                FLine.Dispose();
                FChart.Dispose();
            }
            base.Dispose(disposing);
        }
    }
}
```

`AddY` appends at the next X (0, 1, 2 and so on) when X is only a sample
index. A series plots against the axes named by `AxisX` and `AxisY` ("X" and
"Y" by default). On WinForms the designer can also add declared series to
`TsgcWinFormsChart.Series` and bind them to a `BindingSource` through
`DataSource`, `DataMember` and the member properties.

## Quickstart, WPF with MVVM

Declare the series in XAML and bind `ItemsSource` to a collection of the view
model. An item added at the end is appended; any other change reloads the
series.

```xml
<Window x:Class="ChartsSample.TSalesWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        Title="Sales" Width="900" Height="500">
    <sgc:TsgcWpfChart>
        <sgc:TsgcWpfChart.Axes>
            <sgc:TsgcWpfChartAxis Name="X" AxisType="catDateTime" />
            <sgc:TsgcWpfChartAxis Name="Y" Title="EUR" />
        </sgc:TsgcWpfChart.Axes>
        <sgc:TsgcWpfChartSeries SeriesKind="cskBar" ItemsSource="{Binding Sales}"
                                XMember="Day" YMember="Amount" Title="Sales" />
        <sgc:TsgcWpfChartSeries SeriesKind="cskLine" ItemsSource="{Binding Sales}"
                                XMember="Day" YMember="Target" Title="Target" Color="#FFE53935" />
    </sgc:TsgcWpfChart>
</Window>
```

```csharp
using System;
using System.Collections.ObjectModel;
using System.Windows;
using System.Windows.Threading;

namespace ChartsSample
{
    public class TSale
    {
        public DateTime Day { get; set; }
        public double Amount { get; set; }
        public double Target { get; set; }
    }

    public class TSalesViewModel
    {
        public ObservableCollection<TSale> Sales { get; } = new ObservableCollection<TSale>();
    }

    public partial class TSalesWindow : Window
    {
        private readonly TSalesViewModel FModel = new TSalesViewModel();
        private readonly Random FRandom = new Random();

        public TSalesWindow()
        {
            InitializeComponent();
            for (int i = 30; i > 0; i--)
                DoAddDay(DateTime.Today.AddDays(-i));
            DataContext = FModel;
            // a new day every second, on the UI thread
            DispatcherTimer oTimer = new DispatcherTimer { Interval = TimeSpan.FromSeconds(1) };
            oTimer.Tick += (s, e) => DoAddDay(FModel.Sales[FModel.Sales.Count - 1].Day.AddDays(1));
            oTimer.Start();
        }

        private void DoAddDay(DateTime aDay)
        {
            FModel.Sales.Add(new TSale { Day = aDay, Amount = 800 + FRandom.Next(400), Target = 1000 });
        }
    }
}
```

The X member converts a `DateTime` to the date axis by itself. As for any WPF
`ItemsControl`, a collection changed from a worker thread needs
`BindingOperations.EnableCollectionSynchronization` or the `Dispatcher`.
`ItemsSource` can also be a `CollectionViewSource` or an `ICollectionView`; a
sort or a filter of the view applies to the series.

## Quickstart, Avalonia

Avalonia 12 compiles bindings, so the view declares `x:DataType`.

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        xmlns:vm="using:ChartsSample"
        x:Class="ChartsSample.TPricesWindow"
        x:DataType="vm:TPricesViewModel"
        Title="Prices" Width="900" Height="500">
    <sgc:TsgcAvaloniaChart>
        <sgc:TsgcAvaloniaChartSeries SeriesKind="cskCandlestick" ItemsSource="{Binding Candles}"
                                     XMember="Time" OpenMember="Open" HighMember="High"
                                     LowMember="Low" CloseMember="Close" Title="BTC" />
    </sgc:TsgcAvaloniaChart>
</Window>
```

```csharp
using System;
using System.Collections.ObjectModel;
using Avalonia.Controls;

namespace ChartsSample
{
    public class TCandle
    {
        public DateTime Time { get; set; }
        public double Open { get; set; }
        public double High { get; set; }
        public double Low { get; set; }
        public double Close { get; set; }
    }

    public class TPricesViewModel
    {
        public ObservableCollection<TCandle> Candles { get; } = new ObservableCollection<TCandle>();
    }

    public partial class TPricesWindow : Window
    {
        public TPricesWindow()
        {
            InitializeComponent();
            TPricesViewModel oModel = new TPricesViewModel();
            double vPrice = 100;
            for (int i = 0; i < 60; i++)
            {
                double vClose = vPrice + Math.Sin(i / 5.0) * 3;
                oModel.Candles.Add(new TCandle { Time = DateTime.Today.AddMinutes(i), Open = vPrice,
                    High = Math.Max(vPrice, vClose) + 1, Low = Math.Min(vPrice, vClose) - 1, Close = vClose });
                vPrice = vClose;
            }
            DataContext = oModel;
        }
    }
}
```

On Avalonia, changes raised on a worker thread are delivered on the UI thread
of the chart by the declared series.

## Live data from a worker thread

For a real feed, do not post every point to the UI thread. Bind a
`TsgcChartDataSource_Manual` to the series and append from the feed thread:
appends take the buffer lock, and `Throttle` coalesces the repaints. This
example also keeps a sliding window, draws a limit line and a callout on the
newest point, and opens the runtime editor.

```csharp
using System;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcCharts;

namespace ChartsSample
{
    public class TFeedForm : Form
    {
        private readonly TsgcChart FChart;
        private readonly TsgcChartSeries_FastLine FSeries;
        private readonly TsgcChartDataSource_Manual FSource;
        private readonly TsgcWinFormsChart FView;
        private readonly Thread FFeed;
        private volatile bool FStop;

        public TFeedForm()
        {
            FChart = new TsgcChart();
            FChart.Axes[0].AxisType = TsgcChartAxisType.catDateTime; // Axes[0] is "X"

            FSeries = new TsgcChartSeries_FastLine();
            FSeries.Name = "Feed"; // AnchorSeries finds the series by Name
            FSeries.Chart = FChart;
            FSeries.Capacity = 10000; // keep the newest 10000 points
            FSeries.BufferMode = TsgcChartBufferMode.cbmOverwrite;

            FSource = new TsgcChartDataSource_Manual();
            FSource.Series = FSeries;
            FSource.Throttle = 50; // at most one repaint every 50 ms

            TsgcChartAnnotation oNote = FChart.Annotations.Add();
            oNote.Kind = TsgcChartAnnotationKind.cakHorizontalLine;
            oNote.Y1 = 90;
            oNote.Dash = TsgcChartAnnotationDash.cadDash;
            oNote.Text = "Limit 90";
            oNote = FChart.Annotations.Add();
            oNote.Kind = TsgcChartAnnotationKind.cakCallout;
            oNote.AnchorSeries = "Feed";
            oNote.AnchorPoint = -1; // follows the newest point
            oNote.Text = "Last reading";

            FView = new TsgcWinFormsChart();
            FView.Dock = DockStyle.Fill;
            FView.Chart = FChart;
            FView.DoubleClick += (s, e) => FView.ShowEditor();
            Controls.Add(FView);

            FFeed = new Thread(DoFeed);
            FFeed.IsBackground = true;
            FFeed.Start();
        }

        private void DoFeed()
        {
            Random oRandom = new Random();
            while (!FStop)
            {
                // thread safe: no Invoke needed
                FSource.AppendValue(DateTime.Now.ToOADate(), 50 + oRandom.Next(50));
                Thread.Sleep(5);
            }
        }

        protected override void OnFormClosing(FormClosingEventArgs e)
        {
            // stop the feed before the source and the series are disposed
            FStop = true;
            FFeed.Join();
            base.OnFormClosing(e);
        }

        protected override void Dispose(bool disposing)
        {
            if (disposing)
            {
                FView.Chart = null;
                FSource.Dispose();
                FSeries.Dispose();
                FChart.Dispose();
            }
            base.Dispose(disposing);
        }
    }
}
```

`TsgcChartSeries_XY.AddXY` and `AddY` are thread safe too; the data source
adds the throttle, `Active`, `OnBeforeAppend` (to filter or change a point)
and `OnDataChanged`. On WPF and Avalonia the code is the same with
`TsgcWpfChart` or `TsgcAvaloniaChart`; Avalonia opens the editor with
`await ShowEditorAsync(ownerWindow)`.

For an sgcWebSockets feed (Registered), use a bridge source instead of a
thread: `TsgcChartDataSource_MQTT` takes the MQTT client in `Client`, the
topic filter and a `Mapping` (`XPath`, `YPath`, `TimeFormat`) that reads X
and Y from a JSON payload.

## Rendering with no window

```csharp
using esegece.sgcCharts;

namespace ChartsSample
{
    public static class TReport
    {
        public static void SaveChart(string aPngFile, string aSvgFile)
        {
            using (TsgcChart oChart = new TsgcChart())
            using (TsgcChartSeries_Bar oBars = new TsgcChartSeries_Bar())
            using (TsgcChartRenderer oRenderer = new TsgcChartRenderer())
            {
                oChart.Title.Text = "Quarterly sales";
                oBars.Chart = oChart;
                oBars.AddY(120);
                oBars.AddY(150);
                oBars.AddY(90);
                oBars.AddY(170);
                oRenderer.Chart = oChart;
                oRenderer.Width = 800;
                oRenderer.Height = 400;
                oRenderer.RenderToPNGFile(aPngFile);
                oRenderer.RenderToSVGFile(aSvgFile);
            }
        }
    }
}
```

The renderer needs only `esegece.sgcCharts.Rendering`, so it runs in a
console application, a service or ASP.NET Core.

## Things that catch people out

- `TsgcChart` alone shows nothing. It needs a view or a `TsgcChartRenderer`
  whose `Chart` points at it, and a series needs `Chart` set to appear.
- The chart, the series and the data sources are `IDisposable` and are not
  owned by the view. Clear the view's `Chart`, then dispose the sources, the
  series and the chart; stop feed threads first.
- X must not decrease. A point with a lower X than the previous one turns off
  the fast visible range search and the decimation until `Clear`.
- A date axis expects OLE Automation dates (`DateTime.ToOADate()`). The
  declared series and `TsgcChartDataSource_Items` convert `DateTime` and
  `DateTimeOffset` members for you; `AddXY` does not.
- The runtime editor replaces a series when the user changes its type. Keep a
  name, not a reference, or handle `TsgcChartEditorModel.OnSeriesReplaced`.
- Annotations are not interactive and are not saved. User drawn trend lines
  are the drawing tools of the financial pack (Registered).
- The financial series (`TsgcChartSeries_SMA` to `TsgcChartSeries_Volume`) and
  `TsgcChartAggregator` are not compiled in Community; guard them with
  `#if !SGC_COMMUNITY` in a project that builds both editions.
- `Capacity` belongs to the series. Shrinking it below the current count
  discards the oldest points.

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
