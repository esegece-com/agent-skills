# TsgcChartSeries_OHLCBase

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `string AxisX { get; set; }` | `string` |
| `string AxisY { get; set; }` | `string` |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](TsgcChartBidAskBand.md) |
| `TsgcChartBufferMode BufferMode { get; set; }` | [TsgcChartBufferMode](TsgcChartBufferMode.md) |
| `int Capacity { get; set; }` | `int` |
| `TsgcChart Chart { get; set; }` | `TsgcChart` |
| `uint Color { get; set; }` | `uint` |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](TsgcChartDecimation.md) |
| `uint DownColor { get; set; }` | `uint` |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` |
| `int Index { get; set; }` | `int` |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](TsgcChartLastValueMarker.md) |
| `string Name { get; set; }` | `string` |
| `TsgcChartOHLCBuffer OHLCBuffer { get; }` | [TsgcChartOHLCBuffer](TsgcChartOHLCBuffer.md) |
| `bool ShowInLegend { get; set; }` | `bool` |
| `string Title { get; set; }` | `string` |
| `uint UpColor { get; set; }` | `uint` |
| `bool Visible { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddOHLC(double aX, double aOpen, double aHigh, double aLow, double aClose, double aVolume)` | `void` |
| `void AreaClick(TsgcChartHitInfo aHit)` | `void` |
| `void Changed()` | `void` |
| `void Clear()` | `void` |
| `void Dispose()` | `void` |
| `void Draw(TsgcUICanvas aCanvas, TsgcChartAxis aXAxis, TsgcChartAxis aYAxis, TsgcUIRect aPlot, double aScale)` | `void` |
| `void DrawArea(TsgcUICanvas aCanvas, TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double aScale)` | `void` |
| `void DrawLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIRect aRect, TsgcUIFontStyle aFont, double aScale)` | `void` |
| `void DrawLegendSymbol(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | `void` |
| `uint EffectiveColor()` | `uint` |
| `bool GetDataCategories(TsgcChartAxis aAxis, TsgcChartStrings aList)` | `bool` |
| `bool GetDataRange(ref double aXMin, ref double aXMax, ref double aYMin, ref double aYMax)` | `bool` |
| `void GetPlotMargin(out double aXLow, out double aXHigh, out double aYLow, out double aYHigh)` | `void` |
| `bool HitTestArea(TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` |
| `bool HitTestPoint(TsgcUIRect aPlot, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` |
| `int LegendItemCount()` | `int` |
| `string LegendText()` | `string` |
| `void MeasureLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIFontStyle aFont, double aScale, out double aWidth, out double aHeight)` | `void` |
| `TsgcChartPlotMode PlotMode()` | [TsgcChartPlotMode](TsgcChartPlotMode.md) |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` |
| `void UpdateLastOHLC(double aX, double aOpen, double aHigh, double aLow, double aClose, double aVolume)` | `void` |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](TsgcChartAxis.md) |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](TsgcChartAxis.md) |

