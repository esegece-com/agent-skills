# TsgcChartSeries_Sankey

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Sankey (unit sgcCharts_Series_Sankey)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Sankey (layout: sgcCharts_SankeyLayout)

**TsgcChartSeries_Sankey** draws a flow diagram. **Nodes** holds the named nodes and **Links** the flows between them: **Source** and **Target** name a node, **Value** is the size of the flow. A link may name a node that is not in **Nodes**, the layout creates it. A node is drawn as a rectangle **NodeWidth** wide and as tall as the larger of its incoming and outgoing flows, with **NodePadding** between two nodes of a column; a link is a curved band as thick as its value. A Sankey series is a cell series, see Plot Areas.

### Layout

- A node without incoming links is in the first column, any other node one column right of its furthest source. The columns are spread over the width of the cell.
- The nodes of a column start in node order, then a barycenter heuristic weighted by the link values reorders them to reduce the crossings.
- One scale (pixels per value unit) is used for the whole graph, the largest that lets the fullest column fit the height. Every column is centred vertically.
- Links with a value that is not finite or is at most 0 are ignored. A link that closes a cycle (a self loop included) is skipped: it is not drawn, not counted in the node flows and never hit. **CycleCount** tells how many links were skipped.
- A node without flow is not drawn.

### Live data, hit test and tooltip

**AddLink** is the thread safe way to feed live data: every render copies the nodes and the links under the series lock and lays them out from that copy. A node hit has **Index** -1, **SubIndex** the node index, **YValue** its flow and **Text** its text. A link hit has **Index** the link index, **SubIndex** its source node index, **YValue** its value and **Text** `source > target`. The tooltip is the text of the hit, a colon and the value.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AxisX { get; set; }` | `string` | |
| `string AxisY { get; set; }` | `string` | |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) | |
| `TsgcChart Chart { get; set; }` | `TsgcChart` | |
| `uint Color { get; set; }` | `uint` | |
| `int CycleCount { get; }` | `int` | Links skipped in the last render because they close a cycle. |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` | |
| `int Index { get; set; }` | `int` | |
| `string LabelFormat { get; set; }` | `string` | Default `{text}`. Tokens are `{text}` and `{value}`, the value being the node flow. |
| `TsgcUITextStyle LabelStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | Font of the labels; **Color** 0 is the theme text colour. |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | |
| `TsgcChartSankeyLayout Layout { get; }` | [TsgcChartSankeyLayout](../types/TsgcChartSankeyLayout.md) | The geometry of the last render: **NodeCount**, **Nodes[]**, **LinkCount**, **Links[]**, **ColumnCount**, **ColumnSize**, **ColumnNode**, **ValueScale** and **LinkBandAt**. |
| `uint LinkColor { get; set; }` | `uint` | Colour of `slcFixed`; 0 (default) is the muted theme text colour. |
| `TsgcChartSankeyLinkColorMode LinkColorMode { get; set; }` | [TsgcChartSankeyLinkColorMode](../types/TsgcChartSankeyLinkColorMode.md) | Colour of a link without **Color**: `slcSource` (default) the source node, `slcTarget` the target node, `slcGradient` a gradient from the source to the target, `slcFixed` **LinkColor**. |
| `int LinkOpacity { get; set; }` | `int` | Opacity of every link, percent 0 to 100. Default 40. |
| `TsgcChartSankeyLinks Links { get; set; }` | [TsgcChartSankeyLinks](../types/TsgcChartSankeyLinks.md) | The flows, one **TsgcChartSankeyLinkItem** each: **Source**, **Target**, **Value** and **Color** (0 follows **LinkColorMode**). |
| `string Name { get; set; }` | `string` | |
| `int NodePadding { get; set; }` | `int` | Space between two nodes of a column, device pixels at scale 1. Default 10. |
| `int NodeWidth { get; set; }` | `int` | Width of a node, device pixels at scale 1. Default 16. |
| `TsgcChartSankeyNodes Nodes { get; set; }` | [TsgcChartSankeyNodes](../types/TsgcChartSankeyNodes.md) | The nodes, one **TsgcChartSankeyNodeItem** each: **Name** is the key the links use (case sensitive), **Text** the label (**Name** when empty), **Color** 0 the palette colour of the node index. |
| `bool ShowInLegend { get; set; }` | `bool` | |
| `bool ShowLabels { get; set; }` | `bool` | Default True: every node shows **LabelFormat** right of it, left of it in the last column. |
| `string Title { get; set; }` | `string` | |
| `string ValueFormat { get; set; }` | `string` | FormatFloat mask of the value token and of the tooltip; empty (default) shows up to 2 decimals. |
| `bool Visible { get; set; }` | `bool` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `int AddLink(string aSource, string aTarget, double aValue, uint aColor)` | `int` | Adds the link, and a node for **aSource** and **aTarget** when **Nodes** has no node with that name. Thread safe; returns the link index. |
| `int AddNode(string aName, string aText, uint aColor)` | `int` | The node named **aName**, added when there is none. Thread safe; returns the node index. |
| `void AreaClick(TsgcChartHitInfo aHit)` | `void` | |
| `void BeginUpdate()` | `void` | Writes between **BeginUpdate** and the last **EndUpdate** repaint the chart once. |
| `void Changed()` | `void` | |
| `void Clear()` | `void` | Deletes every node and link. Thread safe. |
| `void Dispose()` | `void` | |
| `void Draw(TsgcUICanvas aCanvas, TsgcChartAxis aXAxis, TsgcChartAxis aYAxis, TsgcUIRect aPlot, double aScale)` | `void` | |
| `void DrawArea(TsgcUICanvas aCanvas, TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double aScale)` | `void` | |
| `void DrawLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIRect aRect, TsgcUIFontStyle aFont, double aScale)` | `void` | |
| `void DrawLegendSymbol(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | `void` | |
| `uint EffectiveColor()` | `uint` | |
| `void EndUpdate()` | `void` | |
| `bool GetDataCategories(TsgcChartAxis aAxis, TsgcChartStrings aList)` | `bool` | |
| `bool GetDataRange(ref double aXMin, ref double aXMax, ref double aYMin, ref double aYMax)` | `bool` | |
| `void GetPlotMargin(out double aXLow, out double aXHigh, out double aYLow, out double aYHigh)` | `void` | |
| `bool HitTestArea(TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` | |
| `bool HitTestPoint(TsgcUIRect aPlot, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` | |
| `int IndexOfNode(string aName)` | `int` | Index in **Nodes** of the node named **aName** (case sensitive), -1 when none. |
| `int LegendItemCount()` | `int` | |
| `string LegendText()` | `string` | |
| `int LinkAt(double X, double Y)` | `int` | |
| `void MeasureLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIFontStyle aFont, double aScale, out double aWidth, out double aHeight)` | `void` | |
| `int NodeAt(double X, double Y)` | `int` | Layout node or link at a point of the last render, -1 when none. |
| `uint NodeColor(int aNode)` | `uint` | The colour and the label of a layout node: its **Color**, else the palette colour; its **Text**, else its **Name**. |
| `string NodeText(int aNode)` | `string` | |
| `TsgcChartPlotMode PlotMode()` | [TsgcChartPlotMode](../types/TsgcChartPlotMode.md) | |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` | |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |

