# TsgcGridColumns

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcGridColumn this[int Index] { get; set; }` | `TsgcGridColumn` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnModelChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `object Owner { get; }` | `object` |
| `uint Version { get; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcGridColumn Add()` | `TsgcGridColumn` |
| `TsgcGridColumn Add(TsgcGridColumn aColumn)` | `TsgcGridColumn` |
| `TsgcGridColumn Add(string aFieldName, string aCaption, TsgcGridDataType aDataType)` | `TsgcGridColumn` |
| `void Assign(TsgcGridColumns Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int Index)` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcGridColumn FindByField(string aFieldName)` | `TsgcGridColumn` |
| `int IndexOf(TsgcGridColumn aItem)` | `int` |
| `int IndexOfField(string aFieldName)` | `int` |
| `TsgcGridColumn VisibleColumn(int Index)` | `TsgcGridColumn` |
| `int VisibleCount()` | `int` |

