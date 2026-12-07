# TsgcChartTreemapLayout

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `TsgcUIRect BreadcrumbRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `int Count { get; }` | `int` |
| `int CrumbCount { get; }` | `int` |
| `int DrawnCount { get; }` | `int` |
| `string DrillPath { get; set; }` | `string` |
| `TsgcChartHierarchy Hierarchy { get; }` | [TsgcChartHierarchy](TsgcChartHierarchy.md) |
| `int MaxDepth { get; set; }` | `int` |
| `double MinLabelWidth { get; set; }` | `double` |
| `char PathDelimiter { get; set; }` | `char` |
| `int Root { get; }` | `int` |
| `double Scale { get; set; }` | `double` |
| `bool StableLayout { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void Arrange(TsgcUIRect aRect, double aLineHeight)` | `void` |
| `void Build(string[] aTexts, double[] aValues, int aCount)` | `void` |
| `int Child(int aNode, int aIndex)` | `int` |
| `void ClearLevels()` | `void` |
| `int Crumbs(int aIndex)` | `int` |
| `int DrawnNodes(int aIndex)` | `int` |
| `int DrillTarget(int aNode)` | `int` |
| `int FindPath(string aPath)` | `int` |
| `int HitTest(double X, double Y)` | `int` |
| `bool LevelHeader(int aLevel)` | `bool` |
| `double LevelPadding(int aLevel)` | `double` |
| `TsgcChartTreemapNode Nodes(int aIndex)` | [TsgcChartTreemapNode](TsgcChartTreemapNode.md) |
| `void SetLevel(int aLevel, double aPadding, bool aShowHeader)` | `void` |

