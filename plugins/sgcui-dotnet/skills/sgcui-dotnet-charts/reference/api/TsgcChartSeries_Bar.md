# TsgcChartSeries_Bar

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Bar (unit sgcCharts_Series)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series

**TsgcChartSeries_Bar** descends from **TsgcChartSeries_XY** (see TsgcChartSeries_XY for **Buffer**, **AddXY**, **AddY**, **Clear**, **Capacity** and **BufferMode**) and draws one bar per point.

### Grouping and stacking

With **cbgGrouped**, the visible bar series that share the same axes, orientation and grouping are placed side by side inside each X slot. With **cbgStacked**, those series are piled instead, in series order: positive values are stacked on the positive side and negative values on the negative side, so a series with a negative value at a given X does not push the positive stack up. **cbgNone** draws every bar series on its own, overlapping the others at the same X.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AxisX { get; set; }` | `string` | |
| `string AxisY { get; set; }` | `string` | |
| `int BarWidthPercent { get; set; }` | `int` | Share of the X slot covered by the bar, or by the bar group, 1..100. Default 70. |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) | |
| `TsgcChartBuffer Buffer { get; }` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | |
| `TsgcChartBufferMode BufferMode { get; set; }` | [TsgcChartBufferMode](../types/TsgcChartBufferMode.md) | |
| `int Capacity { get; set; }` | `int` | |
| `TsgcChart Chart { get; set; }` | `TsgcChart` | |
| `uint Color { get; set; }` | `uint` | |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | Default `dmNone` for a bar series, unlike the `dmMinMax` default on the base TsgcChartSeries: bars are meant to be shown one per pixel column or wider, not decimated away. See Decimation. |
| `TsgcChartErrorBars ErrorBars { get; set; }` | [TsgcChartErrorBars](../types/TsgcChartErrorBars.md) | Hidden by default. An error bar with end caps on every bar, drawn from the top of the stack on a stacked bar: fixed, percent, standard deviation or custom values. See Error Bars. |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` | |
| `TsgcChartBarGrouping Grouping { get; set; }` | [TsgcChartBarGrouping](../types/TsgcChartBarGrouping.md) | `cbgNone` (default), `cbgGrouped` or `cbgStacked`. See below. |
| `int Index { get; set; }` | `int` | |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | |
| `string Name { get; set; }` | `string` | |
| `TsgcChartBarOrientation Orientation { get; set; }` | [TsgcChartBarOrientation](../types/TsgcChartBarOrientation.md) | `cboVertical` (default) or `cboHorizontal`. A horizontal bar series maps its X (position) to the vertical axis and its Y (value) to the horizontal axis, so the bars grow sideways instead of upward. |
| `bool ShowInLegend { get; set; }` | `bool` | |
| `string Title { get; set; }` | `string` | |
| `bool Visible { get; set; }` | `bool` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddXY(double aX, double aY)` | `void` | |
| `void AddY(double aY)` | `void` | |
| `void AreaClick(TsgcChartHitInfo aHit)` | `void` | |
| `void Changed()` | `void` | |
| `void Clear()` | `void` | |
| `void Dispose()` | `void` | |
| `void Draw(TsgcUICanvas aCanvas, TsgcChartAxis aXAxis, TsgcChartAxis aYAxis, TsgcUIRect aPlot, double aScale)` | `void` | |
| `void DrawArea(TsgcUICanvas aCanvas, TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double aScale)` | `void` | |
| `void DrawLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIRect aRect, TsgcUIFontStyle aFont, double aScale)` | `void` | |
| `void DrawLegendSymbol(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | `void` | |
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
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` | |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |

