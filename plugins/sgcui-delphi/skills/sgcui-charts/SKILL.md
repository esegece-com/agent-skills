---
name: sgcui-charts
description: Use for the eSeGeCe sgcCharts live data charts in Delphi or C++Builder: TsgcChart and TsgcVCLChart, line, area, bar, scatter, pie, radar, heatmap, treemap, funnel, financial candlestick and OHLC series, technical indicators (SMA, EMA, Bollinger, RSI, MACD, VWAP), manual, dataset, JSON and CSV sources, and live MQTT, WebSocket, SSE and Binance sources.
compatibility: Requires Delphi 7 to Delphi 13 (FireMonkey from Delphi XE6), or C++Builder 2007 to 13. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI
---

# sgcCharts

sgcCharts is a live data charting library. A data source appends points or
OHLC candles to the ring buffer of a series, and a view draws a decimated
snapshot of that buffer, so a feed with thousands of updates a second still
renders at a steady frame rate. The chart model (`TsgcChart`) holds axes,
series and annotations and draws nothing by itself; a VCL view, a FireMonkey
view or a headless renderer paints it.

## When to use this skill

- Draw line, area, bar, scatter, bubble, box plot, waterfall, range area,
  candlestick, OHLC, pie, radar, funnel, treemap or heatmap charts
- Chart a live feed (a thread, a socket, MQTT, Server-Sent Events, a Binance
  stream) without flooding the UI
- Keep only the newest N points in a ring buffer
- Bind a chart to a `TDataSet` so it follows inserts, edits and filters
- Mark limits, bands and the last value with annotations
- Let the end user restyle a chart at run time with the chart editor
- Render a chart to PNG or SVG in a service with no window
- Add financial indicators (SMA, EMA, Bollinger, RSI, MACD, volume) in panes

For dashboards made of chart tiles, load `sgcui-dashboard`. For single value
dials and meters, load `sgcui-gauges`. For the sgcWebSockets clients that
feed the bridge data sources, load `sgcwebsockets-core` or `sgcwebsockets-mq`.

## Install and uses clause

The components are on the SGC Charts palette page. The model, the series and
the data sources are framework neutral; only the views differ:

| Unit | What it gives you |
| --- | --- |
| `sgcCharts_Chart` | `TsgcChart` with its axes, legend, title and `Annotations` |
| `sgcCharts_Types` | enums such as `capBottom`, `capLeft`, `catDateTime` |
| `sgcCharts_VCL` / `sgcCharts_FMX` | `TsgcVCLChart` / `TsgcFMXChart`, the views |
| `sgcCharts_Renderer` | `TsgcChartRenderer`, headless PNG and SVG output |
| `sgcCharts_Series` | line, fast line, step line, area, bar, scatter, candlestick, OHLC |
| `sgcCharts_Series_Business` | bubble, box plot, waterfall, range area |
| `sgcCharts_Series_Pie`, `_Radar`, `_Funnel`, `_Treemap`, `_Heatmap` | the category series and the heatmap |
| `sgcCharts_Buffer` | `TsgcChartBuffer`, `TsgcChartOHLCBuffer`, `cbmOverwrite`, `cbmGrow` |
| `sgcCharts_DataSource` | `TsgcChartDataSource_Manual` |
| `sgcCharts_DataSource_DataSet`, `_JSON`, `_CSV`, `_Table` | the other core data sources |
| `sgcCharts_Annotation` | `cakText` to `cakCallout`, `cadSolid`, `cadDash`, `cadDot` |
| `sgcCharts_Series_Financial`, `sgcCharts_Aggregator` | indicators, volume, candle aggregation (Registered) |
| `sgcChartsWS_DataSource_MQTT`, `_WebSocket`, `_SSE`, `_Binance` | bridge data sources, need sgcWebSockets (Registered) |

The FireMonkey view exists from Delphi XE6.

## Before you start, ask the developer

If your host offers a structured question tool, for example Claude Code's
`AskUserQuestion`, use it. Otherwise ask in chat before writing code:

1. **VCL, FireMonkey or headless?** The model and the series are the same;
   pick `TsgcVCLChart`, `TsgcFMXChart` or `TsgcChartRenderer`.
