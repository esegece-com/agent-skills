# TsgcGridServerProvider_AdoNet

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid
host: none (model, shared by every host)
delphi: TsgcGridServerProvider_DataSet (unit sgcGrid_Server_SQL)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `bool AutoColumns { get; set; }` | `bool` |
| `Func<object, string, int, int, string, string> BuildPageSql { get; set; }` | `Func<object, string, int, int, string, string>` |
| `int CacheBlocks { get; set; }` | `int` |
| `int CommandTimeout { get; set; }` | `int` |
| `DbConnection Connection { get; set; }` | `DbConnection` |
| `Func<DbConnection> ConnectionFactory { get; set; }` | `Func<DbConnection>` |
| `TsgcGridServerCountMode CountMode { get; set; }` | [TsgcGridServerCountMode](../types/TsgcGridServerCountMode.md) |
| `TsgcGridSQLDialect Dialect { get; set; }` | [TsgcGridSQLDialect](../types/TsgcGridSQLDialect.md) |
| `Func<object, int, string, string> GetFieldExpression { get; set; }` | `Func<object, int, string, string>` |
| `object Grid { get; set; }` | `object` |
| `TsgcGridData GridData { get; set; }` | [TsgcGridData](../types/TsgcGridData.md) |
| `string KeyField { get; set; }` | `string` |
| `int MaxFilterValues { get; set; }` | `int` |
| `int MaxGroups { get; set; }` | `int` |
| `TsgcGridServerErrorEvent OnFetchError { get; set; }` | [TsgcGridServerErrorEvent](../types/TsgcGridServerErrorEvent.md) |
| `int PageSize { get; set; }` | `int` |
| `int PrefetchBlocks { get; set; }` | `int` |
| `bool QuoteIdentifiers { get; set; }` | `bool` |
| `string SelectSQL { get; set; }` | `string` |
| `int Timeout { get; set; }` | `int` |
| `string UpdateTableName { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |

