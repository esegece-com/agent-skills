# TsgcPlannerCollection`1

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcPlannerGanttColumn this[int aIndex] { get; }` | [TsgcPlannerGanttColumn](TsgcPlannerGanttColumn.md) |
| `int UpdateCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPlannerGanttColumn Add()` | [TsgcPlannerGanttColumn](TsgcPlannerGanttColumn.md) |
| `void Assign(TsgcPlannerCollection<TsgcPlannerGanttColumn> aSource)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `void EndUpdate()` | `void` |
| `IEnumerator<TsgcPlannerGanttColumn> GetEnumerator()` | `IEnumerator<TsgcPlannerGanttColumn>` |
| `int IndexOf(TsgcPlannerGanttColumn aItem)` | `int` |
| `bool Remove(TsgcPlannerGanttColumn aItem)` | `bool` |

