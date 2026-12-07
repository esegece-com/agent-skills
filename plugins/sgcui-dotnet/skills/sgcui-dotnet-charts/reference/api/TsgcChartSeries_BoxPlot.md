# TsgcChartSeries_BoxPlot

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_BoxPlot (unit sgcCharts_Series_Business)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Business

**TsgcChartSeries_BoxPlot** descends from TsgcChartSeries_XY and draws one box and whisker per X: a box from the first to the third quartile with a line at the median, whiskers down to the minimum and up to the maximum, an optional mean marker and the outliers as circles. Use it to compare the spread of several samples, for example the response times per server or the cycle times per shift. It is available in every edition, Community included.

### Data model

The boxes live in the **Buffer** of the series, with five extra columns. Y is the median, so the hit test, the tooltip and the keyboard navigation read the median. The extra columns are, in order:

| Column | Value |
| --- | --- |
| 0 | Min, the end of the lower whisker |
| 1 | Q1, the bottom of the box |
| 2 | Q3, the top of the box |
| 3 | Max, the end of the upper whisker |
| 4 | Mean, NaN when unknown |

Give the summary yourself with **AddBox**, or pass the raw sample to **AddValues** and let the series compute it. A data source fills the columns through **ExtraFields** (Delphi DataSet) or **ExtraMembers** (.NET Items) in the order `Min;Q1;Q3;Max`, plus an optional fifth `Mean` field, with Y as the median. A NaN Min or Max skips its whisker. The points are never decimated.

The outliers are kept in a list of the series as (X, value) pairs, not in the ring buffer. Only the outliers whose X lies inside the X range of the buffer are drawn, so the outliers of boxes dropped by a full ring buffer disappear with them.

### Quartiles and whiskers

**AddValues** calls **sgcChartQuartiles** (unit sgcCharts_Math), which skips NaN values and computes the quartiles by linear interpolation, the same as Excel `QUARTILE.INC`. With v the values sorted ascending and n their count, for p = 1, 2, 3: k = (p * (n - 1)) div 4, f = ((p * (n - 1)) mod 4) / 4, and Q = v[k] + (v[k + 1] - v[k]) * f (just v[k] when f is 0).

- `cbwTukey` (default): IQR = Q3 - Q1. The lower whisker ends at the smallest value not below Q1 - 1.5 * IQR, the upper one at the largest value not above Q3 + 1.5 * IQR. Every value outside the whiskers is added to the outliers.
- `cbwMinMax`: the whiskers end at the smallest and largest value, and there are no outliers.

**sgcChartQuartiles**(const aValues: array of Double; out aMin, aQ1, aMedian, aQ3, aMax: Double; aTukey: Boolean = False): Boolean returns False, with every output NaN, when no value is left. Call it directly to show the summary in a grid or a tooltip. In .NET it is the static method **sgcCharts_Math.sgcChartQuartiles**, taking a `double[]`.

### Example: Response times of three servers

```csharp
using esegece.sgcCharts;

static class BoxPlotSample
{
    public static void AddResponseTimes(TsgcChart aChart)
    {
        TsgcChartSeries_BoxPlot oBox = new TsgcChartSeries_BoxPlot();
        oBox.Chart = aChart;
        oBox.Title = "Response time (ms)";
        oBox.ShowMean = true;
        // raw samples: quartiles, whiskers and outliers are computed
        oBox.AddValues(0, 12, 15, 14, 18, 16, 13, 17, 15, 48);
        oBox.AddValues(1, 22, 25, 21, 27, 24, 26, 23, 25);
        // a summary computed elsewhere: Min, Q1, Median, Q3, Max, Mean
        oBox.AddBox(2, 9, 11, 13, 16, 20, 13.4);
    }
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AxisX { get; set; }` | `string` | |
| `string AxisY { get; set; }` | `string` | |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) | |
| `int BoxWidthPercent { get; set; }` | `int` | Width of a box as a percent of the slot of one X step (1 on a category axis). Default 60. |
| `TsgcChartBuffer Buffer { get; }` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | |
| `TsgcChartBufferMode BufferMode { get; set; }` | [TsgcChartBufferMode](../types/TsgcChartBufferMode.md) | |
| `int Capacity { get; set; }` | `int` | |
| `TsgcChart Chart { get; set; }` | `TsgcChart` | |
| `uint Color { get; set; }` | `uint` | |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | Default `dmNone`. |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` | |
| `int Index { get; set; }` | `int` | |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | |
| `string Name { get; set; }` | `string` | |
| `int OutlierCount { get; }` | `int` | Number of outliers in the list. |
| `bool ShowInLegend { get; set; }` | `bool` | |
| `bool ShowMean { get; set; }` | `bool` | Draws the mean as a filled diamond. Default False. A box with a NaN mean draws no diamond. |
| `bool ShowOutliers { get; set; }` | `bool` | Draws the outliers as circles. Default True. |
| `string Title { get; set; }` | `string` | |
| `bool Visible { get; set; }` | `bool` | |
| `TsgcChartBoxWhiskerMode WhiskerMode { get; set; }` | [TsgcChartBoxWhiskerMode](../types/TsgcChartBoxWhiskerMode.md) | `cbwTukey` (default) or `cbwMinMax`. Read by **AddValues** only; **AddBox** takes the whiskers as given. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddBox(double aX, double aMin, double aQ1, double aMedian, double aQ3, double aMax)` | `void` | Appends one box with an unknown (NaN) mean and calls **Changed**. |
| `void AddBox(double aX, double aMin, double aQ1, double aMedian, double aQ3, double aMax, double aMean)` | `void` | Appends one box with an unknown (NaN) mean and calls **Changed**. |
| `void AddValues(double aX, double[] aValues)` | `void` | Computes the five number summary of aValues with **sgcChartQuartiles** (Tukey whiskers when **WhiskerMode** is `cbwTukey`) and the mean, appends the box at aX, and adds the values outside the whiskers to the outliers. NaN values are skipped. In .NET the values are a `params double[]`. |
| `void AddXY(double aX, double aY)` | `void` | |
| `void AddY(double aY)` | `void` | |
| `void AreaClick(TsgcChartHitInfo aHit)` | `void` | |
| `void Changed()` | `void` | |
| `void Clear()` | `void` | Removes the boxes and the outliers. |
| `void ClearOutliers()` | `void` | Removes the outliers only. |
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
| `double OutlierX(int aIndex)` | `double` | X and value of outlier aIndex. In .NET they are the methods `OutlierX(aIndex)` and `OutlierY(aIndex)`. |
| `double OutlierY(int aIndex)` | `double` | X and value of outlier aIndex. In .NET they are the methods `OutlierX(aIndex)` and `OutlierY(aIndex)`. |
| `TsgcChartPlotMode PlotMode()` | [TsgcChartPlotMode](../types/TsgcChartPlotMode.md) | |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` | |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |

