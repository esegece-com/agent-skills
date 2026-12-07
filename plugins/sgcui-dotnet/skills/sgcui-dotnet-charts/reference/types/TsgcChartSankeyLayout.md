# TsgcChartSankeyLayout

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `bool Arranged { get; }` | `bool` |
| `int ColumnCount { get; }` | `int` |
| `int CycleCount { get; }` | `int` |
| `int Iterations { get; set; }` | `int` |
| `int LinkCount { get; }` | `int` |
| `int NodeCount { get; }` | `int` |
| `double NodePadding { get; set; }` | `double` |
| `double NodeWidth { get; set; }` | `double` |
| `double TextPad { get; set; }` | `double` |
| `double ValueScale { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `int AddLink(string aSource, string aTarget, double aValue, int aItem)` | `int` |
| `int AddNode(string aName, int aItem)` | `int` |
| `void Arrange(TsgcUIRect aRect)` | `void` |
| `void Clear()` | `void` |
| `int ColumnNode(int aColumn, int aOrder)` | `int` |
| `int ColumnSize(int aColumn)` | `int` |
| `int IndexOfNode(string aName)` | `int` |
| `int LinkAt(double X, double Y)` | `int` |
| `bool LinkBandAt(int aLink, double aX, out double aTop, out double aBottom)` | `bool` |
| `TsgcChartSankeyLayoutLink Links(int aIndex)` | [TsgcChartSankeyLayoutLink](TsgcChartSankeyLayoutLink.md) |
| `int NodeAt(double X, double Y)` | `int` |
| `TsgcChartSankeyLayoutNode Nodes(int aIndex)` | [TsgcChartSankeyLayoutNode](TsgcChartSankeyLayoutNode.md) |

