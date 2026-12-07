# TsgcPivotFields

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcPivotField this[int Index] { get; set; }` | `TsgcPivotField` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcPivotColumnCaptionFunc OnColumnCaption { get; set; }` | `TsgcPivotColumnCaptionFunc` |
| `object Owner { get; }` | `object` |
| `int UpdateCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPivotField Add()` | `TsgcPivotField` |
| `TsgcPivotField Add(TsgcPivotField aField)` | `TsgcPivotField` |
| `int AreaCount(TsgcPivotArea aArea)` | `int` |
| `void Assign(TsgcPivotFields Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int Index)` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcPivotField FieldAt(TsgcPivotArea aArea, int aAreaIndex)` | `TsgcPivotField` |
| `IEnumerator<TsgcPivotField> GetEnumerator()` | `IEnumerator<TsgcPivotField>` |
| `int IndexOf(TsgcPivotField aItem)` | `int` |