2. **Which edition?** sgcCharts is in the Professional licence bundle and
   above. Community has the 17 series, the views, the buffers, the core data
   sources, annotations, interaction and the runtime editor, but no financial
   pack (panes, indicators, volume, aggregator, drawing tools) and no
   sgcWebSockets bridge.
3. **Where does the data come from?** Values in hand (manual source), a
   `TDataSet`, a JSON or CSV document, or a live sgcWebSockets connection.
4. **How much history?** Every X/Y series keeps `Capacity` points (100000 by
   default) and drops the oldest in `cbmOverwrite` mode. Ask whether the
   chart is a sliding window or must keep everything (`cbmGrow`).
5. **Is X a time?** Then set `AxisType := catDateTime` on the bottom axis.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcChart` | The model: axes, series, annotations, legend, theme |
| `TsgcVCLChart`, `TsgcFMXChart` | Views with zoom, pan, crosshair, tooltips and `ShowEditor` |
| `TsgcChartRenderer` | PNG or SVG output with no window |
| 17 series | X/Y: Line, FastLine, StepLine, Area, RangeArea, Bar, Scatter, Bubble, BoxPlot, Waterfall. OHLC: Candlestick, OHLC. Category: Pie, Radar, Funnel, Treemap. Grid: Heatmap |
| `TsgcChartDataSource_Manual` | Thread safe appends of values the application already has |
| `TsgcChartDataSource_DataSet` | Rows of a `TDataSet`, optionally live |
| `TsgcChartDataSource_JSON`, `_CSV` | Documents and files, read through `Mapping` |
| `TsgcChartTableLink` | Charts the data of a grid or another `IsgcUITable` |
| `TsgcChartDataSource_MQTT`, `_WebSocket`, `_SSE`, `_Binance` | Live feeds from sgcWebSockets clients |
| Indicator series, `TsgcChartAggregator` | SMA, EMA, WMA, Bollinger, RSI, MACD, Stochastic, ATR, VWAP, Volume, ticks to candles |

The series class names are `TsgcChartSeries_<Name>`, for example
`TsgcChartSeries_Candlestick`.

## Quickstart, VCL

```pascal
uses
  SysUtils, Classes, Controls, Forms,
  sgcCharts_Chart, sgcCharts_Types, sgcCharts_Series, sgcCharts_VCL;

procedure TForm1.FormCreate(Sender: TObject);
var
  i: Integer;
begin
  // the model: axes, series and data; it draws nothing by itself
  FChart := TsgcChart.Create(Self);
  FChart.Title.Text := 'Sine';
  FChart.Axes.Add.Name := 'bottom';
  FChart.Axes[0].Position := capBottom;
  FChart.Axes.Add.Name := 'left';
  FChart.Axes[1].Position := capLeft;
  // the view repaints whenever the model changes
  FView := TsgcVCLChart.Create(Self);
  FView.Parent := Self;
  FView.Align := alClient;
  FView.Chart := FChart;
  // a series is a component of its own, linked to the model
  FSeries := TsgcChartSeries_Line.Create(Self);
  FSeries.Chart := FChart;
  FSeries.AxisX := 'bottom';
  FSeries.AxisY := 'left';
  for i := 0 to 99 do
    FSeries.AddXY(i, Sin(i / 10) * 50 + 50);
end;
```

A series plots against the axes named by `AxisX` and `AxisY`, so give every
axis a `Name`. `AddY` appends at the next X (0, 1, 2 and so on) when X is just
a sample index.

## Quickstart, FireMonkey

```pascal
uses
  System.SysUtils, System.Classes, FMX.Types, FMX.Forms,
  sgcCharts_Chart, sgcCharts_Types, sgcCharts_Series, sgcCharts_FMX;

procedure TForm2.FormCreate(Sender: TObject);
var
  i: Integer;
