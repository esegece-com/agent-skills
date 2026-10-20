# TsgcGridColumns

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcGridColumn this[int Index] { get; set; }` | [TsgcGridColumn](TsgcGridColumn.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnModelChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `object Owner { get; }` | `object` |
| `uint Version { get; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcGridColumn Add()` | [TsgcGridColumn](TsgcGridColumn.md) |
| `TsgcGridColumn Add(TsgcGridColumn aColumn)` | [TsgcGridColumn](TsgcGridColumn.md) |
| `TsgcGridColumn Add(string aFieldName, string aCaption, TsgcGridDataType aDataType)` | [TsgcGridColumn](TsgcGridColumn.md) |
| `void Assign(TsgcGridColumns Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int Index)` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcGridColumn FindByField(string aFieldName)` | [TsgcGridColumn](TsgcGridColumn.md) |
| `int IndexOf(TsgcGridColumn aItem)` | `int` |
| `int IndexOfField(string aFieldName)` | `int` |
| `TsgcGridColumn VisibleColumn(int Index)` | [TsgcGridColumn](TsgcGridColumn.md) |
| `int VisibleCount()` | `int` |

