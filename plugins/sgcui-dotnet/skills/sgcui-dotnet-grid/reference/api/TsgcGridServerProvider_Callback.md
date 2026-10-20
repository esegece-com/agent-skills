# TsgcGridServerProvider_Callback

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid
host: none (model, shared by every host)
delphi: TsgcGridServerProvider_Callback (unit sgcGrid_Server)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `int CacheBlocks { get; set; }` | `int` |
| `TsgcGridServerCountMode CountMode { get; set; }` | [TsgcGridServerCountMode](../types/TsgcGridServerCountMode.md) |
| `object Grid { get; set; }` | `object` |
| `TsgcGridData GridData { get; set; }` | [TsgcGridData](../types/TsgcGridData.md) |
| `string KeyField { get; set; }` | `string` |
| `int MaxFilterValues { get; set; }` | `int` |
| `int MaxGroups { get; set; }` | `int` |
| `Func<object, string, CancellationToken, Task<ValueTuple<bool, string>>> OnDeleteRow { get; set; }` | `Func<object, string, CancellationToken, Task<ValueTuple<bool, string>>>` |
| `TsgcGridServerErrorEvent OnFetchError { get; set; }` | [TsgcGridServerErrorEvent](../types/TsgcGridServerErrorEvent.md) |
| `Func<object, TsgcGridServerGroupRequest, CancellationToken, Task> OnFetchGroups { get; set; }` | `Func<object, TsgcGridServerGroupRequest, CancellationToken, Task>` |
| `Func<object, TsgcGridServerRequest, CancellationToken, Task> OnFetchRows { get; set; }` | `Func<object, TsgcGridServerRequest, CancellationToken, Task>` |
| `Func<object, TsgcGridServerQuery, int, TsgcGridFilterValueList, CancellationToken, Task<bool>> OnGetFilterValues { get; set; }` | `Func<object, TsgcGridServerQuery, int, TsgcGridFilterValueList, CancellationToken, Task<bool>>` |
| `Func<object, TsgcGridServerQuery, CancellationToken, Task<ValueTuple<int, bool>>> OnGetRowCount { get; set; }` | `Func<object, TsgcGridServerQuery, CancellationToken, Task<ValueTuple<int, bool>>>` |
| `Func<object, TsgcGridServerQuery, int[], TsgcGridSummaryType[], object[], CancellationToken, Task> OnGetSummaries { get; set; }` | `Func<object, TsgcGridServerQuery, int[], TsgcGridSummaryType[], object[], CancellationToken, Task>` |
| `Func<object, string, CancellationToken, Task<ValueTuple<bool, string, string>>> OnInsertRow { get; set; }` | `Func<object, string, CancellationToken, Task<ValueTuple<bool, string, string>>>` |
| `Func<object, string, string[], object[], CancellationToken, Task<ValueTuple<bool, string>>> OnWriteRow { get; set; }` | `Func<object, string, string[], object[], CancellationToken, Task<ValueTuple<bool, string>>>` |
| `int PageSize { get; set; }` | `int` |
| `int PrefetchBlocks { get; set; }` | `int` |
| `int Timeout { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |

