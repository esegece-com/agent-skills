# TsgcChartSeries_Pie

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Pie (unit sgcCharts_Series_Pie)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Pie

**TsgcChartSeries_Pie** draws a pie or, with **InnerRadiusPercent** above 0, a donut. It descends from **TsgcChartSeries_Category** (unit `sgcCharts_Series_Category`), the base of every series that holds named values: one item per slice, kept in the **Slices** collection, which is also the design time editor and a thread-safe store for live data. A pie is a cell series: it gets its own cell of the plot area and draws no axes, see Plot Areas.

### Labels

**cslInside** centres each label in its slice. **cslOutside** places the labels in two columns, left and right of the pie, joined to their slices by leader lines; the labels of a column are spread so that they never overlap. **cslAuto** draws a label inside when it fits the chord and the ring thickness, and outside otherwise. A label that is wider than its room is shortened to fit.

### Hit test, tooltip and legend

A hit on a slice fills **Index** and **SubIndex** with the collection index (**CS_CHART_OTHERS_INDEX**, -2, for the Others slice), **YValue** with the value, **Percent** with the share and **Text** with the slice text. The tooltip reads `{text}: {value} ({percent})`. The legend shows one entry per drawn slice, Others last. See TsgcChartInteraction.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AxisX { get; set; }` | `string` | |
| `string AxisY { get; set; }` | `string` | |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) | |
| `uint BorderColor { get; set; }` | `uint` | Colour of the slice borders; 0 (default) uses the chart background colour. |
| `double BorderWidth { get; set; }` | `double` | Width of the slice borders. Default 1. |
| `TsgcChart Chart { get; set; }` | `TsgcChart` | |
| `bool Clockwise { get; set; }` | `bool` | Default True. |
| `uint Color { get; set; }` | `uint` | |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | |
| `int ExplodeOffset { get; set; }` | `int` | Distance an exploded slice is pulled out, in device pixels at scale 1. Default 10. |
| `bool ExplodeOnClick { get; set; }` | `bool` | Default False. When True, a click on a slice toggles its **Exploded** flag (**OthersExploded** for the Others slice). |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` | |
| `int Index { get; set; }` | `int` | |
| `double InnerRadiusPercent { get; set; }` | `double` | 0 (default) draws a pie; up to 90 draws a donut ring whose hole is this percent of the radius. |
| `TsgcChartCategoryItems Items { get; }` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | |
| `string LabelFormat { get; set; }` | `string` | Default `{text} ({percent})`. Tokens are written as a name between curly braces: `{text}`, `{value}` and `{percent}`. |
| `TsgcUITextStyle LabelStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | Font of the labels. **Color** 0 uses the theme text colour outside the pie, and white or dark text, chosen by the slice colour, inside it. |
| `TsgcChartSliceLabels Labels { get; set; }` | [TsgcChartSliceLabels](../types/TsgcChartSliceLabels.md) | `cslNone`, `cslInside`, `cslOutside` (default) or `cslAuto`. See Labels below. |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | |
| `uint LeaderLineColor { get; set; }` | `uint` | Colour of the leader lines of outside labels; 0 (default) uses the slice colour. |
| `string Name { get; set; }` | `string` | |
| `uint OthersColor { get; set; }` | `uint` | Colour of the Others slice; 0 (default) uses the muted text colour of the theme. |
| `bool OthersExploded { get; set; }` | `bool` | The Others slice is pulled out of the pie. |
| `string OthersText { get; set; }` | `string` | Text of the Others slice. Default `Others`. |
| `double OthersThreshold { get; set; }` | `double` | A percent, 0 (default) is off. The slices below it are merged into one Others slice, drawn last, when at least two qualify. |
| `int PercentDecimals { get; set; }` | `int` | Decimals of the percent token. Default 1. |
| `bool ShowInLegend { get; set; }` | `bool` | |
| `TsgcChartCategoryItems Slices { get; set; }` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | The slices, one **TsgcChartPieSlice** each (**Text**, **Value**, **Color** and **Exploded**). Slice colours follow the collection index, so a slice keeps its colour under live data. |
| `double StartAngle { get; set; }` | `double` | Angle of the first slice edge in degrees, 0 (default) is 12 o'clock. |
| `string Title { get; set; }` | `string` | |
| `double Total { get; }` | `double` | Sum of the drawn values of the last render. |
| `string ValueFormat { get; set; }` | `string` | FormatFloat mask of the value token; empty (default) shows up to 2 decimals. |
| `bool Visible { get; set; }` | `bool` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `int AddItem(string aText, double aValue, uint aColor)` | `int` | Appends an item, also when the text is already used. Returns its index. |
| `void AreaClick(TsgcChartHitInfo aHit)` | `void` | |
| `void BeginReload()` | `void` | Mark and sweep: the last **EndReload** deletes the items that were not written since the first **BeginReload**, so a reload keeps the colours and flags of the items that remain. It is also an update, with one repaint at the end. |
| `void BeginUpdate()` | `void` | The writes between them repaint the chart once, at the last **EndUpdate**. |
| `void Changed()` | `void` | |
| `void ClearItems()` | `void` | Deletes every item. |
| `void DeleteItem(int aIndex)` | `void` | Deletes one item. |
| `void Dispose()` | `void` | |
| `void Draw(TsgcUICanvas aCanvas, TsgcChartAxis aXAxis, TsgcChartAxis aYAxis, TsgcUIRect aPlot, double aScale)` | `void` | |
| `void DrawArea(TsgcUICanvas aCanvas, TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double aScale)` | `void` | |
| `void DrawLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIRect aRect, TsgcUIFontStyle aFont, double aScale)` | `void` | |
| `void DrawLegendSymbol(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | `void` | |
| `uint EffectiveColor()` | `uint` | |
| `void EndReload()` | `void` | Mark and sweep: the last **EndReload** deletes the items that were not written since the first **BeginReload**, so a reload keeps the colours and flags of the items that remain. It is also an update, with one repaint at the end. |
| `void EndUpdate()` | `void` | The writes between them repaint the chart once, at the last **EndUpdate**. |
| `bool GetDataCategories(TsgcChartAxis aAxis, TsgcChartStrings aList)` | `bool` | |
| `bool GetDataRange(ref double aXMin, ref double aXMax, ref double aYMin, ref double aYMax)` | `bool` | |
| `void GetPlotMargin(out double aXLow, out double aXHigh, out double aYLow, out double aYHigh)` | `void` | |
| `void GetSnapshot(TsgcChartCategorySnapshot aSnap)` | `void` | Copies the items into **aSnap** under the lock when they changed since the last copy. |
| `bool HitTestArea(TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` | |
| `bool HitTestPoint(TsgcUIRect aPlot, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` | |
| `int IndexOfText(string aText)` | `int` | Index of the first item with this text (case sensitive), -1 when none. |
| `int ItemCount()` | `int` | Number of items. |
| `int LegendItemCount()` | `int` | |
| `string LegendText()` | `string` | |
| `void MeasureLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIFontStyle aFont, double aScale, out double aWidth, out double aHeight)` | `void` | |
| `TsgcChartPlotMode PlotMode()` | [TsgcChartPlotMode](../types/TsgcChartPlotMode.md) | |
| `int SetValue(string aText, double aValue)` | `int` | Sets the value of the first item with this text (case sensitive), or appends a new item. Returns the item index. The latest value of a text wins; values are never accumulated. |
| `void SetValueAt(int aIndex, double aValue)` | `void` | Sets the value of the item at **aIndex**, appending items with empty texts and value 0 up to **aIndex** when the collection is shorter. |
| `uint SliceColor(int aIndex)` | `uint` | The colour slice **aIndex** (a collection index, or **CS_CHART_OTHERS_INDEX**) is drawn with: its **Color**, else the chart palette colour of **aIndex**. The Others slice uses **OthersColor**, else the muted text colour of the theme. |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` | |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |

