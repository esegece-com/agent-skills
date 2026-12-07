# TsgcChartSeries_Volume

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Volume (unit sgcCharts_Series_Financial)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Financial

**Registered and Trial editions only** (excluded from the Community edition; see Editions).

**TsgcChartSeries_Volume** draws the volume bars of an OHLC **Source**, coloured by whether that bar closed up or down. It descends directly from TsgcChartSeries_Indicator (not from TsgcChartSeries_Oscillator): volume has no fixed ceiling, so it keeps a floating Y range with its baseline pinned at zero instead of a 0..100 scale. It computes two outputs per bar, 0 is the volume and 1 is the direction (1 for close >= open, 0 otherwise), but only output 0 counts towards the Y extents, so the direction flag never stretches the axis. Like RSI, Stochastic, MACD and ATR it is normally placed in its own pane below the price, since its scale does not match price. See Synchronizing with the source for how it keeps its outputs in line with **Source**, the same rules apply here.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AxisX { get; set; }` | `string` | |
| `string AxisY { get; set; }` | `string` | |
| `int BarWidthPercent { get; set; }` | `int` | Share of the X slot covered by a bar, 1 to 100. Default 70. |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) | |
| `TsgcChart Chart { get; set; }` | `TsgcChart` | |
| `uint Color { get; set; }` | `uint` | |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | |
| `uint DownColor { get; set; }` | `uint` | Colour of a bar whose close is below its open. Defaults to the chart's down colour with reduced opacity. |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` | |
| `int Index { get; set; }` | `int` | |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | |
| `double LineWidth { get; set; }` | `double` | |
| `string Name { get; set; }` | `string` | |
| `int OutputCount { get; }` | `int` | |
| `int PointCount { get; }` | `int` | |
| `bool ShowInLegend { get; set; }` | `bool` | |
| `TsgcChartSeries Source { get; set; }` | [TsgcChartSeries](../types/TsgcChartSeries.md) | |
| `string Title { get; set; }` | `string` | |
| `uint UpColor { get; set; }` | `uint` | Colour of a bar whose close is greater than or equal to its open. Defaults to the chart's up colour with reduced opacity. |
| `bool Visible { get; set; }` | `bool` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AreaClick(TsgcChartHitInfo aHit)` | `void` | |
| `void Changed()` | `void` | |
| `void Dispose()` | `void` | |
| `void Draw(TsgcUICanvas aCanvas, TsgcChartAxis aXAxis, TsgcChartAxis aYAxis, TsgcUIRect aPlot, double aScale)` | `void` | Overridden to paint volume bars, up bars in **UpColor** and down bars in **DownColor**, instead of the line TsgcChartSeries_Indicator draws by default. |
| `void DrawArea(TsgcUICanvas aCanvas, TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double aScale)` | `void` | |
| `void DrawLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIRect aRect, TsgcUIFontStyle aFont, double aScale)` | `void` | |
| `void DrawLegendSymbol(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | `void` | Overridden to match the bar legend symbol instead of the line symbol. |
| `uint EffectiveColor()` | `uint` | |
| `bool GetDataCategories(TsgcChartAxis aAxis, TsgcChartStrings aList)` | `bool` | |
| `bool GetDataRange(ref double aXMin, ref double aXMax, ref double aYMin, ref double aYMax)` | `bool` | |
| `void GetPlotMargin(out double aXLow, out double aXHigh, out double aYLow, out double aYHigh)` | `void` | |
| `bool HitTestArea(TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` | |
| `bool HitTestPoint(TsgcUIRect aPlot, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` | |
| `int LegendItemCount()` | `int` | |
| `string LegendText()` | `string` | |
| `void MeasureLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIFontStyle aFont, double aScale, out double aWidth, out double aHeight)` | `void` | |
| `TsgcChartPlotMode PlotMode()` | [TsgcChartPlotMode](../types/TsgcChartPlotMode.md) | |
| `void Recalculate()` | `void` | |
| `void Sync()` | `void` | |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` | |
| `double Values(int aLine, int aIndex)` | `double` | |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |
| `double XValues(int aIndex)` | `double` | |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |

