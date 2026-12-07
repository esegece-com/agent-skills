# TsgcChartSunburstLayout

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `double CenterRadius { get; }` | `double` |
| `double CenterX { get; }` | `double` |
| `double CenterY { get; }` | `double` |
| `int Count { get; }` | `int` |
| `int DrawnCount { get; }` | `int` |
| `string DrillPath { get; set; }` | `string` |
| `TsgcChartHierarchy Hierarchy { get; }` | [TsgcChartHierarchy](TsgcChartHierarchy.md) |
| `double HoleRadius { get; }` | `double` |
| `double InnerRadiusPercent { get; set; }` | `double` |
| `int MaxDepth { get; set; }` | `int` |
| `char PathDelimiter { get; set; }` | `char` |
| `double Radius { get; }` | `double` |
| `int RingCount { get; }` | `int` |
| `double RingWidth { get; }` | `double` |
| `int Root { get; }` | `int` |
| `double Scale { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void Arrange(TsgcUIRect aRect)` | `void` |
| `void Build(string[] aTexts, double[] aValues, int aCount)` | `void` |
| `int DrawnNodes(int aIndex)` | `int` |
| `int FindPath(string aPath)` | `int` |
| `int HitTest(double X, double Y)` | `int` |
| `bool LabelFits(int aNode, double aWidth, double aHeight)` | `bool` |
| `void LabelPoint(int aNode, out double X, out double Y)` | `void` |
| `TsgcChartSunburstSlice Slices(int aIndex)` | [TsgcChartSunburstSlice](TsgcChartSunburstSlice.md) |

