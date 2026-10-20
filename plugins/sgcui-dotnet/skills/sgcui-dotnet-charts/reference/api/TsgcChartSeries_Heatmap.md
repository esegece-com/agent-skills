# TsgcChartSeries_Heatmap

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Heatmap (unit sgcCharts_Series_Heatmap)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string AxisX { get; set; }` | `string` |
| `string AxisY { get; set; }` | `string` |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) |
| `int Capacity { get; set; }` | `int` |
| `uint CellBorderColor { get; set; }` | `uint` |
| `double CellOrigin { get; set; }` | `double` |
| `double CellStep { get; set; }` | `double` |
| `TsgcChart Chart { get; set; }` | `TsgcChart` |
| `uint Color { get; set; }` | `uint` |
| `TsgcChartColorScale ColorScale { get; set; }` | [TsgcChartColorScale](../types/TsgcChartColorScale.md) |
| `TsgcChartHeatmapData Data { get; }` | [TsgcChartHeatmapData](../types/TsgcChartHeatmapData.md) |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) |
| `int DrawnCells { get; }` | `int` |
| `bool ImagePath { get; }` | `bool` |
| `int Index { get; set; }` | `int` |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) |
| `double LineStep { get; set; }` | `double` |
| `string Name { get; set; }` | `string` |
| `TsgcChartHeatmapOrientation Orientation { get; set; }` | [TsgcChartHeatmapOrientation](../types/TsgcChartHeatmapOrientation.md) |
| `bool ShowInLegend { get; set; }` | `bool` |
| `bool ShowValues { get; set; }` | `bool` |
| `string Title { get; set; }` | `string` |
| `string ValueFormat { get; set; }` | `string` |
| `TsgcUITextStyle ValueStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `bool Visible { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void AppendLine(double[] aValues)` | `void` |
| `void AppendLine(double aKey, double[] aValues)` | `void` |
| `void AreaClick(TsgcChartHitInfo aHit)` | `void` |
| `void BeginUpdate()` | `void` |
| `double Cells(int aLine, int aCell)` | `double` |
| `void Changed()` | `void` |
| `void Clear()` | `void` |
| `void Dispose()` | `void` |
| `void Draw(TsgcUICanvas aCanvas, TsgcChartAxis aXAxis, TsgcChartAxis aYAxis, TsgcUIRect aPlot, double aScale)` | `void` |
| `void DrawArea(TsgcUICanvas aCanvas, TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double aScale)` | `void` |
| `void DrawLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIRect aRect, TsgcUIFontStyle aFont, double aScale)` | `void` |
| `void DrawLegendSymbol(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | `void` |
| `uint EffectiveColor()` | `uint` |
| `void EndUpdate()` | `void` |
| `bool GetDataCategories(TsgcChartAxis aAxis, TsgcChartStrings aList)` | `bool` |
| `bool GetDataRange(ref double aXMin, ref double aXMax, ref double aYMin, ref double aYMax)` | `bool` |
| `void GetPlotMargin(out double aXLow, out double aXHigh, out double aYLow, out double aYHigh)` | `void` |
| `bool HitTestArea(TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` |
| `bool HitTestPoint(TsgcUIRect aPlot, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` |
| `int LegendItemCount()` | `int` |
| `string LegendText()` | `string` |
| `void MeasureLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIFontStyle aFont, double aScale, out double aWidth, out double aHeight)` | `void` |
| `TsgcChartPlotMode PlotMode()` | [TsgcChartPlotMode](../types/TsgcChartPlotMode.md) |
| `void SetCellLabels(string[] aLabels)` | `void` |
| `void SetCellLabels(TsgcChartStrings aLabels)` | `void` |
| `void SetCells(int aLine, int aCell, double aValue)` | `void` |
| `void SetLineLabels(string[] aLabels)` | `void` |
| `void SetLineLabels(TsgcChartStrings aLabels)` | `void` |
| `void SetSize(int aLines, int aCells)` | `void` |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) |

