# TsgcDashboardKPI

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `string FooterText { get; set; }` | `string` |
| `string Icon { get; set; }` | `string` |
| `int MaxPoints { get; set; }` | `int` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `string Title { get; set; }` | `string` |
| `TsgcDashboardKPITrend Trend { get; set; }` | [TsgcDashboardKPITrend](TsgcDashboardKPITrend.md) |
| `TsgcDashboardKPITrendPolarity TrendPolarity { get; set; }` | [TsgcDashboardKPITrendPolarity](TsgcDashboardKPITrendPolarity.md) |
| `string TrendValue { get; set; }` | `string` |
| `string Value { get; set; }` | `string` |
| `int ValueCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddValue(double aValue)` | `void` |
| `void Assign(TsgcDashboardKPI Source)` | `void` |
| `void ClearValues()` | `void` |
| `double[] GetValueArray()` | `double[]` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `double Values(int Index)` | `double` |

