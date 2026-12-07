# TsgcChartSeries_Bubble

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Bubble (unit sgcCharts_Series_Business)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Business

**TsgcChartSeries_Bubble** descends from TsgcChartSeries_XY and draws one bubble per point: X and Y place the bubble and a third value, the size, sets its diameter. Use it to compare three measures at once, for example revenue, margin and headcount per product. It is available in every edition, Community included.

### Data model

The points live in the **Buffer** of the series, with one extra column: Y is the value and extra column 0 is the size. Add points with **AddBubble**, or load them from a data source whose **ExtraFields** (Delphi DataSet) or **ExtraMembers** (.NET Items) names the size field. A point added with **AddXY** has a NaN size and no bubble. The hit test, the tooltip and the keyboard navigation read the Y column. The points are never decimated, so the size column stays aligned with X and Y.

The diameters are scaled between **MinBubbleSize** and **MaxBubbleSize** over the smallest and largest size of the series. With f = (Size - SizeMin) / (SizeMax - SizeMin):

- `cbsArea` (default): diameter = Sqrt(Min² + (Max² - Min²) * f). The area grows linearly with the size, which is how readers compare bubbles.
- `cbsDiameter`: diameter = Min + (Max - Min) * f.

When every size is equal, every bubble gets **MaxBubbleSize**. A NaN or negative size draws no bubble.

### Example: Products by revenue, margin and headcount

```csharp
using esegece.sgcCharts;

static class BubbleSample
{
    public static void AddProducts(TsgcChart aChart)
    {
        TsgcChartSeries_Bubble oBubble = new TsgcChartSeries_Bubble();
        oBubble.Chart = aChart;
        oBubble.Title = "Products";
        oBubble.MaxBubbleSize = 60;
        // X = revenue, Y = margin %, size = headcount
        oBubble.AddBubble(120, 18, 12);
        oBubble.AddBubble(340, 24, 40);
        oBubble.AddBubble(80, 31, 6);
        oBubble.AddBubble(260, 12, 25);
    }
}
```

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
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | Default `dmNone`. |
| `double FillOpacity { get; set; }` | `double` | Opacity of the bubble fill, 0 to 1. Default 0.6, so overlapping bubbles stay visible. |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` | |
| `int Index { get; set; }` | `int` | |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | |
| `TsgcChartSeriesMarkers Markers { get; set; }` | [TsgcChartSeriesMarkers](../types/TsgcChartSeriesMarkers.md) | **Shape** sets the bubble shape (default `cmsCircle`). **Size** is not used, since the data gives the size. **Visible** False hides the bubbles. See TsgcChartSeriesMarkers. |
| `int MaxBubbleSize { get; set; }` | `int` | Diameter of the largest bubble in device pixels at scale 1. Default 40. |
| `int MinBubbleSize { get; set; }` | `int` | Diameter of the smallest bubble in device pixels at scale 1. Default 4. |
| `string Name { get; set; }` | `string` | |
| `bool ShowInLegend { get; set; }` | `bool` | |
| `TsgcChartBubbleSizeMode SizeMode { get; set; }` | [TsgcChartBubbleSizeMode](../types/TsgcChartBubbleSizeMode.md) | `cbsArea` (default) or `cbsDiameter`, see above. |
| `string Title { get; set; }` | `string` | |
| `bool Visible { get; set; }` | `bool` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddBubble(double aX, double aY, double aSize)` | `void` | Appends one bubble and calls **Changed**. |
| `void AddXY(double aX, double aY)` | `void` | |
| `void AddY(double aY)` | `void` | |
| `void AreaClick(TsgcChartHitInfo aHit)` | `void` | |
| `double BubbleDiameter(double aSize, double aSizeMin, double aSizeMax, double aScale)` | `double` | The diameter in device pixels of a bubble of aSize when the sizes of the series go from aSizeMin to aSizeMax, at scale aScale. NaN for a NaN or negative size. |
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

