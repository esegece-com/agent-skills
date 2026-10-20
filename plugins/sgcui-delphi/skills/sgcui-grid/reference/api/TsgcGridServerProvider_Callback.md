# TsgcGridServerProvider_Callback

unit: sgcGrid_Server

Add `sgcGrid_Server` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `GridData: TsgcGridData` | [TsgcGridData](../types/TsgcGridData.md) | `__property TsgcGridData * GridData;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Grid: TComponent` | `TComponent` | `__property TComponent * Grid;` |
| `KeyField: string` | `string` | `__property UnicodeString KeyField;` |
| `PageSize: Integer` | `Integer` | `__property int PageSize;` |
| `CacheBlocks: Integer` | `Integer` | `__property int CacheBlocks;` |
| `PrefetchBlocks: Integer` | `Integer` | `__property int PrefetchBlocks;` |
| `CountMode: TsgcGridServerCountMode` | [TsgcGridServerCountMode](../types/TsgcGridServerCountMode.md) | `__property TsgcGridServerCountMode CountMode;` |
| `MaxFilterValues: Integer` | `Integer` | `__property int MaxFilterValues;` |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` |
| `MaxGroups: Integer` | `Integer` | `__property int MaxGroups;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnFetchRows: TsgcGridServerFetchRowsEvent` | [TsgcGridServerFetchRowsEvent](../types/TsgcGridServerFetchRowsEvent.md) | `__property TsgcGridServerFetchRowsEvent OnFetchRows;` |
| `OnGetRowCount: TsgcGridServerRowCountEvent` | [TsgcGridServerRowCountEvent](../types/TsgcGridServerRowCountEvent.md) | `__property TsgcGridServerRowCountEvent OnGetRowCount;` |
| `OnGetSummaries: TsgcGridServerSummariesEvent` | [TsgcGridServerSummariesEvent](../types/TsgcGridServerSummariesEvent.md) | `__property TsgcGridServerSummariesEvent OnGetSummaries;` |
| `OnGetFilterValues: TsgcGridServerFilterValuesEvent` | [TsgcGridServerFilterValuesEvent](../types/TsgcGridServerFilterValuesEvent.md) | `__property TsgcGridServerFilterValuesEvent OnGetFilterValues;` |
| `OnWriteRow: TsgcGridServerWriteRowEvent` | [TsgcGridServerWriteRowEvent](../types/TsgcGridServerWriteRowEvent.md) | `__property TsgcGridServerWriteRowEvent OnWriteRow;` |
| `OnInsertRow: TsgcGridServerInsertRowEvent` | [TsgcGridServerInsertRowEvent](../types/TsgcGridServerInsertRowEvent.md) | `__property TsgcGridServerInsertRowEvent OnInsertRow;` |
| `OnDeleteRow: TsgcGridServerDeleteRowEvent` | [TsgcGridServerDeleteRowEvent](../types/TsgcGridServerDeleteRowEvent.md) | `__property TsgcGridServerDeleteRowEvent OnDeleteRow;` |
| `OnFetchGroups: TsgcGridServerFetchGroupsEvent` | [TsgcGridServerFetchGroupsEvent](../types/TsgcGridServerFetchGroupsEvent.md) | `__property TsgcGridServerFetchGroupsEvent OnFetchGroups;` |
| `OnFetchError: TsgcGridServerErrorEvent` | [TsgcGridServerErrorEvent](../types/TsgcGridServerErrorEvent.md) | `__property TsgcGridServerErrorEvent OnFetchError;` |

