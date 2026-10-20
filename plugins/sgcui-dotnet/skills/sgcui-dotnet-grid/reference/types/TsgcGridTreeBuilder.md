# TsgcGridTreeBuilder

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; }` | `bool` |
| `bool DefaultExpanded { get; set; }` | `bool` |
| `int KeyColumn { get; }` | `int` |
| `int MaxDepth { get; }` | `int` |
| `int ParentColumn { get; }` | `int` |
| `int RootCount { get; }` | `int` |
| `int RowCount { get; }` | `int` |
| `int TreeColumn { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Build(TsgcGridData aData, TsgcGridTreeOptions aOptions)` | `void` |
| `int ChildCount(int aRow)` | `int` |
| `void Clear()` | `void` |
| `void CollapseAll()` | `void` |
| `int Depth(int aRow)` | `int` |
| `int DescendantCount(int aRow)` | `int` |
| `void ExpandAll()` | `void` |
| `bool Expanded(int aRow)` | `bool` |
| `bool ExpandedByKey(string aKey)` | `bool` |
| `void Flatten()` | `void` |
| `bool HasChildren(int aRow)` | `bool` |
| `string Key(int aRow)` | `string` |
| `int OrderedRow(int aIndex)` | `int` |
| `int ParentRow(int aRow)` | `int` |
| `int Position(int aRow)` | `int` |
| `int RowOfKey(string aKey)` | `int` |
| `void SetExpanded(int aRow, bool aExpanded)` | `void` |
| `void SetExpandedByKey(string aKey, bool aExpanded)` | `void` |
| `int VisibleCount()` | `int` |
| `int VisibleRow(int aIndex)` | `int` |

