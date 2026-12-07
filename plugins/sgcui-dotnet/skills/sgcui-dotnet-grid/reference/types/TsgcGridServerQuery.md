# TsgcGridServerQuery

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `TsgcUIFilter Condition { get; }` | [TsgcUIFilter](TsgcUIFilter.md) |
| `string ConditionJSON { get; }` | `string` |
| `DateTime ConditionToday { get; }` | `DateTime` |
| `int ConditionWeekStart { get; }` | `int` |
| `IReadOnlyList<TsgcGridDataType> DataTypes { get; }` | `IReadOnlyList<TsgcGridDataType>` |
| `IReadOnlyList<string> Fields { get; }` | `IReadOnlyList<string>` |
| `string FilterText { get; }` | `string` |
| `IReadOnlyList<TsgcGridServerColumnFilter> Filters { get; }` | `IReadOnlyList<TsgcGridServerColumnFilter>` |
| `string FindText { get; }` | `string` |
| `string KeyField { get; }` | `string` |
| `IReadOnlyList<int> SearchCols { get; }` | `IReadOnlyList<int>` |
| `string Signature { get; }` | `string` |
| `IReadOnlyList<TsgcGridServerSort> Sorts { get; }` | `IReadOnlyList<TsgcGridServerSort>` |
| `uint Version { get; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `int FieldCount()` | `int` |
| `int FilterCount()` | `int` |
| `int GroupCount()` | `int` |
| `int SearchColCount()` | `int` |
| `int SortCount()` | `int` |
| `TsgcGridServerQuery WithoutFilter(int aCol)` | [TsgcGridServerQuery](TsgcGridServerQuery.md) |

