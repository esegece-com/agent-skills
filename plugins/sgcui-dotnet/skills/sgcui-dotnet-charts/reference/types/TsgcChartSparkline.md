# TsgcChartSparkline

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Overview

**Unit:** sgcCharts_Sparkline

A sparkline is a word sized chart with no axes, no legend and no title: a row of values drawn as a line, an area, columns or win / loss bars, small enough to sit next to a label, in a table row or on a dashboard tile. **TsgcChartSparkline** is the framework neutral model and painter of the standalone sparkline controls TsgcVCLSparkline (VCL) and TsgcFMXSparkline (FireMonkey): it holds the values and the options, and paints them on any **TsgcUICanvas**, raster and SVG alike. Each control owns one and publishes it as its **Sparkline** property, so every option below is set in the Object Inspector under **Sparkline**. The model can also be used alone, for example to render a sparkline into a PNG file with no window.

The sparkline draws with the look of the sparklines of sgcGrid cells and sgcDashboard KPI cards: a line width of 1.5 DIPs, point dots of 2.5 DIPs, a translucent area gradient and a column gap of 25% of the slot. It needs neither of those products. It is part of every sgcCharts edition, Community included.

### Kinds

| Kind | Description |
| --- | --- |
| cskLine | Default. A polyline through the values. |
| cskArea | The line with a translucent gradient fill below it. |
| cskColumn | One column per value, up from the zero line for a positive value and down for a negative one, in **NegativeColor**. The automatic range always includes zero, so the columns compare magnitudes. A value on the zero line keeps a 1 pixel bar. |
| cskWinLoss | One bar per value of the same height: a positive value fills the upper half, a negative value the lower half in **NegativeColor**, and zero draws nothing. The band and the reference line are not drawn in this kind. |

### Gaps

A NaN or infinite value is a gap: the line and the area break there, a column or a win / loss bar is not drawn, and the range and the markers ignore it. **IsValidValue** tells whether a value is drawn. Pass `NaN` (unit Math) for a missing sample to keep the position of the next values.

### Range

With **AutoMin** and **AutoMax** (both True by default) the vertical range goes from the lowest to the highest valid value, and includes the band and the reference line when they are shown. Set either to False to use **MinValue** or **MaxValue** instead, for example to compare several sparklines on the same scale. A value outside a fixed range is drawn on the edge. **Range** returns the effective range without a render.

### Markers

**Markers** is a set that highlights points: a dot on a line or an area, a recoloured bar on columns and win / loss. When a point matches several markers, the later rule in this list wins: negative, first and last, low, high.

| Marker | Point | Colour |
| --- | --- | --- |
| csmNegative | Every value below zero. | NegativeColor |
| csmFirst | The first valid value. | MarkerColor |
| csmLast | The last valid value. This is the default (`[csmLast]`). | MarkerColor |
| csmLow | The first lowest valid value. | LowColor |
| csmHigh | The first highest valid value. | HighColor |

### Band and reference line

With **ShowBand**, a translucent band fills the whole width between **BandLow** and **BandHigh**, behind the values: a normal range, a comfort zone or a tolerance. With **ShowReferenceLine**, a dashed horizontal line marks **ReferenceValue**: a target, an average or yesterday's close. Both are drawn for every kind except `cskWinLoss`.

### Colours and theme

A colour property of 0 (the default) takes its colour from **Theme**; utDefault follows the application theme of sgcUICore, so the sparkline switches between light and dark with the rest of the application. A colour other than 0 is an ARGB **TsgcUIColor**, for example `sgcUIARGB($FF, $2E, $7D, $32)`.

| Property | When 0 |
| --- | --- |
| LineColor | The accent colour of the theme. It is the colour of the line, the area, the positive columns and the win bars. |
| NegativeColor | The error colour of the theme, for negative columns, loss bars and csmNegative markers. |
| BackgroundColor | The background colour of the theme. |
| BandColor | The accent colour of the theme, translucent. |
| ReferenceLineColor | The muted text colour of the theme. |
| MarkerColor | The line colour. |
| HighColor | The marker colour. |
| LowColor | The negative colour. |

