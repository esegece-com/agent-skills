# TsgcChartSeries_Tornado

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Tornado (unit sgcCharts_Series_Tornado)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Tornado

**TsgcChartSeries_Tornado** draws back to back horizontal bars, one row per category. The categories are on the vertical axis (the Y axis of the series; set its **AxisType** to `catCategory` to show the category texts) and the values on the horizontal one (the X axis of the series), see Axes. Every pair holds a **Category**, a **Left** and a **Right** value, and **Baseline** chooses one of two styles:

- **Baseline** 0: a population pyramid. The left bar runs from 0 to minus **Left** (drawn to the left of 0), the right bar from 0 to plus **Right**. A **LabelFormat** with a negative section on the value axis (`0;0`, `#,##0.##;#,##0.##`) shows absolute values on both sides.
- Any other **Baseline**: a sensitivity tornado. **Left** and **Right** are the low and the high outcome, and both bars run from **Baseline** to their value.

Without **SortBySpan** the first pair is the bottom row; with **SortBySpan** the pair with the largest span (the extent of its two bars) is the top row, and equal spans keep their order. **CenterGap** leaves pixels free around the baseline: every bar starts at the edge of the gap and ends at the pixel of its value, so the bar ends still read against the axis, and a bar whose value falls inside the gap is not drawn. A category text that fits in the gap is drawn centred in it.

### Live data, hit test and legend

Every render copies the pairs under the series lock and draws from that copy, so **AddPair**, **SetPair** and **ClearPairs** can be called from any thread. Direct edits of **Pairs** (the collection editor, streaming, `Pairs[i].Left :=`) are meant for the main thread. A hit returns one bar: **Index** is the pair index, **SubIndex** 0 for the left bar and 1 for the right bar, **XValue** the value of that side, **YValue** the row on the category axis and **Text** the category. The tooltip is `category: left / right` with **ValueFormat**. The legend shows two entries, **LeftTitle** and **RightTitle**.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AxisX { get; set; }` | `string` | |
| `string AxisY { get; set; }` | `string` | |
| `int BarWidthPercent { get; set; }` | `int` | Share of the row covered by the bars, 1 to 100. Default 70. |
| `double Baseline { get; set; }` | `double` | 0 (default) is a population pyramid, any other value a sensitivity tornado around this value. |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) | |
| `int CenterGap { get; set; }` | `int` | Device pixels at scale 1 free around the baseline. Default 0. |
| `TsgcChart Chart { get; set; }` | `TsgcChart` | |
| `uint Color { get; set; }` | `uint` | |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | |
| `int DrawnCount { get; }` | `int` | Rows of the last render. |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` | |
| `int Index { get; set; }` | `int` | |
| `TsgcUITextStyle LabelStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | Font of the category texts in the gap and of the side titles; **Color** 0 is the theme text colour. |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | |
| `uint LeftColor { get; set; }` | `uint` | 0 (default) is the series colour. |
| `string LeftTitle { get; set; }` | `string` | Legend entries of the left and of the right bars, and their titles over each side; an empty **LeftTitle** uses **LegendText**. |
| `string Name { get; set; }` | `string` | |
| `TsgcChartTornadoPairs Pairs { get; set; }` | [TsgcChartTornadoPairs](../types/TsgcChartTornadoPairs.md) | The rows, one **TsgcChartTornadoPair** each, with **Category** (string), **Left** and **Right** (Double). |
| `uint RightColor { get; set; }` | `uint` | 0 (default) is the chart palette colour after the one of the series. |
| `string RightTitle { get; set; }` | `string` | Legend entries of the left and of the right bars, and their titles over each side; an empty **LeftTitle** uses **LegendText**. |
| `bool ShowInLegend { get; set; }` | `bool` | |
| `bool ShowSideTitles { get; set; }` | `bool` | Default False. True draws **LeftTitle** and **RightTitle** at the top of the plot, centred over each side. |
| `bool SortBySpan { get; set; }` | `bool` | Default False. True puts the largest span on the top row. |
| `string Title { get; set; }` | `string` | |
| `string ValueFormat { get; set; }` | `string` | FormatFloat mask of the tooltip values; empty (default) shows up to 2 decimals. |
| `bool Visible { get; set; }` | `bool` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `int AddPair(string aCategory, double aLeft, double aRight)` | `int` | Appends a pair and returns its index. Thread safe. |
| `void AreaClick(TsgcChartHitInfo aHit)` | `void` | |
| `bool BarRect(int aRow, int aSide, TsgcUIRect aPlot, double aScale, out TsgcUIRect aRect)` | `bool` | Device pixel rectangle of the bar of row **aRow** (0 is the bottom row) and side **aSide** (0 left, 1 right) in a plot rectangle, from the last render and the current axes; False when the bar is not drawn. |
| `void Changed()` | `void` | |
| `void ClearPairs()` | `void` | Removes every pair. Thread safe. |
| `void Dispose()` | `void` | |
| `void Draw(TsgcUICanvas aCanvas, TsgcChartAxis aXAxis, TsgcChartAxis aYAxis, TsgcUIRect aPlot, double aScale)` | `void` | |
| `void DrawArea(TsgcUICanvas aCanvas, TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double aScale)` | `void` | |
| `void DrawLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIRect aRect, TsgcUIFontStyle aFont, double aScale)` | `void` | |
| `void DrawLegendSymbol(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | `void` | |
| `uint EffectiveColor()` | `uint` | |
| `uint EffectiveLeftColor()` | `uint` | The colours the bars are drawn with. |
| `uint EffectiveRightColor()` | `uint` | |
| `bool GetDataCategories(TsgcChartAxis aAxis, TsgcChartStrings aList)` | `bool` | |
| `bool GetDataRange(ref double aXMin, ref double aXMax, ref double aYMin, ref double aYMax)` | `bool` | |
| `void GetPlotMargin(out double aXLow, out double aXHigh, out double aYLow, out double aYHigh)` | `void` | |
| `bool HitTestArea(TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` | |
| `bool HitTestPoint(TsgcUIRect aPlot, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` | |
| `int LegendItemCount()` | `int` | |
| `string LegendText()` | `string` | |
| `void MeasureLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIFontStyle aFont, double aScale, out double aWidth, out double aHeight)` | `void` | |
| `int PairCount()` | `int` | Number of pairs. Thread safe. |
| `TsgcChartPlotMode PlotMode()` | [TsgcChartPlotMode](../types/TsgcChartPlotMode.md) | |
| `int RowPair(int Index)` | `int` | The pair index shown in row **Index** (0 is the bottom row) of the last render. |
| `void SetPair(int aIndex, double aLeft, double aRight)` | `void` | New values of a pair, ignored when **aIndex** is out of range. Thread safe. |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` | |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |

