# TsgcChartSeries_Sunburst

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Sunburst (unit sgcCharts_Series_Sunburst)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Sunburst (tree: sgcCharts_Hierarchy)

**TsgcChartSeries_Sunburst** draws a hierarchy as concentric rings. It is a category series (see the category series methods of the pie topic) and shares its tree with the treemap: the **Text** of each item of **Nodes** is a path such as `Europe/Spain/Madrid`, split by **PathDelimiter**. Leaves carry the values and a group value is the sum of its leaves; a value given to an item that has children is ignored. Each level below the current root is one ring, and the angle of a slice is proportional to its value: ring 1 covers the full circle, starting at 12 o'clock and running clockwise, and the children of a slice share its angle in the next ring. A sunburst is a cell series, see Plot Areas.

### Live data, hit test and legend

Every render copies the items under the store lock, builds the tree and lays it out from that copy, so the values can be written from any thread while the chart paints. A hit is found by radius (the ring) and angle (the slice): **Index** is the item of the node (-1 for a group that no item names), **SubIndex** its depth in the tree (1 for a top-level group), **Text** its path, **YValue** its value and **Percent** its share of the current root (NaN for the centre disc). The tooltip is `text: value (percent)`, and `text: value` on the centre disc. In `ctcGroup` the legend lists the top-level groups; in `ctcValue` it shows one colour bar.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AxisX { get; set; }` | `string` | |
| `string AxisY { get; set; }` | `string` | |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) | |
| `TsgcChart Chart { get; set; }` | `TsgcChart` | |
| `uint Color { get; set; }` | `uint` | |
| `TsgcChartTreemapColorMode ColorMode { get; set; }` | [TsgcChartTreemapColorMode](../types/TsgcChartTreemapColorMode.md) | `ctcGroup` (default): each top-level group takes the palette colour of its position, and every deeper level is 12% lighter (light theme) or darker (dark theme) than its parent. `ctcValue`: the outer slices (the leaves and the folded groups) are coloured through **ColorScale**, over the minimum and the maximum of those slices below the current root, and the groups take the theme tile header colour. |
| `TsgcChartColorScale ColorScale { get; set; }` | [TsgcChartColorScale](../types/TsgcChartColorScale.md) | Colours of `ctcValue`; **MaxColor** 0 is the series **Color**, else the first palette colour. See Colour Scale. |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | |
| `bool DrillOnClick { get; set; }` | `bool` | Default True: a click on a slice with children makes it the centre, a click on the centre disc drills up one level. |
| `string DrillPath { get; set; }` | `string` | Path of the current root; empty is the tree root. Setting it fires **OnDrill**. |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` | |
| `int Index { get; set; }` | `int` | |
| `double InnerRadiusPercent { get; set; }` | `double` | Radius of the centre in percent of the outer radius, 0 to 90: 0 (default) is a full pie centre, above 0 a hole. While the current root is not the tree root, the centre shows it as a disc. |
| `TsgcChartCategoryItems Items { get; }` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | |
| `string LabelFormat { get; set; }` | `string` | Default `{text}`. Tokens are `{text}` (the last segment of the path), `{value}` and `{percent}` (the share of the current root). A label is drawn only where it fits inside its slice. |
| `TsgcUITextStyle LabelStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | Font of the labels; **Color** 0 picks white or dark text by the lightness of the fill. |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | |
| `TsgcChartSunburstLayout Layout { get; }` | [TsgcChartSunburstLayout](../types/TsgcChartSunburstLayout.md) | The tree and the geometry of the last render. |
| `int MaxDepth { get; set; }` | `int` | Rings drawn below the current root; 0 (default) draws every level. A group in the last ring is drawn as one slice with its sum. |
| `string Name { get; set; }` | `string` | |
| `TsgcChartCategoryItems Nodes { get; set; }` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | The leaves: a path in **Text**, the value in **Value**. An item **Color** overrides the colour of its node and of the nodes below it. |
| `TsgcChartNotifyEvent OnDrill { get; set; }` | [TsgcChartNotifyEvent](../types/TsgcChartNotifyEvent.md) | Fires when **DrillPath** changes. |
| `char PathDelimiter { get; set; }` | `char` | Separator of the path segments. Default `/`. Empty segments are ignored. |
| `int PercentDecimals { get; set; }` | `int` | Default 1. |
| `bool ShowInLegend { get; set; }` | `bool` | |
| `string Title { get; set; }` | `string` | |
| `string ValueFormat { get; set; }` | `string` | FormatFloat mask of the value token; empty (default) shows up to 2 decimals. |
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
| `void DrillDown(string aPath)` | `void` | Makes a node path the current root; an empty path is the tree root. |
| `void DrillReset()` | `void` | Makes the tree root the current root. |
| `void DrillUp()` | `void` | Makes the parent of the current root the current root. |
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
| `uint NodeColor(int aNode)` | `uint` | Fill of layout node **aNode** in the last render, 0 when not drawn. |
| `TsgcChartPlotMode PlotMode()` | [TsgcChartPlotMode](../types/TsgcChartPlotMode.md) | |
| `int SetValue(string aText, double aValue)` | `int` | |
| `void SetValueAt(int aIndex, double aValue)` | `void` | |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` | |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |

