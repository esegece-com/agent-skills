# TsgcPlannerStatuses

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcPlannerStatus this[int aIndex] { get; }` | [TsgcPlannerStatus](TsgcPlannerStatus.md) |
| `int UpdateCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPlannerStatus Add()` | [TsgcPlannerStatus](TsgcPlannerStatus.md) |
| `TsgcPlannerStatus AddStatus(string aId, string aCaption, uint aColor)` | [TsgcPlannerStatus](TsgcPlannerStatus.md) |
| `void Assign(TsgcPlannerCollection<TsgcPlannerStatus> aSource)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcPlannerStatus Find(string aId)` | [TsgcPlannerStatus](TsgcPlannerStatus.md) |
| `IEnumerator<TsgcPlannerStatus> GetEnumerator()` | `IEnumerator<TsgcPlannerStatus>` |
| `int IndexOf(TsgcPlannerStatus aItem)` | `int` |
| `bool Remove(TsgcPlannerStatus aItem)` | `bool` |

