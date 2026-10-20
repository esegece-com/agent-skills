# TsgcPlannerItems

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcPlannerItem this[int aIndex] { get; }` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `int UpdateCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPlannerItem Add()` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `void Assign(TsgcPlannerCollection<TsgcPlannerItem> aSource)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `void EndUpdate()` | `void` |
| `IEnumerator<TsgcPlannerItem> GetEnumerator()` | `IEnumerator<TsgcPlannerItem>` |
| `int IndexOf(TsgcPlannerItem aItem)` | `int` |
| `bool Remove(TsgcPlannerItem aItem)` | `bool` |