begin
  FChart := TsgcChart.Create(Self);
  FChart.Axes.Add.Name := 'bottom';
  FChart.Axes[0].Position := capBottom;
  FChart.Axes.Add.Name := 'left';
  FChart.Axes[1].Position := capLeft;
  FView := TsgcFMXChart.Create(Self);
  FView.Parent := Self;
  FView.Align := TAlignLayout.Client;
  FView.Chart := FChart;
  FSeries := TsgcChartSeries_Area.Create(Self);
  FSeries.Chart := FChart;
  FSeries.AxisX := 'bottom';
  FSeries.AxisY := 'left';
  // AddY appends at the next X: 0, 1, 2...
  for i := 0 to 49 do
    FSeries.AddY(Random(100));
end;
```

## Live data from a feed

Do not append from a timer on the main thread for real feeds. Bind a data
source to the series: appends are thread safe, and `Throttle` coalesces the
repaints. This example also adds a limit line and a callout on the newest
point, and opens the runtime editor:

```pascal
uses
  Windows, SysUtils, Classes, Controls, Forms,
  sgcCharts_Chart, sgcCharts_Types, sgcCharts_Buffer, sgcCharts_Series,
  sgcCharts_DataSource, sgcCharts_Annotation, sgcCharts_VCL;

type
  TFeedThread = class(TThread)
  private
    FSource: TsgcChartDataSource_Manual;
  protected
    procedure Execute; override;
  public
    constructor Create(aSource: TsgcChartDataSource_Manual);
  end;

constructor TFeedThread.Create(aSource: TsgcChartDataSource_Manual);
begin
  FSource := aSource;
  inherited Create(False);
end;

procedure TFeedThread.Execute;
begin
  while not Terminated do
  begin
    // thread safe: the append takes the buffer lock
    FSource.AppendValue(Now, 50 + Random(50));
    Sleep(5);
  end;
end;

procedure TForm1.FormCreate(Sender: TObject);
var
  oNote: TsgcChartAnnotation;
begin
  FChart := TsgcChart.Create(Self);
  FChart.Axes.Add.Name := 'bottom';
  FChart.Axes[0].Position := capBottom;
  FChart.Axes[0].AxisType := catDateTime;
  FChart.Axes.Add.Name := 'left';
  FChart.Axes[1].Position := capLeft;
  FView := TsgcVCLChart.Create(Self);
  FView.Parent := Self;
  FView.Align := alClient;
  FView.Chart := FChart;

  FSeries := TsgcChartSeries_FastLine.Create(Self);
  FSeries.Name := 'Feed'; // AnchorSeries and FindComponent use the Name
  FSeries.Chart := FChart;
  FSeries.AxisX := 'bottom';
  FSeries.AxisY := 'left';
  // a ring buffer: keep the newest 10000 points, drop the oldest
  FSeries.Capacity := 10000;
  FSeries.BufferMode := cbmOverwrite;

  // the source binds to the buffer of the series
  FSource := TsgcChartDataSource_Manual.Create(Self);
  FSource.Series := FSeries;
  FSource.Throttle := 50; // at most one repaint every 50 ms

  oNote := FChart.Annotations.Add;
  oNote.Kind := cakHorizontalLine;
  oNote.Y1 := 90;
  oNote.Dash := cadDash;
  oNote.Text := 'Limit 90';
  oNote := FChart.Annotations.Add;
  oNote.Kind := cakCallout;
  oNote.AnchorSeries := 'Feed';
  oNote.AnchorPoint := -1; // follows the newest point
  oNote.Text := 'Last reading';

  FFeed := TFeedThread.Create(FSource);
end;

procedure TForm1.FormDestroy(Sender: TObject);
begin
  // stop the feed before the source and the series are freed
  FFeed.Terminate;
  FFeed.WaitFor;
  FFeed.Free;
end;

procedure TForm1.btnEditClick(Sender: TObject);
begin
  // a change of the series type in the editor replaces the instance:
  // look the series up again, the data source is rebound for you
  if FView.ShowEditor then
    FSeries := FindComponent('Feed') as TsgcChartSeries_XY;
