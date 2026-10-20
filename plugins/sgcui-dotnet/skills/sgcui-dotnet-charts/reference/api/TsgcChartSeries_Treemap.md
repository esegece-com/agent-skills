# TsgcChartSeries_Treemap

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Treemap (unit sgcCharts_Series_Treemap)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string AxisX { get; set; }` | `string` |
| `string AxisY { get; set; }` | `string` |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) |
| `TsgcChart Chart { get; set; }` | `TsgcChart` |
| `uint Color { get; set; }` | `uint` |
| `TsgcChartTreemapColorMode ColorMode { get; set; }` | [TsgcChartTreemapColorMode](../types/TsgcChartTreemapColorMode.md) |
| `TsgcChartColorScale ColorScale { get; set; }` | [TsgcChartColorScale](../types/TsgcChartColorScale.md) |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) |
| `bool DrillOnClick { get; set; }` | `bool` |
| `string DrillPath { get; set; }` | `string` |
| `int Index { get; set; }` | `int` |
| `TsgcChartCategoryItems Items { get; }` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) |
| `string LabelFormat { get; set; }` | `string` |
| `TsgcUITextStyle LabelStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) |
| `TsgcChartTreemapLayout Layout { get; }` | [TsgcChartTreemapLayout](../types/TsgcChartTreemapLayout.md) |
| `TsgcChartTreemapLevels Levels { get; set; }` | [TsgcChartTreemapLevels](../types/TsgcChartTreemapLevels.md) |
| `int MaxDepth { get; set; }` | `int` |
| `string Name { get; set; }` | `string` |
| `TsgcChartCategoryItems Nodes { get; set; }` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) |
| `TsgcChartNotifyEvent OnDrill { get; set; }` | [TsgcChartNotifyEvent](../types/TsgcChartNotifyEvent.md) |
| `char PathDelimiter { get; set; }` | `char` |
| `int PercentDecimals { get; set; }` | `int` |
| `bool ShowInLegend { get; set; }` | `bool` |
| `bool StableLayout { get; set; }` | `bool` |
| `string Title { get; set; }` | `string` |
| `string ValueFormat { get; set; }` | `string` |
| `bool Visible { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `int AddItem(string aText, double aValue, uint aColor)` | `int` |
| `void AreaClick(TsgcChartHitInfo aHit)` | `void` |
| `void BeginReload()` | `void` |
| `void BeginUpdate()` | `void` |
| `void Changed()` | `void` |
| `void ClearItems()` | `void` |
| `TsgcUIRect CrumbRect(int aIndex)` | [TsgcUIRect](../types/TsgcUIRect.md) |
| `void DeleteItem(int aIndex)` | `void` |
| `void Dispose()` | `void` |
| `void Draw(TsgcUICanvas aCanvas, TsgcChartAxis aXAxis, TsgcChartAxis aYAxis, TsgcUIRect aPlot, double aScale)` | `void` |
| `void DrawArea(TsgcUICanvas aCanvas, TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double aScale)` | `void` |
| `void DrawLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIRect aRect, TsgcUIFontStyle aFont, double aScale)` | `void` |
| `void DrawLegendSymbol(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | `void` |
| `void DrillDown(string aPath)` | `void` |
| `void DrillReset()` | `void` |
| `void DrillUp()` | `void` |
| `uint EffectiveColor()` | `uint` |
| `void EndReload()` | `void` |
| `void EndUpdate()` | `void` |
| `bool GetDataCategories(TsgcChartAxis aAxis, TsgcChartStrings aList)` | `bool` |
| `bool GetDataRange(ref double aXMin, ref double aXMax, ref double aYMin, ref double aYMax)` | `bool` |
| `void GetPlotMargin(out double aXLow, out double aXHigh, out double aYLow, out double aYHigh)` | `void` |
| `void GetSnapshot(TsgcChartCategorySnapshot aSnap)` | `void` |
| `bool HitTestArea(TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` |
| `bool HitTestPoint(TsgcUIRect aPlot, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` |
| `int IndexOfText(string aText)` | `int` |
| `int ItemCount()` | `int` |
| `int LegendItemCount()` | `int` |
| `string LegendText()` | `string` |
| `void MeasureLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIFontStyle aFont, double aScale, out double aWidth, out double aHeight)` | `void` |
| `uint NodeColor(int aNode)` | `uint` |
| `TsgcChartPlotMode PlotMode()` | [TsgcChartPlotMode](../types/TsgcChartPlotMode.md) |
| `int SetValue(string aText, double aValue)` | `int` |
| `void SetValueAt(int aIndex, double aValue)` | `void` |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) |

