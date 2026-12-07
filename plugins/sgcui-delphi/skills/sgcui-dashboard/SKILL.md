---
name: sgcui-dashboard
description: Use for the eSeGeCe sgcDashboard components in Delphi or C++Builder: dashboard, tiles, KPI cards, the design panel, the AI dashboard, chart, gauge, grid, map and pivot tiles, and live WebSocket, MQTT and SSE data sources.
compatibility: Requires Delphi 7 to Delphi 13 (FireMonkey from Delphi XE6), or C++Builder 2007 to 13. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI
---

# sgcDashboard

sgcDashboard lays out tiles on a column grid and fills them with KPI cards,
charts, gauges, grids, pivots or maps. The dashboard itself holds no data: a
tile either hosts any control you drop into it, or is a built-in tile bound
to a shared `TsgcDashboardDataSource`.

## When to use this skill

- Build a KPI or operations screen from tiles on a 12 column grid
- Show KPI cards with a value, a trend arrow and a sparkline
- Bind a chart, gauge, grid, pivot or map tile to one shared data source
- Let the user drag and resize tiles and save the layout to JSON
- Filter every tile by clicking a bar or a row in another tile (cross-filtering)
- Feed KPI cards live from a WebSocket, MQTT or SSE connection
- Rearrange the tiles for narrow windows with responsive breakpoints

For the control inside a tile, load its own skill: `sgcui-charts`,
`sgcui-gauges`, `sgcui-grid`, `sgcui-pivotgrid` or `sgcui-maps`. Themes are
covered by `sgcui-core`. The WebSocket client that feeds a live source is
documented in the sgcWebSockets skills (`sgcwebsockets-core`).

## Install and uses clause

The sgcUI installer adds `sgcUI\Source` to the library path and installs the
SGC Dashboard palette page. The core units are:

```pascal
uses
  sgcUICore_Theme, sgcDashboard_KPI, sgcDashboard_VCL, sgcDashboard_KPI_VCL;
```

`sgcDashboard_KPI` gives you the trend values (`ktUp`, `ktDown`, `ktNeutral`),
`sgcUICore_Theme` the themes (`utLight`, `utDark`). Each built-in tile lives in
a bridge unit that needs its product installed and licensed:
`sgcDashboardCharts_Tile_VCL`, `sgcDashboardGauges_Tile_VCL`,
`sgcDashboardGrid_Tile_VCL`, `sgcDashboardPivotGrid_Tile_VCL`,
`sgcDashboardMaps_Tile_VCL` (and the `_FMX` twins). The data source is in
`sgcDashboard_Data`. The live sources are in the separate sgcDashboardWS
package, which needs sgcWebSockets.

## Before you start, ask the developer

If your host offers a structured question tool, for example Claude Code's
`AskUserQuestion`, use it. Otherwise ask in chat before writing code:

1. **VCL or FireMonkey?** The classes are `TsgcVCL*` or `TsgcFMX*`. FireMonkey
   needs Delphi XE6 or later.
2. **Registered or Community build?** Community has no drag and resize, no
   `SaveLayout`, no cross-filtering, no runtime designer and no live sources.
   Code that uses them does not compile there.
3. **Where does the data come from?** Rows appended in code, a `TDataSet`
   snapshot, a sgcGrid or sgcPivotGrid table, or a live socket feed.
4. **Which tile contents?** Each built-in tile needs the licence of its
   product (sgcCharts, sgcGauges, sgcGrid, sgcPivotGrid, sgcMaps).
5. **Fixed layout or user editable?** A user editable layout needs names on
   every tile and a place to store the JSON.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcVCLDashboard` / `TsgcFMXDashboard` | The grid that places, moves, resizes and saves the tiles |
| `TsgcVCLDashboardTile` / `TsgcFMXDashboardTile` | A plain tile that hosts any control |
| `TsgcVCLKPICard` / `TsgcFMXKPICard` | Title, value, trend and sparkline card |
| `TsgcVCLDashboardChartTile`, `...GaugeTile`, `...GridTile`, `...PivotTile`, `...MapTile` | Built-in tiles bound to a data source |
| `TsgcDashboardDataSource` | Shared rows for the built-in tiles (class in `sgcDashboard_Data`) |
| `TsgcVCLDashboardDesignPanel` / `TsgcFMXDashboardDesignPanel` | Ready made runtime designer (Registered) |
| `TsgcVCLDashboardAI` / `TsgcFMXDashboardAI` | Routes a typed question to the tile it is about |
| `TsgcDashboardSource_WebSocket`, `_MQTT`, `_SSE` | Push a JSON value from a live connection into a KPI card |

## Quickstart, a KPI tile

```pascal
uses
  sgcUICore_Theme, sgcDashboard_KPI, sgcDashboard_VCL, sgcDashboard_KPI_VCL;

