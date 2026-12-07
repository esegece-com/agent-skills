# TsgcChartSeries_Radar

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Radar (unit sgcCharts_Series_Radar)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Radar

**TsgcChartSeries_Radar** draws values on spokes around a centre, as a polygon line or a filled polygon. It is a category series (see the category series methods of the pie topic): each item of **Points** is one spoke. A radar gives its plot area the polar mode, and all the radars of an area share one polar grid whose spokes are the union of their item texts, in order of first use. The radial scale is the series **YAxis**, so **Automatic**, **Minimum**, **Maximum**, the tick count and the label format of that axis apply; values outside its range are clamped to the edge.

### Geometry of the last render

| Method | Returns | Description |
| --- | --- | --- |
| CenterX, CenterY, Radius | Double (read-only) | Centre and radius of the polar grid. |
| SpokeCount | Integer (read-only) | Number of spokes. |
| SpokeText[Index] | string (read-only) | Text of a spoke. |
| VertexPoint(aSpoke: Integer; out aX, aY: Double) | Boolean | Pixel of the vertex of this series on spoke **aSpoke**. False (and the centre) for a missing spoke, a value that is not finite, or when the series was not drawn. |

### Hit test and tooltip

A hit returns the nearest vertex of the radars of the area within the click radius, from the geometry of the last render. **Index** is the spoke, **SubIndex** the item, **YValue** the value, **Text** the spoke text and **Distance** the pixel distance; **Percent** and **ZValue** are NaN. The tooltip reads `Product A, Speed: 80`.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AxisX { get; set; }` | `string` | |
| `string AxisY { get; set; }` | `string` | |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) | |
| `double CenterX { get; }` | `double` | Centre and radius of the polar grid. |
| `double CenterY { get; }` | `double` | Centre and radius of the polar grid. |
| `TsgcChart Chart { get; set; }` | `TsgcChart` | |
| `uint Color { get; set; }` | `uint` | |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | |
| `byte FillOpacity { get; set; }` | `byte` | Alpha of the fill. Default $40. |
| `bool Filled { get; set; }` | `bool` | Default False. True fills the polygon. |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` | |
| `TsgcChartRadarGrid GridShape { get; set; }` | [TsgcChartRadarGrid](../types/TsgcChartRadarGrid.md) | `crgPolygon` (default) or `crgCircle` rings. Used when this is the first drawn radar of its area. |
| `int Index { get; set; }` | `int` | |
| `TsgcChartCategoryItems Items { get; }` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | |
| `double LineWidth { get; set; }` | `double` | Outline width in device pixels at scale 1; 0 draws no outline. |
| `TsgcChartSeriesMarkers Markers { get; set; }` | [TsgcChartSeriesMarkers](../types/TsgcChartSeriesMarkers.md) | Vertex markers, visible by default. |
| `string Name { get; set; }` | `string` | |
| `TsgcChartCategoryItems Points { get; set; }` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | One item per spoke: **Text** names the spoke and **Value** is the radial value. |
| `double Radius { get; }` | `double` | Centre and radius of the polar grid. |
| `bool ShowInLegend { get; set; }` | `bool` | |
| `int SpokeCount { get; }` | `int` | Number of spokes. |
| `TsgcUITextStyle SpokeLabelStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | Font of the spoke texts; **Color** 0 uses the text colour of the theme. Used when this is the first drawn radar of its area. |
| `double StartAngle { get; set; }` | `double` | Angle of the first spoke in degrees, 0 (default) is 12 o'clock, clockwise. Used when this is the first drawn radar of its area. |
| `string Title { get; set; }` | `string` | |
| `bool Visible { get; set; }` | `bool` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `int AddItem(string aText, double aValue, uint aColor)` | `int` | |
| `void AreaClick(TsgcChartHitInfo aHit)` | `void` | |
| `void BeginReload()` | `void` | |
| `void BeginUpdate()` | `void` | |
| `void Changed()` | `void` | |
| `void ClearItems()` | `void` | |
| `void DeleteItem(int aIndex)` | `void` | |
| `void Dispose()` | `void` | |
| `void Draw(TsgcUICanvas aCanvas, TsgcChartAxis aXAxis, TsgcChartAxis aYAxis, TsgcUIRect aPlot, double aScale)` | `void` | |
| `void DrawArea(TsgcUICanvas aCanvas, TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double aScale)` | `void` | |
| `void DrawLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIRect aRect, TsgcUIFontStyle aFont, double aScale)` | `void` | |
| `void DrawLegendSymbol(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | `void` | |
| `uint EffectiveColor()` | `uint` | |
| `void EndReload()` | `void` | |
| `void EndUpdate()` | `void` | |
| `bool GetDataCategories(TsgcChartAxis aAxis, TsgcChartStrings aList)` | `bool` | |
| `bool GetDataRange(ref double aXMin, ref double aXMax, ref double aYMin, ref double aYMax)` | `bool` | |
| `void GetPlotMargin(out double aXLow, out double aXHigh, out double aYLow, out double aYHigh)` | `void` | |
| `void GetSnapshot(TsgcChartCategorySnapshot aSnap)` | `void` | |
| `bool HitTestArea(TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` | |
| `bool HitTestPoint(TsgcUIRect aPlot, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` | |
| `int IndexOfText(string aText)` | `int` | |
| `int ItemCount()` | `int` | |
| `int LegendItemCount()` | `int` | |
| `string LegendText()` | `string` | |
| `void MeasureLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIFontStyle aFont, double aScale, out double aWidth, out double aHeight)` | `void` | |
| `TsgcChartPlotMode PlotMode()` | [TsgcChartPlotMode](../types/TsgcChartPlotMode.md) | |
| `int SetValue(string aText, double aValue)` | `int` | |
| `void SetValueAt(int aIndex, double aValue)` | `void` | |
| `string SpokeText(int Index)` | `string` | Text of a spoke. |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` | |
| `bool VertexPoint(int aSpoke, out double aX, out double aY)` | `bool` | Pixel of the vertex of this series on spoke **aSpoke**. False (and the centre) for a missing spoke, a value that is not finite, or when the series was not drawn. |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |

