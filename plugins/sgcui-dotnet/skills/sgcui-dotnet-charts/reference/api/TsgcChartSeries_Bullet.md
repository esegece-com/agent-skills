# TsgcChartSeries_Bullet

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartSeries_Bullet (unit sgcCharts_Series_Bullet)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Bullet

**TsgcChartSeries_Bullet** draws bullet graphs (Stephen Few): one row per item, top to bottom, or one column per item, left to right, with **Orientation** `cboVertical`. A row shows the item **Text**, the qualitative bands as greys of the chart theme (the darkest band first, the poor range), a thinner measure bar for **Value** and a target marker across the bands at **Target**. A bullet series is a cell series, see Plot Areas.

The scale of an item runs from **Min** to **Max**; when **Max** is not above **Min** it is the round value above the largest of the value, the target and the band limits. **Bands** is a list of band limits separated by commas or semicolons, with `.` as decimal point (`50,75`). Limits outside the scale are ignored and **Max** closes the last band, so `50,75` on 0 to 100 gives the bands 0 to 50, 50 to 75 and 75 to 100; an empty list gives one band. The measure bar starts at 0 (at **Min** or **Max** when 0 lies outside the scale), the value and the target are clamped to the scale, and a value or target that is not finite is not drawn.

### TsgcChartBulletItem

| Property | Type | Description |
| --- | --- | --- |
| Text | string | Label of the row. |
| Value | Double | The measure, drawn as the bar. |
| Target | Double | The target, drawn as the marker. NaN draws no marker. |
| Bands | string | Band limits, separated by commas or semicolons, `.` as decimal point. |
| Min | Double | Start of the scale. Default 0. |
| Max | Double | End of the scale; not above **Min** (default 0) is automatic, the round value above the data. |
| Color | TsgcUIColor | Colour of the measure bar; 0 (default) is the series colour. |

### Live data, hit test and tooltip

