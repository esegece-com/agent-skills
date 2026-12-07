# TsgcChartRangeSelector

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `string Axis { get; set; }` | `string` |
| `bool Dragging { get; }` | `bool` |
| `bool FollowLatest { get; set; }` | `bool` |
| `bool HasData { get; }` | `bool` |
| `int Height { get; set; }` | `int` |
| `int MaskOpacity { get; set; }` | `int` |
| `double MinWindow { get; set; }` | `double` |
| `TsgcChartNotifyEvent OnChange { get; set; }` | [TsgcChartNotifyEvent](TsgcChartNotifyEvent.md) |
| `TsgcChartStrings Series { get; set; }` | [TsgcChartStrings](TsgcChartStrings.md) |
| `TsgcChartRangeSeriesMode SeriesMode { get; set; }` | [TsgcChartRangeSeriesMode](TsgcChartRangeSeriesMode.md) |
| `TsgcUIRect StripRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `bool Visible { get; set; }` | `bool` |
| `uint WindowColor { get; set; }` | `uint` |
| `TsgcUIRect WindowRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcChartRangeSelector Source)` | `void` |
| `bool BeginDrag(double X, double Y)` | `bool` |
| `void DragTo(double X)` | `void` |
| `void Draw(TsgcUICanvas aCanvas, TsgcUIRect aPlot, double aScale)` | `void` |
| `void EndDrag()` | `void` |
| `TsgcChartRangeHit HitTest(double X, double Y)` | [TsgcChartRangeHit](TsgcChartRangeHit.md) |
| `double PixelToValue(double aPixel)` | `double` |
| `void Prepare()` | `void` |
| `void Reserve(ref TsgcUIRect aInner, double aScale)` | `void` |
| `TsgcChartAxis ResolveAxis()` | [TsgcChartAxis](TsgcChartAxis.md) |
| `void SetWindow(double aMin, double aMax)` | `void` |
| `double ValueToPixel(double aValue)` | `double` |

