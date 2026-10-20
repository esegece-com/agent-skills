# TsgcChartSeries_Pie

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Pie (unit sgcCharts_Series_Pie)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string AxisX { get; set; }` | `string` |
| `string AxisY { get; set; }` | `string` |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) |
| `uint BorderColor { get; set; }` | `uint` |
| `double BorderWidth { get; set; }` | `double` |
| `TsgcChart Chart { get; set; }` | `TsgcChart` |
| `bool Clockwise { get; set; }` | `bool` |
| `uint Color { get; set; }` | `uint` |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) |
| `int ExplodeOffset { get; set; }` | `int` |
| `bool ExplodeOnClick { get; set; }` | `bool` |
| `int Index { get; set; }` | `int` |
| `double InnerRadiusPercent { get; set; }` | `double` |
| `TsgcChartCategoryItems Items { get; }` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) |
| `string LabelFormat { get; set; }` | `string` |
| `TsgcUITextStyle LabelStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcChartSliceLabels Labels { get; set; }` | [TsgcChartSliceLabels](../types/TsgcChartSliceLabels.md) |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) |
| `uint LeaderLineColor { get; set; }` | `uint` |
| `string Name { get; set; }` | `string` |
| `uint OthersColor { get; set; }` | `uint` |
| `bool OthersExploded { get; set; }` | `bool` |
| `string OthersText { get; set; }` | `string` |
| `double OthersThreshold { get; set; }` | `double` |
| `int PercentDecimals { get; set; }` | `int` |
| `bool ShowInLegend { get; set; }` | `bool` |
| `TsgcChartCategoryItems Slices { get; set; }` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) |
| `double StartAngle { get; set; }` | `double` |
| `string Title { get; set; }` | `string` |
| `double Total { get; }` | `double` |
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
| `void DeleteItem(int aIndex)` | `void` |
| `void Dispose()` | `void` |
| `void Draw(TsgcUICanvas aCanvas, TsgcChartAxis aXAxis, TsgcChartAxis aYAxis, TsgcUIRect aPlot, double aScale)` | `void` |
| `void DrawArea(TsgcUICanvas aCanvas, TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double aScale)` | `void` |
| `void DrawLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIRect aRect, TsgcUIFontStyle aFont, double aScale)` | `void` |
| `void DrawLegendSymbol(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | `void` |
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
| `TsgcChartPlotMode PlotMode()` | [TsgcChartPlotMode](../types/TsgcChartPlotMode.md) |
| `int SetValue(string aText, double aValue)` | `int` |
| `void SetValueAt(int aIndex, double aValue)` | `void` |
| `uint SliceColor(int aIndex)` | `uint` |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) |

