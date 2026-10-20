# TsgcChartErrorBars

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `int CapWidth { get; set; }` | `int` |
| `uint Color { get; set; }` | `uint` |
| `TsgcChartErrorBarDirection Direction { get; set; }` | [TsgcChartErrorBarDirection](TsgcChartErrorBarDirection.md) |
| `TsgcChartErrorBarKind Kind { get; set; }` | [TsgcChartErrorBarKind](TsgcChartErrorBarKind.md) |
| `double LineWidth { get; set; }` | `double` |
| `TsgcChartNotifyEvent OnChange { get; set; }` | [TsgcChartNotifyEvent](TsgcChartNotifyEvent.md) |
| `double Value { get; set; }` | `double` |
| `bool Visible { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddCustom(double aX, double aPlus, double aMinus)` | `void` |
| `void Assign(object Source)` | `void` |
| `void ClearCustom()` | `void` |
| `bool FindCustom(double aX, out double aPlus, out double aMinus)` | `bool` |
| `bool GetExtents(double aX, double aY, double aStdDev, out double aPlus, out double aMinus)` | `bool` |

