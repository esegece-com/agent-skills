# TsgcChartSeries

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Overview

**Unit:** sgcCharts_Chart

**TsgcChartSeries** is the abstract base of every series: a `TComponent` descendant that a TsgcChart shows through its **Chart** property. It defines the colour, visibility, legend and axis-binding properties every series shares, and two abstract members, **GetDataRange** and **Draw**, that a concrete type implements. The concrete series types (line, area, step line, bar, scatter, candlestick, OHLC and the rest) are components in their own right, declared in `sgcCharts_Series` and documented separately.

### Binding to the chart and axes

A series is not owned by its chart: setting **Chart** only registers it, so the application still owns and frees the series instance (or gives it an owner in the usual Delphi way). **AxisX** and **AxisY** bind the series to one of the axes in **Chart.Axes** by **Name** (case insensitive); an empty name falls back to the first bottom axis for X and the first left axis for Y, so a chart with one axis of each does not need every series to name them.

### Colour and the palette

Leaving **Color** at 0 makes the series take the chart **Palette** colour that matches its **Index**, cycling through all 8 palette colours. Setting **Color** to a non-zero value overrides the palette for that one series. See Themes and Palette.

### Decimation

**Decimation** controls how a concrete series reduces a large buffer to roughly one set of points per pixel column before drawing. See Decimation for what each mode keeps.

### Plot area hooks

Every hook defaults to the XY behaviour, so a series that overrides only **GetDataRange** and **Draw** stays an XY series. The pie, radar, funnel and treemap series override **PlotMode**, **DrawArea** and **HitTestArea**; the heatmap stays an XY series and overrides **HitTestPoint** and **GetDataCategories**. See Plot Areas for how a mode is chosen.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AxisX { get; set; }` | `string` | The **Name** of the axis this series is plotted against. See Axes. |
| `string AxisY { get; set; }` | `string` | The **Name** of the axis this series is plotted against. See Axes. |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](TsgcChartBidAskBand.md) | |
| `TsgcChart Chart { get; set; }` | `TsgcChart` | The chart that shows this series. Assigning it registers the series with the chart; clearing it, or setting it to a different chart, unregisters it from the previous one first. |
| `uint Color { get; set; }` | `uint` | 0 (the default) means an automatic palette colour. See **EffectiveColor**. |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](TsgcChartDecimation.md) | `dmNone`, `dmMinMax` or `dmLTTB`. Default `dmMinMax`. See Decimation. |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` | |
| `int Index { get; set; }` | `int` | Position of the series in the chart's series list, -1 when not bound to a chart. |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](TsgcChartLastValueMarker.md) | |
| `string Name { get; set; }` | `string` | |
| `bool ShowInLegend { get; set; }` | `bool` | Default True. |
| `string Title { get; set; }` | `string` | Text shown in the legend. See **LegendText**. |
| `bool Visible { get; set; }` | `bool` | Default True. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AreaClick(TsgcChartHitInfo aHit)` | `void` | A click on a hit of this series, after **OnSeriesClick**. Explode (pie) and drill (treemap) run here. The default does nothing. |
| `void Changed()` | `void` | Asks **Chart** to repaint (calls its **Invalidate**); a no-op when **Chart** is nil. |
| `void Dispose()` | `void` | |
| `void Draw(TsgcUICanvas aCanvas, TsgcChartAxis aXAxis, TsgcChartAxis aYAxis, TsgcUIRect aPlot, double aScale)` | `void` | Abstract. Paints the series inside **aPlot**, already clipped to it; values are mapped with **aXAxis.ValueToPixel** and **aYAxis.ValueToPixel**. |
| `void DrawArea(TsgcUICanvas aCanvas, TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double aScale)` | `void` | Paints a polar area (called on the first radar of the area with every drawn radar in **aSeries**) or a cell (**aSeries** holds only this series). The canvas is clipped to the area. The default does nothing. |
| `void DrawLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIRect aRect, TsgcUIFontStyle aFont, double aScale)` | `void` | Paints legend entry **aItem** inside **aRect**. The default calls **DrawLegendSymbol** and draws **LegendText**. |
| `void DrawLegendSymbol(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | `void` | Paints the legend symbol. The default is a filled square of **EffectiveColor**; concrete types override it. |
| `uint EffectiveColor()` | `uint` | **Color**, or the chart palette colour at **Index** when **Color** is 0. |
| `bool GetDataCategories(TsgcChartAxis aAxis, TsgcChartStrings aList)` | `bool` | Run-time category texts for a category axis without **Categories**; True when **aList** was filled. The heatmap uses it for its line and cell labels. The default returns False. |
| `bool GetDataRange(ref double aXMin, ref double aXMax, ref double aYMin, ref double aYMax)` | `bool` | The series' data extents; False when it has no data. Implemented by the concrete series type. |
| `void GetPlotMargin(out double aXLow, out double aXHigh, out double aYLow, out double aYHigh)` | `void` | |
| `bool HitTestArea(TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` | Hit test of a polar area or a cell, with the arguments of **DrawArea**. The default returns False. |
| `bool HitTestPoint(TsgcUIRect aPlot, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` | Hit test of an XY series the interaction does not know, such as the heatmap. The default returns False. |
| `int LegendItemCount()` | `int` | Legend entries of the series, 1 by default; a pie returns one per slice. |
| `string LegendText()` | `string` | **Title** when set, else the component **Name**. |
| `void MeasureLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIFontStyle aFont, double aScale, out double aWidth, out double aHeight)` | `void` | Size of legend entry **aItem**. The default is the symbol, a gap and **LegendText** on one line. |
| `TsgcChartPlotMode PlotMode()` | [TsgcChartPlotMode](TsgcChartPlotMode.md) | Mode this series gives its plot area: `cpmXY` (default), `cpmPolar` or `cpmCell`. See Plot Areas. |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` | Tooltip of a hit of this series; an empty string (the default) uses the interaction format. Several lines are drawn as plain lines. |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](TsgcChartAxis.md) | The axis named by **AxisX**, resolved on **Chart**; the first bottom axis when **AxisX** is empty, nil when not found. |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](TsgcChartAxis.md) | The axis named by **AxisY**, resolved on **Chart**; the first left axis when **AxisY** is empty, nil when not found. |

