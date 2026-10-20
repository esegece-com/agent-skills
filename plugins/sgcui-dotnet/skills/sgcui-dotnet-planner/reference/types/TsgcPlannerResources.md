# TsgcPlannerResources

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcPlannerResource this[int aIndex] { get; }` | [TsgcPlannerResource](TsgcPlannerResource.md) |
| `int UpdateCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPlannerResource Add()` | [TsgcPlannerResource](TsgcPlannerResource.md) |
| `TsgcPlannerResource AddResource(string aId, string aName)` | [TsgcPlannerResource](TsgcPlannerResource.md) |
| `void Assign(TsgcPlannerCollection<TsgcPlannerResource> aSource)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcPlannerResource Find(string aId)` | [TsgcPlannerResource](TsgcPlannerResource.md) |
| `IEnumerator<TsgcPlannerResource> GetEnumerator()` | `IEnumerator<TsgcPlannerResource>` |
| `int IndexOf(TsgcPlannerResource aItem)` | `int` |
| `bool Remove(TsgcPlannerResource aItem)` | `bool` |

