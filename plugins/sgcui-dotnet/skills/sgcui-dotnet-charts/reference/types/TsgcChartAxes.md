# TsgcChartAxes

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `CultureInfo FormatCulture { get; set; }` | `CultureInfo` |
| `TsgcChartAxis this[int Index] { get; set; }` | [TsgcChartAxis](TsgcChartAxis.md) |
| `TsgcChartNotifyEvent OnChange { get; set; }` | [TsgcChartNotifyEvent](TsgcChartNotifyEvent.md) |
| `object Owner { get; }` | `object` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcChartAxis Add()` | [TsgcChartAxis](TsgcChartAxis.md) |
| `TsgcChartAxis Add(TsgcChartAxis aAxis)` | [TsgcChartAxis](TsgcChartAxis.md) |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int Index)` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcChartAxis Find(string aName)` | [TsgcChartAxis](TsgcChartAxis.md) |
| `int IndexOf(TsgcChartAxis aItem)` | `int` |

