# TsgcChartOHLCBuffer

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `int Capacity { get; set; }` | `int` |
| `int Count { get; }` | `int` |
| `TsgcChartBufferMode Mode { get; set; }` | [TsgcChartBufferMode](TsgcChartBufferMode.md) |
| `bool Monotonic { get; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void Append(double aX, double aOpen, double aHigh, double aLow, double aClose, double aVolume)` | `void` |
| `void AppendBatch(double[] aX, double[] aOpen, double[] aHigh, double[] aLow, double[] aClose, double[] aVolume)` | `void` |
| `void Clear()` | `void` |
| `double Close(int aIndex)` | `double` |
| `bool First(out double aX, out double aOpen, out double aHigh, out double aLow, out double aClose, out double aVolume)` | `bool` |
| `double High(int aIndex)` | `double` |
| `bool Last(out double aX, out double aOpen, out double aHigh, out double aLow, out double aClose, out double aVolume)` | `bool` |
| `void Lock()` | `void` |
| `double Low(int aIndex)` | `double` |
| `double Open(int aIndex)` | `double` |
| `void Snapshot(TsgcChartOHLCSnapshot aSnap)` | `void` |
| `void SnapshotRange(double aXMin, double aXMax, TsgcChartOHLCSnapshot aSnap)` | `void` |
| `void Unlock()` | `void` |
| `bool UpdateLast(double aX, double aOpen, double aHigh, double aLow, double aClose, double aVolume)` | `bool` |
| `double Volume(int aIndex)` | `double` |
| `double X(int aIndex)` | `double` |