procedure TForm1.FormCreate(Sender: TObject);
var
  oTile: TsgcVCLDashboardTile;
begin
  // a 12 column grid that fills the form
  FDashboard := TsgcVCLDashboard.Create(Self);
  FDashboard.Parent := Self;
  FDashboard.Align := alClient;
  FDashboard.Columns := 12;
  FDashboard.RowHeight := 110;

  // a tile at column 0, row 0, 3 columns wide and 2 rows high
  oTile := TsgcVCLDashboardTile.Create(Self);
  oTile.Name := 'tileRevenue';
  oTile.Parent := FDashboard;
  oTile.Col := 0;
  oTile.Row := 0;
  oTile.ColSpan := 3;
  oTile.RowSpan := 2;
  oTile.ShowHeader := False; // the card draws its own title

  FRevenue := TsgcVCLKPICard.Create(Self);
  FRevenue.Parent := oTile;
  FRevenue.Align := alClient;
  FRevenue.Title := 'Revenue';
  FRevenue.Value := '12,480 USD';
  FRevenue.Trend := ktUp;
  FRevenue.TrendValue := '+4.2 %';
  FRevenue.FooterText := 'vs last week';
  FRevenue.AddValue(11200); // the sparkline
  FRevenue.AddValue(11900);
  FRevenue.AddValue(12480);

  // one property themes the dashboard, the tiles and the hosted controls
  FDashboard.Theme := utDark;
end;
```

A tile whose `Col` and `Row` stay at -1 is placed by auto-flow in the first
free slot. On FireMonkey the code is the same with `TsgcFMXDashboard`,
`TsgcFMXDashboardTile`, `TsgcFMXKPICard`, the unit names ending in `_FMX`, and
`Align := TAlignLayout.Client`.

## Tiles bound to one data source

One `TsgcDashboardDataSource` feeds any number of built-in tiles. A chart
groups its rows, a gauge aggregates a column, a grid lists them:

```pascal
uses
  sgcDashboard_Data, sgcDashboard_VCL, sgcCharts_TableLink,
  sgcDashboardCharts_Tile_VCL, sgcDashboardGauges_Tile_VCL;

procedure TForm1.CreateSalesTiles;
var
  oChart: TsgcVCLDashboardChartTile;
  oGauge: TsgcVCLDashboardGaugeTile;
begin
  FSales := TsgcDashboardDataSource.Create(Self);
  FSales.Name := 'dsSales';
  FSales.Columns.Add('Region');
  FSales.Columns.Add('Product');
  FSales.Columns.Add('Amount');
  FSales.BeginUpdate;
  try
    FSales.AppendRow(['West', 'Laptop', 1200]);
    FSales.AppendRow(['East', 'Laptop', 800]);
    FSales.AppendRow(['West', 'Phone', 450]);
  finally
    FSales.EndUpdate;
  end;

  // one category per Region, one series per value column
  oChart := TsgcVCLDashboardChartTile.Create(Self);
  oChart.Name := 'tileSalesByRegion';
  oChart.Title := 'Sales by region';
  oChart.ColSpan := 8;
  oChart.RowSpan := 3;
  oChart.Parent := FDashboard;
  oChart.DataSource := FSales;
  oChart.ArgumentColumn := 'Region';
  oChart.ValueColumns.Add('Amount');
  oChart.ChartKind := tlkBar;

  // the range first: a value bound before it is clamped
  oGauge := TsgcVCLDashboardGaugeTile.Create(Self);
  oGauge.Name := 'tileTotal';
  oGauge.Title := 'Total sales';
  oGauge.ColSpan := 4;
  oGauge.RowSpan := 3;
  oGauge.Parent := FDashboard;
  oGauge.Maximum := 5000;
  oGauge.DataSource := FSales;
  oGauge.GaugeKind := dgkRadial;
  oGauge.ValueColumn := 'Amount';
  oGauge.Aggregate := dagSum;
