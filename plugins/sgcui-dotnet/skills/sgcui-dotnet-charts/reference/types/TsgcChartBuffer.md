# TsgcChartBuffer

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `int Capacity { get; set; }` | `int` |
| `int Count { get; }` | `int` |
| `int ExtraCount { get; }` | `int` |
| `bool Gaps { get; }` | `bool` |
| `TsgcChartBufferMode Mode { get; set; }` | [TsgcChartBufferMode](TsgcChartBufferMode.md) |
| `bool Monotonic { get; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void Append(double aX, double aY)` | `void` |
| `void AppendBatch(double[] aX, double[] aY)` | `void` |
| `void AppendValues(double aX, double aY, double[] aExtra)` | `void` |
| `void Clear()` | `void` |
| `double Extra(int aColumn, int aIndex)` | `double` |
| `bool First(out double aX, out double aY)` | `bool` |
| `bool Last(out double aX, out double aY)` | `bool` |
| `void Lock()` | `void` |
| `void Snapshot(TsgcChartBufferSnapshot aSnap)` | `void` |
| `void SnapshotRange(double aXMin, double aXMax, TsgcChartBufferSnapshot aSnap)` | `void` |
| `void Unlock()` | `void` |
| `double X(int aIndex)` | `double` |
| `double Y(int aIndex)` | `double` |

