# TsgcChartSeries_BoxPlot

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_BoxPlot (unit sgcCharts_Series_Business)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string AxisX { get; set; }` | `string` |
| `string AxisY { get; set; }` | `string` |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) |
| `int BoxWidthPercent { get; set; }` | `int` |
| `TsgcChartBuffer Buffer { get; }` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) |
| `TsgcChartBufferMode BufferMode { get; set; }` | [TsgcChartBufferMode](../types/TsgcChartBufferMode.md) |
| `int Capacity { get; set; }` | `int` |
| `TsgcChart Chart { get; set; }` | `TsgcChart` |
| `uint Color { get; set; }` | `uint` |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) |
| `int Index { get; set; }` | `int` |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) |
| `string Name { get; set; }` | `string` |
| `int OutlierCount { get; }` | `int` |
| `bool ShowInLegend { get; set; }` | `bool` |
| `bool ShowMean { get; set; }` | `bool` |
| `bool ShowOutliers { get; set; }` | `bool` |
| `string Title { get; set; }` | `string` |
| `bool Visible { get; set; }` | `bool` |
| `TsgcChartBoxWhiskerMode WhiskerMode { get; set; }` | [TsgcChartBoxWhiskerMode](../types/TsgcChartBoxWhiskerMode.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddBox(double aX, double aMin, double aQ1, double aMedian, double aQ3, double aMax)` | `void` |
| `void AddBox(double aX, double aMin, double aQ1, double aMedian, double aQ3, double aMax, double aMean)` | `void` |
| `void AddValues(double aX, double[] aValues)` | `void` |
| `void AddXY(double aX, double aY)` | `void` |
| `void AddY(double aY)` | `void` |
| `void AreaClick(TsgcChartHitInfo aHit)` | `void` |
| `void Changed()` | `void` |
| `void Clear()` | `void` |
| `void ClearOutliers()` | `void` |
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
| `double OutlierX(int aIndex)` | `double` |
| `double OutlierY(int aIndex)` | `double` |
| `TsgcChartPlotMode PlotMode()` | [TsgcChartPlotMode](../types/TsgcChartPlotMode.md) |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) |

