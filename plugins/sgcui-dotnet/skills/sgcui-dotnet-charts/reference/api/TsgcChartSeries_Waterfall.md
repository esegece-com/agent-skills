# TsgcChartSeries_Waterfall

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Waterfall (unit sgcCharts_Series_Business)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Business

**TsgcChartSeries_Waterfall** descends from TsgcChartSeries_XY and shows how a starting value is built up by positive and negative steps: each step is a floating bar from the running total before it to the running total after it, and subtotal and total bars rise from zero to the running total. Use it for a profit bridge, a cash flow or a budget variance. It is available in every edition, Community included.

### Data model

The bars live in the **Buffer** of the series, with one extra column. Y is the change (delta) of a step and extra column 0 is the kind of the bar: 0 a step, 1 a subtotal, 2 a total (**TsgcChartWaterfallKind** `cwkStep`, `cwkSubtotal`, `cwkTotal`). A data source fills the kind through **ExtraFields** (Delphi DataSet) or **ExtraMembers** (.NET Items); a NaN kind is a step. The points are never decimated.

The running totals are computed over the points in buffer order, starting at 0 from the oldest point kept:

- A step goes from the current total to the total plus its delta, which becomes the new total. A NaN delta adds 0.
- A subtotal or a total goes from 0 to the current total and leaves the total unchanged. Subtotals do not reset the total, so the two kinds draw the same bar and differ only in meaning.

The automatic range of the value axis covers the start and the end of every bar, and always includes 0. **AddStep**, **AddSubtotal** and **AddTotal** set X to the X of the newest point plus 1 (0 for an empty buffer), so the bars fit a category axis whose labels name the steps.

### Example: Profit bridge

```csharp
using esegece.sgcCharts;

static class WaterfallSample
{
    public static void AddProfitBridge(TsgcChart aChart)
    {
        TsgcChartSeries_Waterfall oFall = new TsgcChartSeries_Waterfall();
        oFall.Chart = aChart;
        oFall.Title = "Profit";
        oFall.AddStep(420);   // revenue
        oFall.AddStep(-180);  // cost of sales
        oFall.AddSubtotal();  // gross profit = 240
        oFall.AddStep(-95);   // operating expenses
        oFall.AddStep(15);    // other income
        oFall.AddTotal();     // net profit = 160
    }
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AxisX { get; set; }` | `string` | |
| `string AxisY { get; set; }` | `string` | |
| `int BarWidthPercent { get; set; }` | `int` | Width of a bar as a percent of the slot of one X step. Default 70. |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) | |
| `TsgcChartBuffer Buffer { get; }` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | |
| `TsgcChartBufferMode BufferMode { get; set; }` | [TsgcChartBufferMode](../types/TsgcChartBufferMode.md) | |
| `int Capacity { get; set; }` | `int` | |
| `TsgcChart Chart { get; set; }` | `TsgcChart` | |
| `uint Color { get; set; }` | `uint` | |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | Default `dmNone`. |
| `uint DownColor { get; set; }` | `uint` | Colour of a step that decreases the total. Default 0, the down colour of the candlestick series. |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` | |
| `int Index { get; set; }` | `int` | |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | |
| `string Name { get; set; }` | `string` | |
| `bool ShowConnectors { get; set; }` | `bool` | Draws a thin line, in the series colour at half opacity, from the end of each bar to the next bar. Default True. |
| `bool ShowInLegend { get; set; }` | `bool` | |
| `string Title { get; set; }` | `string` | |
| `uint TotalColor { get; set; }` | `uint` | Colour of the subtotal and total bars. Default 0, the colour of the series. |
| `uint UpColor { get; set; }` | `uint` | Colour of a step that increases the total. Default 0, the up colour of the candlestick series. |
| `bool Visible { get; set; }` | `bool` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddStep(double aY)` | `void` | Appends a step of delta aY. |
| `void AddSubtotal()` | `void` | Appends a subtotal bar showing the running total. |
| `void AddTotal()` | `void` | Appends a total bar showing the running total. |
| `void AddXY(double aX, double aY)` | `void` | |
| `void AddY(double aY)` | `void` | |
| `void AreaClick(TsgcChartHitInfo aHit)` | `void` | |
| `void Changed()` | `void` | |
| `void Clear()` | `void` | |
| `void Dispose()` | `void` | |
| `uint DownColorValue()` | `uint` | The colours actually drawn, with the automatic colour resolved when the property is 0. |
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
| `TsgcChartWaterfallKind PointKind(int aIndex)` | [TsgcChartWaterfallKind](../types/TsgcChartWaterfallKind.md) | The kind of point aIndex of **Buffer**. |
| `double RunningTotal(int aIndex)` | `double` | The running total after point aIndex of **Buffer**. |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` | |
| `uint TotalColorValue()` | `uint` | The colours actually drawn, with the automatic colour resolved when the property is 0. |
| `uint UpColorValue()` | `uint` | The colours actually drawn, with the automatic colour resolved when the property is 0. |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |

