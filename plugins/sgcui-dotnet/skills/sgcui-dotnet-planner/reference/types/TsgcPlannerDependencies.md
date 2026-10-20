# TsgcPlannerDependencies

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcPlannerDependency this[int aIndex] { get; }` | [TsgcPlannerDependency](TsgcPlannerDependency.md) |
| `int UpdateCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPlannerDependency Add()` | [TsgcPlannerDependency](TsgcPlannerDependency.md) |
| `TsgcPlannerDependency AddDependency(string aFromId, string aToId, TsgcPlannerDependencyKind aKind, int aLag)` | [TsgcPlannerDependency](TsgcPlannerDependency.md) |
| `void Assign(TsgcPlannerCollection<TsgcPlannerDependency> aSource)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `void EndUpdate()` | `void` |
| `IEnumerator<TsgcPlannerDependency> GetEnumerator()` | `IEnumerator<TsgcPlannerDependency>` |
| `int IndexOf(TsgcPlannerDependency aItem)` | `int` |
| `bool Remove(TsgcPlannerDependency aItem)` | `bool` |

