# TsgcChartSeries_Radar

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Radar (unit sgcCharts_Series_Radar)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string AxisX { get; set; }` | `string` |
| `string AxisY { get; set; }` | `string` |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) |
| `double CenterX { get; }` | `double` |
| `double CenterY { get; }` | `double` |
| `TsgcChart Chart { get; set; }` | `TsgcChart` |
| `uint Color { get; set; }` | `uint` |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) |
| `byte FillOpacity { get; set; }` | `byte` |
| `bool Filled { get; set; }` | `bool` |
| `TsgcChartRadarGrid GridShape { get; set; }` | [TsgcChartRadarGrid](../types/TsgcChartRadarGrid.md) |
| `int Index { get; set; }` | `int` |
| `TsgcChartCategoryItems Items { get; }` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) |
| `double LineWidth { get; set; }` | `double` |
| `TsgcChartSeriesMarkers Markers { get; set; }` | [TsgcChartSeriesMarkers](../types/TsgcChartSeriesMarkers.md) |
| `string Name { get; set; }` | `string` |
| `TsgcChartCategoryItems Points { get; set; }` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) |
| `double Radius { get; }` | `double` |
| `bool ShowInLegend { get; set; }` | `bool` |
| `int SpokeCount { get; }` | `int` |
| `TsgcUITextStyle SpokeLabelStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `double StartAngle { get; set; }` | `double` |
| `string Title { get; set; }` | `string` |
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
| `string SpokeText(int Index)` | `string` |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` |
| `bool VertexPoint(int aSpoke, out double aX, out double aY)` | `bool` |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) |

