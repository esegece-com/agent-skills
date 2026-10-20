# TsgcAvaloniaKPICard

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Avalonia
host: Avalonia
delphi: TsgcVCLKPICard, TsgcFMXKPICard (unit sgcDashboard_KPI_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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
| `TrendProperty` | `TsgcDashboardKPITrend` | `TsgcAvaloniaKPICard` |
| `TrendValueProperty` | `string` | `TsgcAvaloniaKPICard` |
| `ValueProperty` | `string` | `TsgcAvaloniaKPICard` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `string FooterText { get; set; }` | `string` |
| `uint FrameCount { get; }` | `uint` |
| `string Icon { get; set; }` | `string` |
| `TsgcDashboardKPI KPI { get; }` | [TsgcDashboardKPI](../types/TsgcDashboardKPI.md) |
| `int MaxFPS { get; set; }` | `int` |
| `int MaxPoints { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `string Title { get; set; }` | `string` |
| `TsgcDashboardKPITrend Trend { get; set; }` | [TsgcDashboardKPITrend](../types/TsgcDashboardKPITrend.md) |
| `string TrendValue { get; set; }` | `string` |
| `string Value { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddValue(double aValue)` | `void` |
| `void ClearValues()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `TsgcDashboardKPI GetKPI()` | [TsgcDashboardKPI](../types/TsgcDashboardKPI.md) |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

