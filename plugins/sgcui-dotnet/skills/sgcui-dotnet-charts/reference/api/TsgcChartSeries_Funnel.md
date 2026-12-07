# TsgcChartSeries_Funnel

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Funnel (unit sgcCharts_Series_Funnel)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Funnel

**TsgcChartSeries_Funnel** draws the stages of a process, such as a sales pipeline, as a funnel that narrows down to a neck. It is a category series (see the category series methods of the pie topic): each item of **Stages** is one stage, top to bottom in collection order. A funnel is a cell series, see Plot Areas.

### Hit test, tooltip and legend

A hit on a stage or its outside label fills **Index** and **SubIndex** with the collection index, **YValue** with the value, **Percent** with the share of the first stage and **Text** with the stage text. The tooltip reads `{text}: {value} ({percent})`. The legend shows one entry per drawn stage.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AxisX { get; set; }` | `string` | |
| `string AxisY { get; set; }` | `string` | |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) | |
| `uint BorderColor { get; set; }` | `uint` | 0 (default) uses the chart background colour. |
| `double BorderWidth { get; set; }` | `double` | Default 1. |
| `double CenterX { get; }` | `double` | The horizontal centre, the bounding rectangle of the shape, the top of the neck and its width. |
| `TsgcChart Chart { get; set; }` | `TsgcChart` | |
| `uint Color { get; set; }` | `uint` | |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | |
| `int DrawnCount { get; }` | `int` | Number of drawn stages. |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` | |
| `TsgcUIRect FunnelRect { get; }` | [TsgcUIRect](../types/TsgcUIRect.md) | The horizontal centre, the bounding rectangle of the shape, the top of the neck and its width. |
| `int Gap { get; set; }` | `int` | Space between two stages, device pixels at scale 1. Default 2. |
| `int Index { get; set; }` | `int` | |
| `TsgcChartCategoryItems Items { get; }` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | |
| `string LabelFormat { get; set; }` | `string` | Default `{text}: {value} ({percent})`. Tokens are written as a name between curly braces: `{text}`, `{value}` and `{percent}` (share of the first stage) and `{previous}` (share of the stage above, 100% for the first). |
| `TsgcUITextStyle LabelStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | **Color** 0 uses the theme text colour outside the funnel, and white or dark text, chosen by the stage colour, inside it. |
| `TsgcChartSliceLabels Labels { get; set; }` | [TsgcChartSliceLabels](../types/TsgcChartSliceLabels.md) | `cslOutside` (default) draws a column on the right with leader lines in the stage colour; `cslInside`, `cslAuto` and `cslNone` work as on the pie. |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | |
| `string Name { get; set; }` | `string` | |
| `double NeckHeightPercent { get; set; }` | `double` | Height of the neck, percent of the funnel height. Default 25. |
| `double NeckTop { get; }` | `double` | The horizontal centre, the bounding rectangle of the shape, the top of the neck and its width. |
| `double NeckWidth { get; }` | `double` | The horizontal centre, the bounding rectangle of the shape, the top of the neck and its width. |
| `double NeckWidthPercent { get; set; }` | `double` | Width of the neck, percent of the funnel width. Default 30. |
| `int PercentDecimals { get; set; }` | `int` | Default 1. |
| `bool ProportionalHeight { get; set; }` | `bool` | False (default): equal stage heights. True: heights by value. |
| `bool ShowInLegend { get; set; }` | `bool` | |
| `TsgcChartCategoryItems Stages { get; set; }` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | The stages, top to bottom. |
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
| `TsgcChartFunnelStage DrawnStages(int aPos)` | [TsgcChartFunnelStage](../types/TsgcChartFunnelStage.md) | A drawn stage, top to bottom: **Index** (collection index), **Value**, **Percent** (of the first stage), **Previous** (of the stage above), **Top**, **Bottom**, the half widths, the label place and box, and the leader line points. |
| `uint EffectiveColor()` | `uint` | |
| `void EndReload()` | `void` | |
| `void EndUpdate()` | `void` | |
| `bool GetDataCategories(TsgcChartAxis aAxis, TsgcChartStrings aList)` | `bool` | |
| `bool GetDataRange(ref double aXMin, ref double aXMax, ref double aYMin, ref double aYMax)` | `bool` | |
| `void GetPlotMargin(out double aXLow, out double aXHigh, out double aYLow, out double aYHigh)` | `void` | |
| `void GetSnapshot(TsgcChartCategorySnapshot aSnap)` | `void` | |
| `double HalfWidthAt(double aY)` | `double` | Half width of the shape at **aY**; 0 above or below the funnel. |
| `bool HitTestArea(TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` | |
| `bool HitTestPoint(TsgcUIRect aPlot, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` | |
| `int IndexOfText(string aText)` | `int` | |
| `int ItemCount()` | `int` | |
| `int LegendItemCount()` | `int` | |
| `string LegendText()` | `string` | |
| `void MeasureLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIFontStyle aFont, double aScale, out double aWidth, out double aHeight)` | `void` | |
| `TsgcChartPlotMode PlotMode()` | [TsgcChartPlotMode](../types/TsgcChartPlotMode.md) | |
| `int SetValue(string aText, double aValue)` | `int` | |
| `void SetValueAt(int aIndex, double aValue)` | `void` | |
| `int StageAt(double X, double Y)` | `int` | Position of the drawn stage (or its outside label) at **X, Y**, -1 when none. |
| `uint StageColor(int aIndex)` | `uint` | The colour stage **aIndex** is drawn with: its **Color**, else the chart palette colour of **aIndex**. |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` | |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |

