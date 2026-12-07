# TsgcChartSeries_Heatmap

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Heatmap (unit sgcCharts_Series_Heatmap)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Heatmap

**TsgcChartSeries_Heatmap** draws a matrix of values as coloured cells on the X and Y axes. It is an XY series (a direct **TsgcChartSeries** descendant), so it shares its plot with line, bar or scatter series and uses numeric, date-time or category axes as they are. The values live in a thread-safe store of lines, **Data** (**TsgcChartHeatmapData**): with **Orientation** `chmColumns` a line is a column at an X key and its cells run along Y; with `chmRows` a line is a row at a Y key. With **Capacity** above 0 the store keeps only the newest lines, the ring buffer idea applied to a matrix, which turns a heatmap into a rolling spectrogram. Colours come from a colour scale.

### Axes and drawing

On a category axis a line or a cell sits at its logical index, whatever its key or **CellOrigin**, so a rolling store stays aligned with its labels, which reach the axis through **GetDataCategories**. Every cell edge snaps to a whole device pixel. The series chooses the drawing path by the number and the size of the visible cells, never by the canvas: up to **CS_CHART_HEATMAP_VECTOR_CELLS** (20,000) cells of at least **CS_CHART_HEATMAP_VECTOR_MIN_SIZE** (3) pixels are drawn as rectangles with borders and value texts; larger matrices are filled as one image, without borders or texts. The output is the same on the raster, SVG, VCL and FMX canvases.

### Hit test, tooltip and legend

A hit fills **Area** with `chaPlot`, **Index** with the line, **SubIndex** with the cell, **XValue** and **YValue** with the cell centre, **ZValue** with the value and **Text** with `line, cell` (the axis text when a label is empty); **Distance** is 0 and **Percent** is NaN. The tooltip reads `Sales, Mar, South: 64`. When a line series is drawn on top, a line point within the click radius wins over the cell. The legend shows one colour bar with the minimum and the maximum of the scale.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AxisX { get; set; }` | `string` | |
| `string AxisY { get; set; }` | `string` | |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) | |
| `int Capacity { get; set; }` | `int` | 0 (default) lets the store grow; above 0 keeps the newest lines only. |
| `uint CellBorderColor { get; set; }` | `uint` | Border drawn inside every painted cell of the vector path; 0 (default) draws none. |
| `double CellOrigin { get; set; }` | `double` | Centre of cell 0 on the cell axis. Default 0. |
| `double CellStep { get; set; }` | `double` | Distance between cell centres, above 0. Default 1. |
| `TsgcChart Chart { get; set; }` | `TsgcChart` | |
| `uint Color { get; set; }` | `uint` | |
| `TsgcChartColorScale ColorScale { get; set; }` | [TsgcChartColorScale](../types/TsgcChartColorScale.md) | Cell colours. A **MaxColor** of 0 resolves to the series **Color**, else the first palette colour; a **MinColor** of 0 to the plot background. See Colour Scale. |
| `TsgcChartHeatmapData Data { get; }` | [TsgcChartHeatmapData](../types/TsgcChartHeatmapData.md) | The line store. Writes made directly on **Data** do not repaint the chart; the series methods below do. |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | |
| `int DrawnCells { get; }` | `int` | Visible cells of the last render. |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` | |
| `bool ImagePath { get; }` | `bool` | True when the last render filled one image, False when it drew rectangles. |
| `int Index { get; set; }` | `int` | |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | |
| `double LineStep { get; set; }` | `double` | Span of a line on the line axis; 0 (default) reaches halfway to the neighbour lines. |
| `string Name { get; set; }` | `string` | |
| `TsgcChartHeatmapOrientation Orientation { get; set; }` | [TsgcChartHeatmapOrientation](../types/TsgcChartHeatmapOrientation.md) | `chmColumns` (default) or `chmRows`. |
| `bool ShowInLegend { get; set; }` | `bool` | |
| `bool ShowValues { get; set; }` | `bool` | Default False. True writes the value in every painted cell of the vector path. |
| `string Title { get; set; }` | `string` | |
| `string ValueFormat { get; set; }` | `string` | FormatFloat mask of the value texts; empty (default) shows up to 2 decimals. |
| `TsgcUITextStyle ValueStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | Font of the value texts; **Color** 0 picks white or dark text by the luminance of the cell. |
| `bool Visible { get; set; }` | `bool` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AppendLine(double[] aValues)` | `void` | Appends a line keyed by the running line counter of the store. |
| `void AppendLine(double aKey, double[] aValues)` | `void` | Appends a line keyed by the running line counter of the store. |
| `void AreaClick(TsgcChartHitInfo aHit)` | `void` | |
| `void BeginUpdate()` | `void` | The writes between them repaint the chart once. Any thread. |
| `double Cells(int aLine, int aCell)` | `double` | A cell value; NaN when out of range. A write out of range is ignored. NaN is a null cell, never painted and never hit. |
| `void Changed()` | `void` | |
| `void Clear()` | `void` | Removes every line. |
| `void Dispose()` | `void` | |
| `void Draw(TsgcUICanvas aCanvas, TsgcChartAxis aXAxis, TsgcChartAxis aYAxis, TsgcUIRect aPlot, double aScale)` | `void` | |
| `void DrawArea(TsgcUICanvas aCanvas, TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double aScale)` | `void` | |
| `void DrawLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIRect aRect, TsgcUIFontStyle aFont, double aScale)` | `void` | |
| `void DrawLegendSymbol(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | `void` | |
| `uint EffectiveColor()` | `uint` | |
| `void EndUpdate()` | `void` | The writes between them repaint the chart once. Any thread. |
| `bool GetDataCategories(TsgcChartAxis aAxis, TsgcChartStrings aList)` | `bool` | |
| `bool GetDataRange(ref double aXMin, ref double aXMax, ref double aYMin, ref double aYMax)` | `bool` | |
| `void GetPlotMargin(out double aXLow, out double aXHigh, out double aYLow, out double aYHigh)` | `void` | |
| `bool HitTestArea(TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` | |
| `bool HitTestPoint(TsgcUIRect aPlot, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` | |
| `int LegendItemCount()` | `int` | |
| `string LegendText()` | `string` | |
| `void MeasureLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIFontStyle aFont, double aScale, out double aWidth, out double aHeight)` | `void` | |
| `TsgcChartPlotMode PlotMode()` | [TsgcChartPlotMode](../types/TsgcChartPlotMode.md) | |
| `void SetCellLabels(string[] aLabels)` | `void` | Texts of the cells, shown by a category cell axis. |
| `void SetCellLabels(TsgcChartStrings aLabels)` | `void` | Texts of the cells, shown by a category cell axis. |
| `void SetCells(int aLine, int aCell, double aValue)` | `void` | |
| `void SetLineLabels(string[] aLabels)` | `void` | Texts of the lines, shown by a category line axis. |
| `void SetLineLabels(TsgcChartStrings aLabels)` | `void` | Texts of the lines, shown by a category line axis. |
| `void SetSize(int aLines, int aCells)` | `void` | Sizes the matrix to **aLines** lines of **aCells** cells. |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` | |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |

