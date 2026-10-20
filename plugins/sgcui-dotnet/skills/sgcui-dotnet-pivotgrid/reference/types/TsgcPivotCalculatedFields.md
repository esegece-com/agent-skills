# TsgcPivotCalculatedFields

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcPivotCalculatedField this[int Index] { get; set; }` | `TsgcPivotCalculatedField` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `object Owner { get; }` | `object` |
| `int UpdateCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPivotCalculatedField Add()` | `TsgcPivotCalculatedField` |
| `void Assign(TsgcPivotCalculatedFields Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int Index)` | `void` |
| `void EndUpdate()` | `void` |
| `int IndexOf(TsgcPivotCalculatedField aItem)` | `int` |
| `int IndexOfName(string aName)` | `int` |

