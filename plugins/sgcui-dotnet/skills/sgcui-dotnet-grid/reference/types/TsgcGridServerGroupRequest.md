# TsgcGridServerGroupRequest

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `CancellationToken CancellationToken { get; }` | `CancellationToken` |
| `bool Cancelled { get; }` | `bool` |
| `string Error { get; set; }` | `string` |
| `int Level { get; }` | `int` |
| `int Max { get; }` | `int` |
| `bool More { get; set; }` | `bool` |
| `IReadOnlyList<object> ParentValues { get; }` | `IReadOnlyList<object>` |
| `TsgcGridServerQuery Query { get; }` | [TsgcGridServerQuery](TsgcGridServerQuery.md) |
| `IReadOnlyList<int> SummaryCols { get; }` | `IReadOnlyList<int>` |
| `IReadOnlyList<TsgcGridSummaryType> SummaryTypes { get; }` | `IReadOnlyList<TsgcGridSummaryType>` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddGroup(object aValue, int aRowCount, object[] aSummaries)` | `void` |
| `void Complete()` | `void` |
| `int SummaryCount()` | `int` |

