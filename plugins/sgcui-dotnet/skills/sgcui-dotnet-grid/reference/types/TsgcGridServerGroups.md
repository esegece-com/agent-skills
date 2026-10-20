# TsgcGridServerGroups

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `bool ExpandedDefault { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `bool Blank(int aNode)` | `bool` |
| `void BuildSegments()` | `void` |
| `int ChildCount(int aNode)` | `int` |
| `TsgcGridServerChildState ChildState(int aNode)` | `TsgcGridServerChildState` |
| `int Column(int aNode)` | `int` |
| `int Count()` | `int` |
| `bool Expanded(int aNode)` | `bool` |
| `int FindSegment(int aLine)` | `int` |
| `int FirstChild(int aNode)` | `int` |
| `int FirstRow(int aNode)` | `int` |
| `int Level(int aNode)` | `int` |
| `int Levels()` | `int` |
| `int LineCount()` | `int` |
| `int LineOfRow(int aRow)` | `int` |
| `bool LocateRow(int aRow, out int aNode)` | `bool` |
| `void Lock()` | `void` |
| `bool More(int aNode)` | `bool` |
| `int Parent(int aNode)` | `int` |
| `string Path(int aNode)` | `string` |
| `int RowCount(int aNode)` | `int` |
| `int SegmentCount()` | `int` |
| `TsgcGridServerSegment Segments(int aIndex)` | `TsgcGridServerSegment` |
| `void SetExpanded(int aNode, bool aValue)` | `void` |
| `object Summaries(int aNode, int aSlot)` | `object` |
| `int SummaryCols(int aSlot)` | `int` |
| `int SummaryCount()` | `int` |
| `string Text(int aNode)` | `string` |
| `void Unlock()` | `void` |
| `object Value(int aNode)` | `object` |

