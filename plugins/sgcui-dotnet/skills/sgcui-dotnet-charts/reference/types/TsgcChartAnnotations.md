# TsgcChartAnnotations

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcChartAnnotation this[int Index] { get; set; }` | [TsgcChartAnnotation](TsgcChartAnnotation.md) |
| `TsgcChartNotifyEvent OnChange { get; set; }` | [TsgcChartNotifyEvent](TsgcChartNotifyEvent.md) |
| `object Owner { get; }` | `object` |
| `uint ThemeBoxColor { get; }` | `uint` |
| `uint ThemeColor { get; }` | `uint` |
| `uint ThemeFillColor { get; }` | `uint` |
| `uint ThemeTextColor { get; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcChartAnnotation Add()` | [TsgcChartAnnotation](TsgcChartAnnotation.md) |
| `bool AnchorPixels(int aIndex, out double aX1, out double aY1, out double aX2, out double aY2, out TsgcUIRect aPlot)` | `bool` |
| `void ApplyThemeColors(uint aColor, uint aFillColor, uint aBoxColor, uint aTextColor)` | `void` |
| `void Assign(TsgcChartAnnotations Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int Index)` | `void` |
| `void Draw(TsgcUICanvas aCanvas, double aScale)` | `void` |
| `void EndUpdate()` | `void` |
| `int IndexOf(TsgcChartAnnotation aItem)` | `int` |