**ResolvedLineColor**, **ResolvedNegativeColor** and **ResolvedBackgroundColor** return the colours actually used, after the theme and the overrides.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool AutoMax { get; set; }` | `bool` | Default True: the range follows the values. False uses MinValue or MaxValue. |
| `bool AutoMin { get; set; }` | `bool` | Default True: the range follows the values. False uses MinValue or MaxValue. |
| `uint BackgroundColor { get; set; }` | `uint` | Default 0, the theme colour. See **Colours and theme** above. |
| `uint BandColor { get; set; }` | `uint` | Default 0, the theme colour. See **Colours and theme** above. |
| `double BandHigh { get; set; }` | `double` | The limits of the band, in values. Their order does not matter. Default 0. |
| `double BandLow { get; set; }` | `double` | The limits of the band, in values. Their order does not matter. Default 0. |
| `int Count { get; }` | `int` | Number of values, gaps included. |
| `uint HighColor { get; set; }` | `uint` | Default 0, the theme colour. See **Colours and theme** above. |
| `int HoverIndex { get; set; }` | `int` | The point under the mouse, -1 for none. The controls set it; RenderOverlay draws it. |
| `double this[int Index] { get; set; }` | `double` | |
| `TsgcChartSparklineKind Kind { get; set; }` | [TsgcChartSparklineKind](TsgcChartSparklineKind.md) | `cskLine` (default), `cskArea`, `cskColumn` or `cskWinLoss`. See **Kinds** above. |
| `uint LineColor { get; set; }` | `uint` | Default 0, the theme colour. See **Colours and theme** above. |
| `double LineWidth { get; set; }` | `double` | Width of the line in DIPs. Default 1.5. |
| `uint LowColor { get; set; }` | `uint` | Default 0, the theme colour. See **Colours and theme** above. |
| `uint MarkerColor { get; set; }` | `uint` | Default 0, the theme colour. See **Colours and theme** above. |
| `TsgcChartSparklineMarkers Markers { get; set; }` | [TsgcChartSparklineMarkers](TsgcChartSparklineMarkers.md) | Set of `csmFirst`, `csmLast`, `csmHigh`, `csmLow` and `csmNegative`. Default `[csmLast]`. |
| `double MaxValue { get; set; }` | `double` | The fixed bottom and top of the range, used while AutoMin or AutoMax is False. Default 0. |
| `double MinValue { get; set; }` | `double` | The fixed bottom and top of the range, used while AutoMin or AutoMax is False. Default 0. |
| `uint NegativeColor { get; set; }` | `uint` | Default 0, the theme colour. See **Colours and theme** above. |
| `TsgcChartNotifyEvent OnChange { get; set; }` | [TsgcChartNotifyEvent](TsgcChartNotifyEvent.md) | Fires after every change of the values or the options. The controls use it to repaint; handle **OnChange** of the control instead. |
| `uint ReferenceLineColor { get; set; }` | `uint` | Default 0, the theme colour. See **Colours and theme** above. |
| `double ReferenceValue { get; set; }` | `double` | The value of the reference line. Default 0. |
| `bool ShowBand { get; set; }` | `bool` | Default False. Draws the band between BandLow and BandHigh. |
| `bool ShowReferenceLine { get; set; }` | `bool` | Default False. Draws the dashed line at ReferenceValue. |
| `bool ShowTooltips { get; set; }` | `bool` | Default True. The control draws a dot and the value of the point under the mouse. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) | Default utDefault, the application theme. utLight, utDark, utHighContrast and utCustom pick a fixed theme. |
| `string ValueFormat { get; set; }` | `string` | The FormatFloat format of the tooltip value. Default `0.##`. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddValue(double aValue)` | `void` | Appends one value. |
| `void Assign(TsgcChartSparkline aSource)` | `void` | Copies the values and the options of another TsgcChartSparkline. |
| `void BeginUpdate()` | `void` | Group several changes: OnChange fires once, at the last EndUpdate. |
| `void Clear()` | `void` | Removes all the values. |
| `void EndUpdate()` | `void` | |
| `int HitTest(double aX, double aY)` | `int` | Index of the valid point nearest to aX, in device pixels of the last render. -1 outside the sparkline, without a valid value or before the first render. |
| `bool PointPosition(int aIndex, out double aX, out double aY)` | `bool` | Device position of point aIndex in the last render (for columns, the top of the bar). False for an invalid index or value. |
| `bool Range(out double aMin, out double aMax)` | `bool` | The effective range, automatic or fixed, of the current values. False when there is no valid value. Does not need a render. |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` | Paints the background, the band, the reference line, the values and the markers in aWidth x aHeight device pixels from the canvas origin. aScale is PPI / 96. |
| `void RenderOverlay(TsgcUICanvas aCanvas, double aScale)` | `void` | Paints the hover dot and the tooltip of HoverIndex over the last render. Nothing while HoverIndex is -1 or ShowTooltips is False. |
| `uint ResolvedBackgroundColor()` | `uint` | |
| `uint ResolvedLineColor()` | `uint` | The theme colours resolved with the overrides. |
| `uint ResolvedNegativeColor()` | `uint` | |
| `void SetValues(double[] aValues)` | `void` | Replaces all the values with a copy of the array. |
| `double[] ToArray()` | `double[]` | |
| `string ToString()` | `string` | |
| `string TooltipText(int aIndex)` | `string` | The value of point aIndex formatted with ValueFormat, an empty string when invalid. |

