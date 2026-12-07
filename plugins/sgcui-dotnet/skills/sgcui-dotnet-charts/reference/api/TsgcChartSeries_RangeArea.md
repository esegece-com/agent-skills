# TsgcChartSeries_RangeArea

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_RangeArea (unit sgcCharts_Series_Business)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Business

**TsgcChartSeries_RangeArea** descends from TsgcChartSeries_Line and fills the band between a low and a high value at each X. Use it for a min/max envelope, a forecast confidence band, a tolerance corridor or a daily temperature range, often with a line series drawn on top. It is available in every edition, Community included.

### Data model

The points live in the **Buffer** of the series, with one extra column: Y is the high value and extra column 0 is the low value. Add points with **AddRange**, or load them from a data source whose **ExtraFields** (Delphi DataSet) or **ExtraMembers** (.NET Items) names the low field, with Y as the high field. The hit test, the tooltip and the keyboard navigation read the high value. A NaN low is drawn at the high value. The points are never decimated, so the low column stays aligned with X and Y.

The series paints, in this order: the fill (the high path from the first to the last point, joined to the low path walked backwards, in the series colour at **FillOpacity**), the high line, the low line, and the markers of the high and then of the low values. The automatic range of the value axis covers both the low and the high values.

### Example: A forecast with its confidence band

```csharp
using esegece.sgcCharts;

static class RangeAreaSample
{
    public static void AddForecast(TsgcChart aChart)
    {
        TsgcChartSeries_RangeArea oBand = new TsgcChartSeries_RangeArea();
        oBand.Chart = aChart;
        oBand.Title = "90% interval";
        oBand.Smooth = true;
        oBand.LineWidth = 0;

        TsgcChartSeries_Line oLine = new TsgcChartSeries_Line();
        oLine.Chart = aChart;
        oLine.Title = "Forecast";
        oLine.Smooth = true;

        for (int i = 0; i < 12; i++)
        {
            double vValue = 100 + i * 5;
            // the band widens with the horizon
            oBand.AddRange(i, vValue - 2 - i * 1.5, vValue + 2 + i * 1.5);
            oLine.AddXY(i, vValue);
        }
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
| `TsgcChartDashStyle Dash { get; set; }` | [TsgcChartDashStyle](../types/TsgcChartDashStyle.md) | Inherited. Width and dash pattern of the high and low lines. Set **LineWidth** to 0 to show the fill only. |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | Default `dmNone`. |
| `TsgcChartErrorBars ErrorBars { get; set; }` | [TsgcChartErrorBars](../types/TsgcChartErrorBars.md) | |
| `double FillOpacity { get; set; }` | `double` | Opacity of the band fill, 0 to 1. Default 0.35. |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` | |
| `int Index { get; set; }` | `int` | |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | |
| `double LineWidth { get; set; }` | `double` | Inherited. Width and dash pattern of the high and low lines. Set **LineWidth** to 0 to show the fill only. |
| `TsgcChartSeriesMarkers Markers { get; set; }` | [TsgcChartSeriesMarkers](../types/TsgcChartSeriesMarkers.md) | Inherited. Hidden by default. When visible, a marker is drawn on every high and every low value. |
| `string Name { get; set; }` | `string` | |
| `bool ShowInLegend { get; set; }` | `bool` | |
| `bool Smooth { get; set; }` | `bool` | Inherited. Default False. True draws both edges, and the fill, as a monotone cubic curve with no overshoot. |
| `string Title { get; set; }` | `string` | |
| `bool Visible { get; set; }` | `bool` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddRange(double aX, double aLow, double aHigh)` | `void` | Appends one point with its low and high values and calls **Changed**. |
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