end;
```

- Every append takes the buffer lock, so the feed thread and the render
  thread never block each other for long.
- `TsgcChartOHLCBuffer.UpdateLast` and the series `AddOHLC` replace the newest
  candle when its X is the same, which is what a forming candle needs.
- For an sgcWebSockets feed, use a bridge source instead of a thread: set its
  `Client` (for MQTT a `TsgcWSPClient_MQTT`), `TopicFilter`,
  `PayloadFormat := cpfJSON` and `Mapping.XPath`, `Mapping.YPath`. It chains
  the client's message handler, so your own handler still fires.

## Binding a dataset

```pascal
uses
  SysUtils, Classes, Forms, DB, DBClient, MidasLib,
  sgcCharts_Chart, sgcCharts_Types, sgcCharts_Series,
  sgcCharts_DataSource_DataSet;

procedure TForm1.BindSales;
begin
  FSales := TClientDataSet.Create(Self);
  FSales.FieldDefs.Add('Day', ftDateTime);
  FSales.FieldDefs.Add('Amount', ftFloat);
  FSales.CreateDataSet;

  FBars := TsgcChartSeries_Bar.Create(Self);
  FBars.Chart := FChart;
  FBars.AxisX := 'bottom';
  FBars.AxisY := 'left';

  FBinding := TsgcChartDataSource_DataSet.Create(Self);
  FBinding.Series := FBars;
  FBinding.XField := 'Day';
  FBinding.YField := 'Amount';
  FBinding.Throttle := 250; // a burst of posts becomes one reload
  FBinding.DataSet := FSales;
  FBinding.Live := True; // follow posts, deletes, filters, open and close

  FSales.AppendRecord([Date - 1, 1200.0]);
  FSales.AppendRecord([Date, 1350.0]);
end;
```

`Live` reloads the chart when a record is posted, deleted or filtered, and
when the dataset opens or closes. Each reload reads every row, so raise
`Throttle` for a large dataset that changes often. Without `Live`, call
`LoadFromDataSet` or `Refresh` yourself. `FollowCursor` moves the chart focus
with the current record, so a grid and a chart on the same dataset move
together. Use `LabelField` for pie, radar, funnel and treemap series, and
`ExtraFields` for bubble size, range area low, box plot quartiles or
waterfall kind.

## Things that catch people out

- `TsgcChart` alone shows nothing. It needs a view (`TsgcVCLChart`,
  `TsgcFMXChart`) or a `TsgcChartRenderer` whose `Chart` points at it.
- From Delphi 2010 the data source notifies through `TThread.Queue`, so a
  console application or a service must call `CheckSynchronize`. Delphi 7 to
  2009 notify in the appending thread; synchronize before touching controls.
- X must not decrease. A point with a lower X than the previous one clears the
  `Monotonic` flag of the buffer until `Clear`, and from then on the visible
  range is found by a linear scan and decimation is skipped.
- A series type change in the runtime editor frees the old series and creates
  a new one with the same `Name`. A field that still points at the old series
  is a dangling pointer; look it up again or use `OnSeriesReplaced` of
  `TsgcChartEditorModel`.
- Annotations are not interactive and are not saved to JSON. User drawn trend
  lines are the drawing tools of the financial pack.
- The financial units compile empty in Community, and the bridge units are
  not shipped there at all. The bridge also needs sgcWebSockets installed.
- `Capacity` and `BufferMode` belong to the series. Shrinking `Capacity` below
  the current count discards the oldest points.

## Routing

- **Find a component**: `reference/components-index.md` lists every component and its `unit`, grouped by module.
- **Uses clause**: add the component's `unit:` value (shown on its API page) to your `uses` clause. Nothing compiles without it.
- **API detail**: `reference/api/<Component>.md` has the Properties, Events and Methods, each in both Delphi and C++Builder form. Where the help documents a component, the page also opens with an `Overview` section (what it is and how to set it up) and ends with `Method details` (parameters, return value, remarks and examples for each documented method).
- **Option / enum / event types**: property and event types link to `reference/types/<TypeName>.md`, which documents the sub-properties of option classes, the values of enums, and the parameter list of event handlers.
- **Examples**: `examples/index.md` is the full demo catalog; `examples/<Component>.md` is a focused, real usage snippet.
- **Concepts**: `concepts/overview.md` (getting started + uses-clause rule).
- **Version history**: `reference/history.md` lists what changed in each sgcUI release.

Only public and published members are documented. Method bodies, private fields and protected members are intentionally not included.

