# TsgcChartSparkline

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `bool AutoMax { get; set; }` | `bool` |
| `bool AutoMin { get; set; }` | `bool` |
| `uint BackgroundColor { get; set; }` | `uint` |
| `uint BandColor { get; set; }` | `uint` |
| `double BandHigh { get; set; }` | `double` |
| `double BandLow { get; set; }` | `double` |
| `int Count { get; }` | `int` |
| `uint HighColor { get; set; }` | `uint` |
| `int HoverIndex { get; set; }` | `int` |
| `double this[int Index] { get; set; }` | `double` |
| `TsgcChartSparklineKind Kind { get; set; }` | [TsgcChartSparklineKind](TsgcChartSparklineKind.md) |
| `uint LineColor { get; set; }` | `uint` |
| `double LineWidth { get; set; }` | `double` |
| `uint LowColor { get; set; }` | `uint` |
| `uint MarkerColor { get; set; }` | `uint` |
| `TsgcChartSparklineMarkers Markers { get; set; }` | [TsgcChartSparklineMarkers](TsgcChartSparklineMarkers.md) |
| `double MaxValue { get; set; }` | `double` |
| `double MinValue { get; set; }` | `double` |
| `uint NegativeColor { get; set; }` | `uint` |
| `TsgcChartNotifyEvent OnChange { get; set; }` | [TsgcChartNotifyEvent](TsgcChartNotifyEvent.md) |
| `uint ReferenceLineColor { get; set; }` | `uint` |
| `double ReferenceValue { get; set; }` | `double` |
| `bool ShowBand { get; set; }` | `bool` |
| `bool ShowReferenceLine { get; set; }` | `bool` |
| `bool ShowTooltips { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `string ValueFormat { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddValue(double aValue)` | `void` |
| `void Assign(TsgcChartSparkline aSource)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void EndUpdate()` | `void` |
| `int HitTest(double aX, double aY)` | `int` |
| `bool PointPosition(int aIndex, out double aX, out double aY)` | `bool` |
| `bool Range(out double aMin, out double aMax)` | `bool` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, double aScale)` | `void` |
| `uint ResolvedBackgroundColor()` | `uint` |
| `uint ResolvedLineColor()` | `uint` |
| `uint ResolvedNegativeColor()` | `uint` |
| `void SetValues(double[] aValues)` | `void` |
| `double[] ToArray()` | `double[]` |
| `string ToString()` | `string` |
| `string TooltipText(int aIndex)` | `string` |

