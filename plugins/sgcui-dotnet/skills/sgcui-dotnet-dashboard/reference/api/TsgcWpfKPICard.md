# TsgcWpfKPICard

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Wpf
host: Wpf
delphi: TsgcVCLKPICard, TsgcFMXKPICard (unit sgcDashboard_KPI_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfKPICard x:Name="WpfKPICard1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcWpfKPICard` |
| `FooterTextProperty` | `string` | `TsgcWpfKPICard` |
| `IconProperty` | `string` | `TsgcWpfKPICard` |
| `MaxPointsProperty` | `int` | `TsgcWpfKPICard` |
| `TitleProperty` | `string` | `TsgcWpfKPICard` |
| `TrendProperty` | `TsgcDashboardKPITrend` | `TsgcWpfKPICard` |
| `TrendValueProperty` | `string` | `TsgcWpfKPICard` |
| `ValueProperty` | `string` | `TsgcWpfKPICard` |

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
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

