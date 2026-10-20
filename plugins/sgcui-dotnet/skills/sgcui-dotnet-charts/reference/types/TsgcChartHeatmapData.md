# TsgcChartHeatmapData

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `int Capacity { get; set; }` | `int` |
| `int CellCount { get; }` | `int` |
| `int LineCount { get; }` | `int` |
| `bool Monotonic { get; }` | `bool` |
| `TsgcChartHeatmapOrientation Orientation { get; set; }` | [TsgcChartHeatmapOrientation](TsgcChartHeatmapOrientation.md) |
| `uint Version { get; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `void AppendLine(double[] aValues)` | `void` |
| `void AppendLine(double aKey, double[] aValues)` | `void` |
| `void BeginUpdate()` | `void` |
| `double Cells(int aLine, int aCell)` | `double` |
| `void Clear()` | `void` |
| `void EndUpdate()` | `void` |
| `bool GetSnapshot(TsgcChartHeatmapSnapshot aSnap)` | `bool` |
| `void Lock()` | `void` |
| `void SetCellLabels(string[] aLabels)` | `void` |
| `void SetCellLabels(TsgcChartStrings aLabels)` | `void` |
| `void SetCells(int aLine, int aCell, double aValue)` | `void` |
| `void SetLineLabels(string[] aLabels)` | `void` |
| `void SetLineLabels(TsgcChartStrings aLabels)` | `void` |
| `void SetSize(int aLines, int aCells)` | `void` |
| `void Unlock()` | `void` |

