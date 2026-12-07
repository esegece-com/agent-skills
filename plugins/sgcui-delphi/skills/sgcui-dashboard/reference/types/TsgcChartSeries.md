# TsgcChartSeries

kind: class
unit: sgcCharts_Chart

## Properties

| Delphi | Type |
| --- | --- |
| `FormatSettings: TFormatSettings (read-only)` | `TFormatSettings` |
| `DataSourceCount: Integer (read-only)` | `Integer` |
| `DataSources[Index: Integer]: TComponent (read-only)` | `TComponent` |
| `Index: Integer` | `Integer` |
| `Chart: TsgcChart` | [TsgcChart](./TsgcChart.md) |
| `Title: string` | `string` |
| `Color: TsgcUIColor` | `TsgcUIColor` |
| `Visible: Boolean` | `Boolean` |
| `ShowInLegend: Boolean` | `Boolean` |
| `AxisX: string` | `string` |
| `AxisY: string` | `string` |
| `Decimation: TsgcChartDecimation` | [TsgcChartDecimation](./TsgcChartDecimation.md) |
| `LastValueMarker: TsgcChartLastValueMarker` | [TsgcChartLastValueMarker](./TsgcChartLastValueMarker.md) |
| `BidAskBand: TsgcChartBidAskBand` | [TsgcChartBidAskBand](./TsgcChartBidAskBand.md) |

## Methods

```pascal
procedure RegisterDataSource(aSource: TComponent);
procedure UnregisterDataSource(aSource: TComponent);
procedure Changed;
function EffectiveColor: TsgcUIColor;
function XAxis: TsgcChartAxis;
function YAxis: TsgcChartAxis;
function GetDataRange(var aXMin, aXMax, aYMin, aYMax: Double): Boolean;
procedure GetPlotMargin(out aXLow, aXHigh, aYLow, aYHigh: Double);
procedure Draw(aCanvas: TsgcUICanvas; aXAxis, aYAxis: TsgcChartAxis; const aPlot: TsgcUIRect; aScale: Double);
procedure DrawLegendSymbol(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aScale: Double);
function LegendText: string;
function PlotMode: TsgcChartPlotMode;
procedure DrawArea(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; const aSeries: TsgcChartSeriesArray; aCount: Integer; aScale: Double);
function HitTestArea(const aRect: TsgcUIRect; const aSeries: TsgcChartSeriesArray; aCount: Integer; X, Y: Double; var aHit: TsgcChartHitInfo): Boolean;
function HitTestPoint(const aPlot: TsgcUIRect; X, Y: Double; var aHit: TsgcChartHitInfo): Boolean;
function TooltipText(const aHit: TsgcChartHitInfo): string;
procedure AreaClick(const aHit: TsgcChartHitInfo);
function LegendItemCount: Integer;
procedure MeasureLegendItem(aCanvas: TsgcUICanvas; aItem: Integer; const aFont: TsgcUIFontStyle; aScale: Double; out aWidth, aHeight: Double);
procedure DrawLegendItem(aCanvas: TsgcUICanvas; aItem: Integer; const aRect: TsgcUIRect; const aFont: TsgcUIFontStyle; aScale: Double);
function GetDataCategories(aAxis: TsgcChartAxis; aList: TStrings): Boolean;
```

