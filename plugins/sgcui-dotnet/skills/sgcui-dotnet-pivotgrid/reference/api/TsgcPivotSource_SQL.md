# TsgcPivotSource_SQL

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid
host: none (model, shared by every host)
delphi: TsgcPivotSource_SQL (unit sgcPivotGrid_Source_SQL)

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPivotGrid_Source_SQL

**TsgcPivotSource_SQL** is a non visual component for the server mode of the pivot: the database groups the rows with one GROUP BY statement per layout and only the groups are loaded into the engine. It is an advanced feature, not part of the Community edition. See Server mode.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Hooks the engine, reads the columns and loads the groups of the layout. False unhooks the engine and the data stays. Default False. |
| `TsgcPivotSQLColumns Columns { get; }` | [TsgcPivotSQLColumns](../types/TsgcPivotSQLColumns.md) | The columns of the table: Name, DataType (default pvtText) and Caption. Empty reads them from the database with SELECT * FROM table T WHERE 1=0, and skips BLOB, binary and array columns. |
| `DbConnection Connection { get; set; }` | `DbConnection` | |
| `Func<DbConnection> ConnectionFactory { get; set; }` | `Func<DbConnection>` | |
| `TsgcUIFilterSQLDialect Dialect { get; set; }` | [TsgcUIFilterSQLDialect](../types/TsgcUIFilterSQLDialect.md) | ufdGeneric (default), ufdSQLServer, ufdMySQL, ufdPostgreSQL, ufdSQLite or ufdOracle. A change while Active reloads the source. |
| `int DrillDownMaxRows { get; set; }` | `int` | The most rows a drill down reads. 0 for no limit. Default 10000. |
| `TsgcPivotEngine Engine { get; set; }` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | Public. The engine the source writes to: an engine assigned in code, else the engine of PivotGrid. |
| `string LastSQL { get; }` | `string` | Public, read only. The text of the last statement that ran. |
| `TsgcPivotSQLAssignEvent OnAssignSQL { get; set; }` | [TsgcPivotSQLAssignEvent](../types/TsgcPivotSQLAssignEvent.md) | (Sender, aDataSet, aSQL, var aHandled) in Delphi, (Sender, aCommand, aSQL, ref aHandled) in .NET with a DbCommand. Raised before a statement runs. Set aHandled to True to assign the text yourself. Otherwise Delphi assigns it to the SQL (TStrings) or CommandText property of the DataSet, and .NET to CommandText. With AsyncCalculation it runs in the worker thread. |
| `TsgcPivotSQLBindParamsEvent OnBindParams { get; set; }` | [TsgcPivotSQLBindParamsEvent](../types/TsgcPivotSQLBindParamsEvent.md) | (Sender, aDataSet or aCommand, aParams, var aHandled). Raised when UseParameters is True. aParams lists the names, values and types. Set aHandled to True to bind them yourself, otherwise Delphi fills the Params or Parameters collection of the DataSet by name, and .NET creates the DbParameter objects. With AsyncCalculation it runs in the worker thread. |
| `string ParamPrefix { get; set; }` | `string` | |
| `object PivotGrid { get; set; }` | `object` | The pivot grid whose engine receives the data. |
| `string TableName { get; set; }` | `string` | A table or a view, or a query that starts with SELECT or WITH, which is used as FROM (query) T. The last top level ORDER BY of the query is removed, unless TOP, LIMIT, OFFSET or FETCH appear. A change while Active reloads the source. |
| `bool UseParameters { get; set; }` | `bool` | Sends text and integer values as parameters instead of literals. Default False. Setting it calls Refresh. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `string BuildSQL()` | `string` | The statement of the current layout, without running it. Empty when the layout reads no column. It raises an error when the layout cannot be pushed to the database. |
| `void Dispose()` | `void` | .NET only. The class is IDisposable. |
| `void Load()` | `void` | Hooks the engine, reads the columns and loads the groups now, Active or not. |
| `void Refresh()` | `void` | Runs the statement again, even when its text did not change, and recalculates. It is synchronous, also with AsyncCalculation. |

