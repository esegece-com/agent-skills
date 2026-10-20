# TsgcWinFormsKPICard

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.WinForms
host: WinForms
delphi: TsgcVCLKPICard, TsgcFMXKPICard (unit sgcDashboard_KPI_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

