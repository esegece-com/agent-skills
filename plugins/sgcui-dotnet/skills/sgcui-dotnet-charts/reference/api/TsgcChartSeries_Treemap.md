# TsgcChartSeries_Treemap

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Treemap (unit sgcCharts_Series_Treemap)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Treemap

**TsgcChartSeries_Treemap** draws a hierarchy as nested rectangles whose areas follow the values. It is a category series (see the category series methods of the pie topic): the **Text** of each item of **Nodes** is a path such as `Europe/Spain/Madrid`, split by **PathDelimiter**, and the groups are the sums of their children. The layout is squarified per level, with padding and header strips, and keeps the sibling order under live value updates. A click drills into a group and a breadcrumb above the tiles leads back. A treemap is a cell series, see Plot Areas.

### TsgcChartTreemapLevel

| Property | Type | Description |
| --- | --- | --- |
| BorderColor | TsgcUIColor | 0 (default) uses the chart background colour. |
| BorderWidth | Double | Device pixels at scale 1; 0 draws no border. |
| Padding | Double | Space between a group of this level and its children, device pixels at scale 1. |
| ShowHeader | Boolean | A header strip with the group name above the children. |

A new level item takes the defaults of its level: 2 pixels of padding and a header for the first item, 1 pixel and no header for the others. A level without an item uses a 1 pixel border.

### Labels, hit test and legend

A label shows when its box is at least as wide as three characters and one line high; a longer text is shortened to fit, a smaller tile shows no label. A hit returns the deepest tile under the point: **Index** is the item (-1 for a group, which has no item of its own), **SubIndex** the depth, **YValue** the value, **Percent** the share of the current root and **Text** the path. A crumb hit has **Percent** NaN. In `ctcGroup` the legend lists the top-level groups of the whole tree; in `ctcValue` it shows one colour bar.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AxisX { get; set; }` | `string` | |
| `string AxisY { get; set; }` | `string` | |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) | |
| `TsgcChart Chart { get; set; }` | `TsgcChart` | |
| `uint Color { get; set; }` | `uint` | |
| `TsgcChartTreemapColorMode ColorMode { get; set; }` | [TsgcChartTreemapColorMode](../types/TsgcChartTreemapColorMode.md) | `ctcGroup` (default): a palette colour per top-level group, lightened (light theme) or darkened (dark theme) per level. `ctcValue`: tiles coloured through **ColorScale**, over the range of the tiles below the root. |
| `TsgcChartColorScale ColorScale { get; set; }` | [TsgcChartColorScale](../types/TsgcChartColorScale.md) | Colours of `ctcValue`; **MaxColor** 0 is the series **Color**, else the first palette colour. See Colour Scale. |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | |
| `bool DrillOnClick { get; set; }` | `bool` | Default True: a click on a tile drills into its level 1 ancestor, a click on a crumb drills up to it. |
| `string DrillPath { get; set; }` | `string` | Path of the current root; empty is the tree root. Setting it fires **OnDrill**. |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` | |
| `int Index { get; set; }` | `int` | |
| `TsgcChartCategoryItems Items { get; }` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | |
| `string LabelFormat { get; set; }` | `string` | Default `{text}`. Tokens are written as a name between curly braces: `{text}`, `{value}` and `{percent}`; text is the last segment of the path and percent is the share of the current root. |
| `TsgcUITextStyle LabelStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | Font of the labels; **Color** 0 picks white or dark text by the fill. |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | |
| `TsgcChartTreemapLayout Layout { get; }` | [TsgcChartTreemapLayout](../types/TsgcChartTreemapLayout.md) | The tree and the geometry of the last render: nodes, drawn nodes, the breadcrumb (**Crumbs**) and its box. |
| `TsgcChartTreemapLevels Levels { get; set; }` | [TsgcChartTreemapLevels](../types/TsgcChartTreemapLevels.md) | Border, padding and header per level; **Items[0]** is level 1, the children of the current root. See TsgcChartTreemapLevel below. |
| `int MaxDepth { get; set; }` | `int` | Levels drawn below the current root; below 1 is no limit. Default 2. Deeper groups are drawn folded, as one tile. |
| `string Name { get; set; }` | `string` | |
| `TsgcChartCategoryItems Nodes { get; set; }` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | The leaves: a path in **Text**, the value in **Value**. The **Color** of a top-level item overrides its palette colour. |
| `TsgcChartNotifyEvent OnDrill { get; set; }` | [TsgcChartNotifyEvent](../types/TsgcChartNotifyEvent.md) | Fires when **DrillPath** changes. |
| `char PathDelimiter { get; set; }` | `char` | Separator of the path segments. Default `/`. |
| `int PercentDecimals { get; set; }` | `int` | Default 1. |
| `bool ShowInLegend { get; set; }` | `bool` | |
| `bool StableLayout { get; set; }` | `bool` | Default True: a value update keeps the sibling order, so tiles do not jump around under live data. |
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
| `TsgcUIRect CrumbRect(int aIndex)` | [TsgcUIRect](../types/TsgcUIRect.md) | Box of crumb **aIndex** (in **Layout.Crumbs** order) in the last render; empty when not drawn. The first crumb is the root, with the text `All`. |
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

