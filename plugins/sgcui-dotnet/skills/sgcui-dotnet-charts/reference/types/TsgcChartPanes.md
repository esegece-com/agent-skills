# TsgcChartPanes

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcChartPane this[int Index] { get; set; }` | [TsgcChartPane](TsgcChartPane.md) |
| `TsgcChartNotifyEvent OnChange { get; set; }` | [TsgcChartNotifyEvent](TsgcChartNotifyEvent.md) |
| `object Owner { get; }` | `object` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcChartPane Add()` | [TsgcChartPane](TsgcChartPane.md) |
| `void Assign(TsgcChartPanes Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int Index)` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcChartPane Find(string aName)` | [TsgcChartPane](TsgcChartPane.md) |
| `int IndexOf(TsgcChartPane aItem)` | `int` |

