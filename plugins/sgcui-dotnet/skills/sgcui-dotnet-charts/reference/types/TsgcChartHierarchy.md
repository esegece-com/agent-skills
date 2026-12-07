# TsgcChartHierarchy

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `char PathDelimiter { get; set; }` | `char` |

## Methods

| Method | Returns |
| --- | --- |
| `bool Build(string[] aTexts, double[] aValues, int aCount)` | `bool` |
| `int Child(int aNode, int aIndex)` | `int` |
| `int DrillRoot(string aPath)` | `int` |
| `int DrillTarget(int aRoot, int aNode)` | `int` |
| `int FindDeepest(string aPath)` | `int` |
| `int FindPath(string aPath)` | `int` |
| `int NodeChildCount(int aIndex)` | `int` |
| `int NodeDepth(int aIndex)` | `int` |
| `int NodeFirstChild(int aIndex)` | `int` |
| `int NodeItem(int aIndex)` | `int` |
| `string NodeName(int aIndex)` | `string` |
| `int NodeParent(int aIndex)` | `int` |
| `string NodePath(int aIndex)` | `string` |
| `double NodeValue(int aIndex)` | `double` |
| `TsgcChartHierarchyNode Nodes(int aIndex)` | `TsgcChartHierarchyNode` |
| `int PathTo(int aNode, ref int[] aNodes)` | `int` |
| `void Sort()` | `void` |

