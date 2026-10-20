# TsgcChartColorScale

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `bool Automatic { get; set; }` | `bool` |
| `uint MaxColor { get; set; }` | `uint` |
| `double Maximum { get; set; }` | `double` |
| `uint MidColor { get; set; }` | `uint` |
| `uint MinColor { get; set; }` | `uint` |
| `double Minimum { get; set; }` | `double` |
| `uint NullColor { get; set; }` | `uint` |
| `TsgcChartNotifyEvent OnChange { get; set; }` | [TsgcChartNotifyEvent](TsgcChartNotifyEvent.md) |
| `double RangeMax { get; }` | `double` |
| `double RangeMin { get; }` | `double` |
| `int Steps { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `uint ColorOf(double aValue)` | `uint` |
| `void DrawBar(TsgcUICanvas aCanvas, double aLeft, double aTop, double aRight, double aBottom, bool aVertical)` | `void` |
| `void DrawColorBar(TsgcUICanvas aCanvas, TsgcUIRect aRect, TsgcUIFontStyle aFont, double aScale, bool aVertical, string aMinText, string aMaxText)` | `void` |
| `int IndexOf(double aValue)` | `int` |
| `bool IsMaximumStored()` | `bool` |
| `bool IsMinimumStored()` | `bool` |
| `uint LUT(int aIndex)` | `uint` |
| `void MeasureColorBar(TsgcUICanvas aCanvas, TsgcUIFontStyle aFont, double aScale, bool aVertical, string aMinText, string aMaxText, out double aWidth, out double aHeight)` | `void` |
| `void Prepare(uint aDefaultMinColor, uint aDefaultMaxColor, double aDataMin, double aDataMax)` | `void` |

