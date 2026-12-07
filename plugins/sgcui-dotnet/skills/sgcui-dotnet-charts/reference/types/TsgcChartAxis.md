# TsgcChartAxis

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `bool Automatic { get; set; }` | `bool` |
| `TsgcChartAxisType AxisType { get; set; }` | [TsgcChartAxisType](TsgcChartAxisType.md) |
| `TsgcChartStrings Categories { get; set; }` | [TsgcChartStrings](TsgcChartStrings.md) |
| `TsgcChartAxes Collection { get; }` | [TsgcChartAxes](TsgcChartAxes.md) |
| `TsgcChartDateTimeUnit DateTimeUnit { get; }` | [TsgcChartDateTimeUnit](TsgcChartDateTimeUnit.md) |
| `string DisplayName { get; }` | `string` |
| `CultureInfo FormatCulture { get; }` | `CultureInfo` |
| `uint GridColor { get; set; }` | `uint` |
| `bool GridVisible { get; set; }` | `bool` |
| `int Index { get; }` | `int` |
| `bool Inverted { get; set; }` | `bool` |
| `string LabelFormat { get; set; }` | `string` |
| `TsgcUITextStyle LabelStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `uint LineColor { get; set; }` | `uint` |
| `double Maximum { get; set; }` | `double` |
| `double MinTickSpacing { get; set; }` | `double` |
| `double Minimum { get; set; }` | `double` |
| `string Name { get; set; }` | `string` |
| `string Pane { get; set; }` | `string` |
| `TsgcChartAxisPosition Position { get; set; }` | [TsgcChartAxisPosition](TsgcChartAxisPosition.md) |
| `double Step { get; }` | `double` |
| `int TickCount { get; }` | `int` |
| `double TickLength { get; set; }` | `double` |
| `string Title { get; set; }` | `string` |
| `TsgcUITextStyle TitleStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `bool Visible { get; set; }` | `bool` |
| `double VisibleMax { get; }` | `double` |
| `double VisibleMin { get; }` | `double` |
| `bool Zoomed { get; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void Calculate(TsgcUICanvas aCanvas, double aPixelLength, double aScale)` | `void` |
| `void ClearDataCategories()` | `void` |
| `void ClearDataRange()` | `void` |
| `void Draw(TsgcUICanvas aCanvas, TsgcUIRect aAxisRect, TsgcUIRect aPlotRect, double aScale)` | `void` |
| `void Draw(TsgcUICanvas aCanvas, TsgcUIRect aAxisRect, TsgcUIRect aPlotRect, TsgcUIRect aBounds, double aScale)` | `void` |
| `void DrawGrid(TsgcUICanvas aCanvas, TsgcUIRect aPlotRect, double aScale)` | `void` |
| `bool IsHorizontal()` | `bool` |
| `double MeasureSize(TsgcUICanvas aCanvas, double aScale)` | `double` |
| `double PixelToValue(double aPixel, double aStart, double aLength)` | `double` |
| `void ResetZoom()` | `void` |
| `void SetDataCategories(TsgcChartStrings aList)` | `void` |
| `void SetDataMargin(double aLow, double aHigh)` | `void` |
| `void SetDataRange(double aMin, double aMax, bool aExact)` | `void` |
| `string TickLabel(int Index)` | `string` |
| `double TickValue(int Index)` | `double` |
| `double ValueToPixel(double aValue, double aStart, double aLength)` | `double` |
| `void ZoomRange(double aMin, double aMax)` | `void` |