Every render copies the items under the series lock, so **AddItem**, **SetValueAt**, **SetTargetAt**, **DeleteItem** and **ClearItems** can be called from any thread while the chart paints. Direct edits of the collection (the collection editor, `Items[i].Value :=`, streaming) are meant for the main thread. A hit covers the whole row (label, bands and scale): **Index** and **SubIndex** are the item index, **YValue** the value, **ZValue** the target and **Text** the item text. The tooltip is `text: value (target target)`, or `text: value` without a target.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AxisX { get; set; }` | `string` | |
| `string AxisY { get; set; }` | `string` | |
| `TsgcChartBidAskBand BidAskBand { get; set; }` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) | |
| `TsgcChart Chart { get; set; }` | `TsgcChart` | |
| `uint Color { get; set; }` | `uint` | Colour of the measure bar; 0 (default) is the series colour. |
| `TsgcChartDecimation Decimation { get; set; }` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | |
| `int DrawnCount { get; }` | `int` | Rows drawn by the last render, in item order. |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` | |
| `int Gap { get; set; }` | `int` | Space between two rows, device pixels at scale 1. Default 8. |
| `int Index { get; set; }` | `int` | |
| `TsgcChartBulletItems Items { get; set; }` | [TsgcChartBulletItems](../types/TsgcChartBulletItems.md) | The bullets, one **TsgcChartBulletItem** each, see below. |
| `TsgcUITextStyle LabelStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | Font of the item texts and of the tick labels; **Color** 0 is the theme text colour, muted for the tick labels. |
| `TsgcChartLastValueMarker LastValueMarker { get; set; }` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | |
| `int MeasurePercent { get; set; }` | `int` | Thickness of the measure bar, percent of the band thickness. Default 33. |
| `string Name { get; set; }` | `string` | |
| `TsgcChartBarOrientation Orientation { get; set; }` | [TsgcChartBarOrientation](../types/TsgcChartBarOrientation.md) | `cboHorizontal` (default): rows top to bottom, bars growing to the right. `cboVertical`: columns left to right, bars growing upwards. |
| `TsgcChartBulletScaleMode ScaleMode { get; set; }` | [TsgcChartBulletScaleMode](../types/TsgcChartBulletScaleMode.md) | `cbsPerRow` (default): every row has its own scale and tick labels. `cbsShared`: every row uses the scale from the lowest **Min** to the highest **Max**, with one set of tick labels, and the bands of every row are cut by that scale. |
| `bool ShowInLegend { get; set; }` | `bool` | |
| `bool ShowScale { get; set; }` | `bool` | Default True: tick marks and tick labels. |
| `uint TargetColor { get; set; }` | `uint` | Colour of the target marker; 0 (default) is the theme text colour. |
| `int TargetPercent { get; set; }` | `int` | Length of the target marker, percent of the band thickness. Default 70. |
| `int TargetWidth { get; set; }` | `int` | Width of the target marker, device pixels at scale 1. Default 3. |
| `string Title { get; set; }` | `string` | |
| `string ValueFormat { get; set; }` | `string` | FormatFloat mask of the tick labels and of the tooltip; empty (default) is automatic. |
| `bool Visible { get; set; }` | `bool` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `int AddItem(string aText, double aValue, double aTarget, string aBands)` | `int` | Appends an item and returns its index. The bands are a list (`'50,75'`) or an array of limits. |
| `int AddItem(string aText, double aValue, double aTarget, double[] aBands)` | `int` | Appends an item and returns its index. The bands are a list (`'50,75'`) or an array of limits. |
| `void AreaClick(TsgcChartHitInfo aHit)` | `void` | |
| `uint BandColor(int aBand, int aCount)` | `uint` | The colour of band **aBand** of **aCount** bands, the darkest first. |
| `void BeginUpdate()` | `void` | Writes between **BeginUpdate** and the last **EndUpdate** repaint the chart once. |
| `void Changed()` | `void` | |
| `void ClearItems()` | `void` | |
| `void DeleteItem(int aIndex)` | `void` | Removes one item or every item. |
| `void Dispose()` | `void` | |
| `void Draw(TsgcUICanvas aCanvas, TsgcChartAxis aXAxis, TsgcChartAxis aYAxis, TsgcUIRect aPlot, double aScale)` | `void` | |
| `void DrawArea(TsgcUICanvas aCanvas, TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double aScale)` | `void` | |
| `void DrawLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIRect aRect, TsgcUIFontStyle aFont, double aScale)` | `void` | |
| `void DrawLegendSymbol(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | `void` | |
| `TsgcChartBulletRow DrawnRows(int aPos)` | [TsgcChartBulletRow](../types/TsgcChartBulletRow.md) | Geometry of a drawn row: the item index, the scale, the band limits and the rectangles of the row, the bands, the measure bar, the label and the target marker, in device pixels. |
| `uint EffectiveColor()` | `uint` | |
| `void EndUpdate()` | `void` | |
| `bool GetDataCategories(TsgcChartAxis aAxis, TsgcChartStrings aList)` | `bool` | |
| `bool GetDataRange(ref double aXMin, ref double aXMax, ref double aYMin, ref double aYMax)` | `bool` | |
| `void GetPlotMargin(out double aXLow, out double aXHigh, out double aYLow, out double aYHigh)` | `void` | |
| `bool HitTestArea(TsgcUIRect aRect, TsgcChartSeries[] aSeries, int aCount, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` | |
| `bool HitTestPoint(TsgcUIRect aPlot, double X, double Y, ref TsgcChartHitInfo aHit)` | `bool` | |
| `int ItemCount()` | `int` | Number of items. |
| `int LegendItemCount()` | `int` | |
| `string LegendText()` | `string` | |
| `uint MeasureColor(int aIndex)` | `uint` | The measure bar colour of an item: its **Color**, else the series colour. |
| `void MeasureLegendItem(TsgcUICanvas aCanvas, int aItem, TsgcUIFontStyle aFont, double aScale, out double aWidth, out double aHeight)` | `void` | |
| `TsgcChartPlotMode PlotMode()` | [TsgcChartPlotMode](../types/TsgcChartPlotMode.md) | |
| `int RowAt(double X, double Y)` | `int` | Position of the drawn row at a point of the last render, -1 when none. |
| `void SetTargetAt(int aIndex, double aTarget)` | `void` | |
| `void SetValueAt(int aIndex, double aValue)` | `void` | New measure or target of an item. |
| `string TooltipText(TsgcChartHitInfo aHit)` | `string` | |
| `double ValueToPixel(int aPos, double aValue)` | `double` | The pixel of a value on the scale of drawn row **aPos** (X when horizontal, Y when vertical). |
| `TsgcChartAxis XAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |
| `TsgcChartAxis YAxis()` | [TsgcChartAxis](../types/TsgcChartAxis.md) | |

