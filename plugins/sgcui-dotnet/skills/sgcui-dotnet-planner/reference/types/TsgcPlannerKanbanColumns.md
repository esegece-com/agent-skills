# TsgcPlannerKanbanColumns

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcPlannerKanbanColumn this[int aIndex] { get; }` | [TsgcPlannerKanbanColumn](TsgcPlannerKanbanColumn.md) |
| `int UpdateCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPlannerKanbanColumn Add(TsgcPlannerKanbanColumn aColumn)` | [TsgcPlannerKanbanColumn](TsgcPlannerKanbanColumn.md) |
| `TsgcPlannerKanbanColumn Add()` | [TsgcPlannerKanbanColumn](TsgcPlannerKanbanColumn.md) |
| `TsgcPlannerKanbanColumn AddColumn(string aStatusId, string aCaption, int aWIPLimit)` | [TsgcPlannerKanbanColumn](TsgcPlannerKanbanColumn.md) |
| `void Assign(TsgcPlannerCollection<TsgcPlannerKanbanColumn> aSource)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcPlannerKanbanColumn Find(string aStatusId)` | [TsgcPlannerKanbanColumn](TsgcPlannerKanbanColumn.md) |
| `IEnumerator<TsgcPlannerKanbanColumn> GetEnumerator()` | `IEnumerator<TsgcPlannerKanbanColumn>` |
| `int IndexOf(TsgcPlannerKanbanColumn aItem)` | `int` |
| `bool Remove(TsgcPlannerKanbanColumn aItem)` | `bool` |

