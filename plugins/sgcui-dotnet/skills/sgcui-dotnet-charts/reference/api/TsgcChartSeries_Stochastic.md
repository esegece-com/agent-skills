# TsgcChartSeries_Stochastic

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Stochastic (unit sgcCharts_Series_Financial)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string AxisX { get; set; }` | `string` |
| `string AxisY { get; set; }` | `string` |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) |
| `TsgcChart Chart { get; set; }` | `TsgcChart` |
| `uint Color { get; set; }` | `uint` |
| `uint DColor { get; set; }` | `uint` |
| `int DPeriod { get; set; }` | `int` |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` |
| `bool GuideLines { get; set; }` | `bool` |
| `int Index { get; set; }` | `int` |
| `int KPeriod { get; set; }` | `int` |
| `int KSmoothing { get; set; }` | `int` |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) |
| `double LineWidth { get; set; }` | `double` |
| `string Name { get; set; }` | `string` |
| `int OutputCount { get; }` | `int` |
| `double Overbought { get; set; }` | `double` |
| `double Oversold { get; set; }` | `double` |
| `int PointCount { get; }` | `int` |
| `bool ShowInLegend { get; set; }` | `bool` |
| `TsgcChartSeries Source { get; set; }` | [TsgcChartSeries](../types/TsgcChartSeries.md) |
| `string Title { get; set; }` | `string` |
| `bool Visible { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void AreaClick(TsgcChartHitInfo aHit)` | `void` |
| `void Changed()` | `void` |
| `void Dispose()` | `void` |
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
| `void Recalculate()` | `void` |
| `void Sync()` | `void` |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` |
| `double Values(int aLine, int aIndex)` | `double` |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) |
| `double XValues(int aIndex)` | `double` |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) |

