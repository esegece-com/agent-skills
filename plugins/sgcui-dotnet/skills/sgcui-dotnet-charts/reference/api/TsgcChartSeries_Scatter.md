# TsgcChartSeries_Scatter

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Scatter (unit sgcCharts_Series)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series

**TsgcChartSeries_Scatter** descends from **TsgcChartSeries_XY** (see TsgcChartSeries_XY for **Buffer**, **AddXY**, **AddY**, **Clear**, **Capacity** and **BufferMode**) and draws its points as markers only, with no connecting line.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AxisX { get; set; }` | `string` | |
| `string AxisY { get; set; }` | `string` | |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) | |
| `TsgcChartBuffer Buffer { get; }` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | |
| `TsgcChartBufferMode BufferMode { get; set; }` | [TsgcChartBufferMode](../types/TsgcChartBufferMode.md) | |
| `int Capacity { get; set; }` | `int` | |
| `TsgcChart Chart { get; set; }` | `TsgcChart` | |
| `uint Color { get; set; }` | `uint` | |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | Default `dmNone` for a scatter series, unlike the `dmMinMax` default on the base TsgcChartSeries: a scatter plot has no line to keep visually exact, so every point is kept. See Decimation. |
| `TsgcChartErrorBars ErrorBars { get; set; }` | [TsgcChartErrorBars](../types/TsgcChartErrorBars.md) | Hidden by default. A vertical error bar with end caps on every point: fixed, percent, standard deviation or custom values. See Error Bars. |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` | |
| `int Index { get; set; }` | `int` | |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | |
| `TsgcChartSeriesMarkers Markers { get; set; }` | [TsgcChartSeriesMarkers](../types/TsgcChartSeriesMarkers.md) | Visible by default (unlike the line series' Markers). See TsgcChartSeriesMarkers for **Shape** and **Size**; setting **Visible** to False hides the points. |
| `string Name { get; set; }` | `string` | |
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

