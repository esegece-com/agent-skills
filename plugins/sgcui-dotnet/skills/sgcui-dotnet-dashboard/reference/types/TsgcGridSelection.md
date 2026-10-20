# TsgcGridSelection

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `uint Version { get; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `bool AllSelected()` | `bool` |
| `void Clear()` | `void` |
| `int Count()` | `int` |
| `void GetKeys(IList<string> aKeys)` | `void` |
| `void InvertSelection()` | `void` |
| `bool IsCellSelected(int aRow, int aCol)` | `bool` |
| `bool IsKeySelected(string aKey)` | `bool` |
| `bool IsRowSelected(int aRow)` | `bool` |
| `TsgcGridCellRange Range()` | [TsgcGridCellRange](TsgcGridCellRange.md) |
| `int[] Rows()` | `int[]` |
| `void SelectAll()` | `void` |
| `void SelectRows(int aFrom, int aTo, bool aAdd)` | `void` |
| `void SetAnchor(int aRow, int aCol)` | `void` |
| `void SetFocusCell(int aRow, int aCol)` | `void` |
| `void SetRowSelected(int aRow, bool aValue)` | `void` |

