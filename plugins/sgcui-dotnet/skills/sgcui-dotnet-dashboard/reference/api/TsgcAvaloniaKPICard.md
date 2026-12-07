# TsgcAvaloniaKPICard

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Avalonia
host: Avalonia
delphi: TsgcVCLKPICard, TsgcFMXKPICard (unit sgcDashboard_KPI_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboard_KPI_VCL

**TsgcVCLKPICard** is the VCL KPI card, Windows only. The control owns a TsgcDashboardKPI, publishes its properties and paints it through the sgcUICore VCL control base. A change only schedules a new frame, so AddValue may be called from any thread and the card repaints on the main thread, at most MaxFPS times per second.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaKPICard x:Name="AvaloniaKPICard1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcAvaloniaKPICard` |
| `FooterTextProperty` | `string` | `TsgcAvaloniaKPICard` |
| `IconProperty` | `string` | `TsgcAvaloniaKPICard` |
| `MaxPointsProperty` | `int` | `TsgcAvaloniaKPICard` |
| `TitleProperty` | `string` | `TsgcAvaloniaKPICard` |
| `TrendPolarityProperty` | `TsgcDashboardKPITrendPolarity` | `TsgcAvaloniaKPICard` |
| `TrendProperty` | `TsgcDashboardKPITrend` | `TsgcAvaloniaKPICard` |
| `TrendValueProperty` | `string` | `TsgcAvaloniaKPICard` |
| `ValueProperty` | `string` | `TsgcAvaloniaKPICard` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | $AARRGGBB colour of the icon circle and the sparkline. 0 (default) uses the accent colour of the theme. |
| `string FooterText { get; set; }` | `string` | Small text at the bottom of the card. |
| `uint FrameCount { get; }` | `uint` | Number of frames rendered since the control was created. |
| `string Icon { get; set; }` | `string` | A short text glyph drawn in an accent circle, for example '$' or '%'. Empty draws no icon. |
| `TsgcDashboardKPI KPI { get; }` | [TsgcDashboardKPI](../types/TsgcDashboardKPI.md) | The card model, also usable for headless PNG and SVG output with the size of your choice. |
| `int MaxFPS { get; set; }` | `int` | Maximum number of frames per second of the control, inherited from the sgcUICore control base. |
| `int MaxPoints { get; set; }` | `int` | Number of values the sparkline keeps. Default 50. The oldest value is dropped when a new one arrives. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault (default, follows the application theme), utLight or utDark. Inside a dashboard tile the tile sets it. |
| `string Title { get; set; }` | `string` | Caption at the top of the card. |
| `TsgcDashboardKPITrend Trend { get; set; }` | [TsgcDashboardKPITrend](../types/TsgcDashboardKPITrend.md) | ktNone (default), ktUp, ktDown or ktNeutral. Draws the trend arrow, up or down as Trend says. Its colour comes from TrendPolarity: with the default polarity, green for up and red for down. |
| `TsgcDashboardKPITrendPolarity TrendPolarity { get; set; }` | [TsgcDashboardKPITrendPolarity](../types/TsgcDashboardKPITrendPolarity.md) | Which trend direction is good news, see TsgcDashboardKPI. ktpHigherIsBetter (default) paints an up trend green and a down trend red, for sales or uptime. ktpLowerIsBetter paints a down trend green and an up trend red, for failed tests, error rate, latency or cost. ktpNeutral paints every trend in the muted text colour. A ktNeutral trend is always muted. |
| `string TrendValue { get; set; }` | `string` | Text next to the trend arrow, for example '+4.2 %'. |
| `string Value { get; set; }` | `string` | The big figure of the card, already formatted. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddValue(double aValue)` | `void` | Adds a value to the sparkline. Thread-safe. NaN and infinite values are ignored. |
| `void ClearValues()` | `void` | Removes every sparkline value. |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ContentChanged()` | `void` | Schedules a new frame. Thread-safe. The card calls it itself on every change. |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `TsgcDashboardKPI GetKPI()` | [TsgcDashboardKPI](../types/TsgcDashboardKPI.md) | |
| `bool HitTest(Point point)` | `bool` | |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |

