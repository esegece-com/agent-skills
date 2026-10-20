# TsgcGridServerProvider_DataSet

unit: sgcGrid_Server_SQL

Add `sgcGrid_Server_SQL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `DataSet: TDataSet` | `TDataSet` | `__property TDataSet * DataSet;` |
| `SelectSQL: TStrings` | `TStrings` | `__property TStrings * SelectSQL;` |
| `Dialect: TsgcGridSQLDialect` | [TsgcGridSQLDialect](../types/TsgcGridSQLDialect.md) | `__property TsgcGridSQLDialect Dialect;` |
| `QuoteIdentifiers: Boolean` | `Boolean` | `__property bool QuoteIdentifiers;` |
| `AutoColumns: Boolean` | `Boolean` | `__property bool AutoColumns;` |
| `UpdateTableName: string` | `string` | `__property UnicodeString UpdateTableName;` |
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
| `OnBindParams: TsgcGridSQLBindParamsEvent` | [TsgcGridSQLBindParamsEvent](../types/TsgcGridSQLBindParamsEvent.md) | `__property TsgcGridSQLBindParamsEvent OnBindParams;` |
| `OnExecSQL: TsgcGridSQLExecEvent` | [TsgcGridSQLExecEvent](../types/TsgcGridSQLExecEvent.md) | `__property TsgcGridSQLExecEvent OnExecSQL;` |
| `OnBuildPageSQL: TsgcGridSQLPageEvent` | [TsgcGridSQLPageEvent](../types/TsgcGridSQLPageEvent.md) | `__property TsgcGridSQLPageEvent OnBuildPageSQL;` |
| `OnGetFieldExpression: TsgcGridSQLFieldExpressionEvent` | [TsgcGridSQLFieldExpressionEvent](../types/TsgcGridSQLFieldExpressionEvent.md) | `__property TsgcGridSQLFieldExpressionEvent OnGetFieldExpression;` |
| `OnFetchError: TsgcGridServerErrorEvent` | [TsgcGridServerErrorEvent](../types/TsgcGridServerErrorEvent.md) | `__property TsgcGridServerErrorEvent OnFetchError;` |

