# TsgcCodeFolding

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `TsgcCodeBuffer Buffer { get; }` | [TsgcCodeBuffer](TsgcCodeBuffer.md) |
| `int Count { get; }` | `int` |
| `bool Enabled { get; set; }` | `bool` |
| `TsgcCodeFoldRegion this[int aIndex] { get; }` | `TsgcCodeFoldRegion` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool Collapse(int aIndex)` | `bool` |
| `void CollapseAll()` | `void` |
| `bool Expand(int aIndex)` | `bool` |
| `void ExpandAll()` | `void` |
| `bool ExpandToShow(int aLine)` | `bool` |
| `int InnermostAt(int aLine)` | `int` |
| `bool IsVisible(int aLine)` | `bool` |
| `int LineToRow(int aLine)` | `int` |
| `void LinesChanged(int aFirst, int aOldCount, int aNewCount)` | `void` |
| `int NextVisibleLine(int aLine, int aDelta)` | `int` |
| `void Rebuild(TsgcCodeHighlightEngine aEngine)` | `void` |
| `int RegionStartingAt(int aLine)` | `int` |
| `int RowCount()` | `int` |
| `int RowToLine(int aRow)` | `int` |
| `bool Toggle(int aIndex)` | `bool` |