end;
```

New rows can arrive from any thread: `FSales.AppendRow([aRegion, aProduct,
aAmount]);` and the tiles refresh on the main thread. `LoadFromDataSet` copies
a `TDataSet` as a snapshot; call it again to refresh.

## Live values and saved layouts

A bridge source reads a number out of every JSON message and pushes it into a
card (Registered, sgcDashboardWS package):

```pascal
uses
  sgcWebSocket, sgcDashboard_KPI_VCL, sgcDashboardWS_Source_WebSocket;

procedure TForm2.ConnectFeed(aCard: TsgcVCLKPICard);
begin
  FClient := TsgcWebSocketClient.Create(Self);
  FClient.URL := 'wss://feed.example.com/prices';

  // every message looks like {"price": 101.25, "change": "+0.4 %"}
  FSource := TsgcDashboardSource_WebSocket.Create(Self);
  FSource.Client := FClient;
  FSource.Card := aCard;
  FSource.ValuePath := 'price';
  FSource.TrendValuePath := 'change';
  FSource.ValueFormat := '%.2f USD';

  FClient.Active := True;
end;
```

To let the user arrange the tiles, set `FDashboard.AllowDrag := True;` and
`FDashboard.AllowResize := True;`, then store the result with
`FDashboard.SaveLayoutToFile(vFile);` and restore it with
`FDashboard.LoadLayoutFromFile(vFile);` (Registered).

## Things that catch people out

- The Community build compiles without `SGC_DASHBOARD_PERSIST` and
  `SGC_DASHBOARD_ADVANCED`. `AllowDrag`, `AllowResize`, `SaveLayout*`,
  `LoadLayout*`, cross-filtering, `EditMode`, `AddTile`, `Undo` and the design
  panels do not exist there, and a .dfm saved with `AllowDrag` fails to load.
- A layout file names the tile kind. The bridge unit of that kind must be
  linked (in a `uses` clause) before `LoadLayout` runs, or the tile cannot be
  created again.
- Give every tile and data source a `Name`. The layout refers to them by name.
- Set `Maximum` of a gauge tile before you bind its data, or the first value
  is clamped to the old range.
- A KPI card fed by a bridge source updates its texts through `TThread.Queue`.
  A console application or service must call `CheckSynchronize`, and on
  Delphi 7 to 2009 an `OnValue` handler runs on the socket thread.
- `ValueFormat` uses the decimal separator of the application locale, while
  the JSON number is always read with a dot.
- The theme reaches a hosted control only through a published `Theme`,
  `Color` or similar property. Controls nested inside a panel of a tile keep
  their own colours.
- The FMX dashboard on Linux64 needs FMXLinux. Without it only the framework
  neutral units (layout engine, KPI model) build there.

## Routing

- **Find a component**: `reference/components-index.md` lists every component and its `unit`, grouped by module.
- **Uses clause**: add the component's `unit:` value (shown on its API page) to your `uses` clause. Nothing compiles without it.
- **API detail**: `reference/api/<Component>.md` has the Properties, Events and Methods, each in both Delphi and C++Builder form. Where the help documents a component, the page also opens with an `Overview` section (what it is and how to set it up) and ends with `Method details` (parameters, return value, remarks and examples for each documented method).
- **Option / enum / event types**: property and event types link to `reference/types/<TypeName>.md`, which documents the sub-properties of option classes, the values of enums, and the parameter list of event handlers.
- **Examples**: `examples/index.md` is the full demo catalog; `examples/<Component>.md` is a focused, real usage snippet.
- **Concepts**: `concepts/overview.md` (getting started + uses-clause rule).
- **Version history**: `reference/history.md` lists what changed in each sgcUI release.

Only public and published members are documented. Method bodies, private fields and protected members are intentionally not included.

