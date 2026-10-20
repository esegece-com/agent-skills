# TsgcChartSeries_Waterfall

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Waterfall (unit sgcCharts_Series_Business)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string AxisX { get; set; }` | `string` |
| `string AxisY { get; set; }` | `string` |
| `int BarWidthPercent { get; set; }` | `int` |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) |
| `TsgcChartBuffer Buffer { get; }` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) |
| `TsgcChartBufferMode BufferMode { get; set; }` | [TsgcChartBufferMode](../types/TsgcChartBufferMode.md) |
| `int Capacity { get; set; }` | `int` |
| `TsgcChart Chart { get; set; }` | `TsgcChart` |
| `uint Color { get; set; }` | `uint` |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) |
| `uint DownColor { get; set; }` | `uint` |
| `int Index { get; set; }` | `int` |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) |
| `string Name { get; set; }` | `string` |
| `bool ShowConnectors { get; set; }` | `bool` |
| `bool ShowInLegend { get; set; }` | `bool` |
| `string Title { get; set; }` | `string` |
| `uint TotalColor { get; set; }` | `uint` |
| `uint UpColor { get; set; }` | `uint` |
| `bool Visible { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddStep(double aY)` | `void` |
| `void AddSubtotal()` | `void` |
| `void AddTotal()` | `void` |
| `void AddXY(double aX, double aY)` | `void` |
| `void AddY(double aY)` | `void` |
| `void AreaClick(TsgcChartHitInfo aHit)` | `void` |
| `void Changed()` | `void` |
| `void Clear()` | `void` |
| `void Dispose()` | `void` |
| `uint DownColorValue()` | `uint` |
| `void Draw(TsgcUICanvas aCanvas, TsgcChartAxis aXAxis, TsgcChartAxis aYAxis, TsgcUIRect aPlot, double aScale)` | `void` |
| `void DrawArea(TsgcUICanvas aCanvas, TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double aScale)` | `void` |
| `void DrawLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIRect aRect, TsgcUIFontStyle aFont, double aScale)` | `void` |
| `void DrawLegendSymbol(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | `void` |
| `uint EffectiveColor()` | `uint` |
| `bool GetDataCategories(TsgcChartAxis aAxis, TsgcChartStrings aList)` | `bool` |
| `bool GetDataRange(ref double aXMin, ref double aXMax, ref double aYMin, ref double aYMax)` | `bool` |
| `void GetPlotMargin(out double aXLow, out double aXHigh, out double aYLow, out double aYHigh)` | `void` |
| `bool HitTestArea(TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` |
| `bool HitTestPoint(TsgcUIRect aPlot, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` |
| `int LegendItemCount()` | `int` |
| `string LegendText()` | `string` |
| `void MeasureLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIFontStyle aFont, double aScale, out double aWidth, out double aHeight)` | `void` |
| `TsgcChartPlotMode PlotMode()` | [TsgcChartPlotMode](../types/TsgcChartPlotMode.md) |
| `TsgcChartWaterfallKind PointKind(int aIndex)` | [TsgcChartWaterfallKind](../types/TsgcChartWaterfallKind.md) |
| `double RunningTotal(int aIndex)` | `double` |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` |
| `uint TotalColorValue()` | `uint` |
| `uint UpColorValue()` | `uint` |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) |

