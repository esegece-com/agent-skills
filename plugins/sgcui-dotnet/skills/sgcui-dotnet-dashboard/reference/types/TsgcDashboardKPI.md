# TsgcDashboardKPI

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard

## Overview

**Unit:** sgcDashboard_KPI

**TsgcDashboardKPI** is the framework neutral model and renderer of a KPI card: a title, a big value, an optional icon, a trend arrow with its text, a footer text and a sparkline of the last MaxPoints values. **Render** paints the card on any sgcUICore canvas, so the same code draws TsgcVCLKPICard, TsgcFMXKPICard and the headless PNG and SVG images. It builds on every platform, Linux64 included.

AddValue and ClearValues may be called from any thread, the values are guarded by a lock, and OnChange is then called from that thread. Every other property is meant to be set from the main thread.

### Example: a lower is better KPI

For a "Failed tests" card a falling value is good news, so the down arrow must be green. The arrow still points down, only the colour changes.

```csharp
using esegece.sgcDashboard;

TsgcDashboardKPI oKPI = new TsgcDashboardKPI();
oKPI.Title = "Failed tests";
oKPI.Value = "3";
oKPI.Trend = TsgcDashboardKPITrend.ktDown;
oKPI.TrendValue = "-5";
// fewer failures is good news: the down arrow is painted green
oKPI.TrendPolarity = TsgcDashboardKPITrendPolarity.ktpLowerIsBetter;
oKPI.SaveToSVG("failed_tests.svg", 320, 160);
```

The WinForms, WPF and Avalonia cards (TsgcWinFormsKPICard, TsgcWpfKPICard and TsgcAvaloniaKPICard) have the same TrendPolarity property. On WPF and Avalonia it is backed by TrendPolarityProperty, so it can be bound or set in XAML.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | $AARRGGBB colour of the icon circle and the sparkline. 0 (default) uses the accent colour of the theme. |
| `string FooterText { get; set; }` | `string` | Small text at the bottom of the card. |
| `string Icon { get; set; }` | `string` | A short text glyph drawn in an accent circle, for example '$' or '%'. Empty draws no icon. |
| `int MaxPoints { get; set; }` | `int` | Number of values the sparkline keeps. Default 50. The oldest value is dropped when a new one arrives. |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | A property or the sparkline changed. Called in the thread that made the change. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) | utDefault (default, follows the application theme), utLight or utDark. Inside a dashboard tile the tile sets it. |
| `string Title { get; set; }` | `string` | Caption at the top of the card. |
| `TsgcDashboardKPITrend Trend { get; set; }` | [TsgcDashboardKPITrend](TsgcDashboardKPITrend.md) | ktNone (default), ktUp, ktDown or ktNeutral. Draws the trend arrow, up or down as Trend says. Its colour comes from TrendPolarity: with the default polarity, green for up and red for down. |
| `TsgcDashboardKPITrendPolarity TrendPolarity { get; set; }` | [TsgcDashboardKPITrendPolarity](TsgcDashboardKPITrendPolarity.md) | Which trend direction is good news. ktpHigherIsBetter (default) paints an up trend green and a down trend red, for sales or uptime. ktpLowerIsBetter paints a down trend green and an up trend red, for failed tests, error rate, latency or cost. ktpNeutral paints every trend in the muted text colour. A ktNeutral trend is always muted. |
| `string TrendValue { get; set; }` | `string` | Text next to the trend arrow, for example '+4.2 %'. |
| `string Value { get; set; }` | `string` | The big figure of the card, already formatted. |
| `int ValueCount { get; }` | `int` | Number of sparkline values. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddValue(double aValue)` | `void` | Adds a value to the sparkline. Thread-safe. NaN and infinite values are ignored. |
| `void Assign(TsgcDashboardKPI Source)` | `void` | Copies the properties and the sparkline values of another TsgcDashboardKPI. |
| `void ClearValues()` | `void` | Removes every sparkline value. |
| `double[] GetValueArray()` | `double[]` | A copy of the sparkline values, oldest first. |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` | Paints the card on aCanvas, aWidth by aHeight device pixels. aScale is the HiDPI factor applied to every size. |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` | Renders the card to an SVG file. An overload writes to a TStream. |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` | Renders the card to an SVG file. An overload writes to a TStream. |
| `double Values(int Index)` | `double` | One sparkline value, oldest first. |

