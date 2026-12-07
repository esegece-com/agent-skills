# TsgcPivotSource_SQL

unit: sgcPivotGrid_Source_SQL

Add `sgcPivotGrid_Source_SQL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPivotGrid_Source_SQL

**TsgcPivotSource_SQL** is a non visual component for the server mode of the pivot: the database groups the rows with one GROUP BY statement per layout and only the groups are loaded into the engine. It is an advanced feature, not part of the Community edition. See Server mode.

**Properties**

| Delphi | .NET | Type | Description |
| --- | --- | --- | --- |
| DataSet | Connection | TDataSet, DbConnection | Delphi: the query component that runs the statements. Give it to the source alone. .NET: a shared connection, used for one statement at a time. ConnectionFactory wins when both are set. |
|  | ConnectionFactory | Func<DbConnection> | .NET only. Creates a connection for each statement, which the source opens and disposes. Recommended, and safe with AsyncCalculation. |
| Active | Active | Boolean | Hooks the engine, reads the columns and loads the groups of the layout. False unhooks the engine and the data stays. Default False. |
| Columns | Columns | TsgcPivotSQLColumns | The columns of the table: Name, DataType (default pvtText) and Caption. Empty reads them from the database with SELECT * FROM table T WHERE 1=0, and skips BLOB, binary and array columns. |
| Dialect | Dialect | TsgcUIFilterSQLDialect | ufdGeneric (default), ufdSQLServer, ufdMySQL, ufdPostgreSQL, ufdSQLite or ufdOracle. A change while Active reloads the source. |
| TableName | TableName | string | A table or a view, or a query that starts with SELECT or WITH, which is used as FROM (query) T. The last top level ORDER BY of the query is removed, unless TOP, LIMIT, OFFSET or FETCH appear. A change while Active reloads the source. |
| DrillDownMaxRows | DrillDownMaxRows | Integer | The most rows a drill down reads. 0 for no limit. Default 10000. |
| UseParameters | UseParameters | Boolean | Sends text and integer values as parameters instead of literals. Default False. Setting it calls Refresh. |
|  | ParamPrefix | string | .NET only. The prefix of the parameter names. null (default) gives @, and : for Oracle. In Delphi the prefix is : . |
| PivotGrid | PivotGrid | TComponent, object | The pivot grid whose engine receives the data. |
| Engine | Engine | TsgcPivotEngine | Public. The engine the source writes to: an engine assigned in code, else the engine of PivotGrid. |
| LastSQL | LastSQL | string | Public, read only. The text of the last statement that ran. |

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Engine: TsgcPivotEngine` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | `__property TsgcPivotEngine * Engine;` |
| `LastSQL: string (read-only)` | `string` | `__property UnicodeString LastSQL /* read-only */;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Columns: TsgcPivotSQLColumns` | [TsgcPivotSQLColumns](../types/TsgcPivotSQLColumns.md) | `__property TsgcPivotSQLColumns * Columns;` |
| `DataSet: TDataSet` | `TDataSet` | `__property TDataSet * DataSet;` |
| `Dialect: TsgcUIFilterSQLDialect` | [TsgcUIFilterSQLDialect](../types/TsgcUIFilterSQLDialect.md) | `__property TsgcUIFilterSQLDialect Dialect;` |
| `DrillDownMaxRows: Integer` | `Integer` | `__property int DrillDownMaxRows;` |
| `PivotGrid: TComponent` | `TComponent` | `__property TComponent * PivotGrid;` |
| `TableName: string` | `string` | `__property UnicodeString TableName;` |
| `UseParameters: Boolean` | `Boolean` | `__property bool UseParameters;` |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnAssignSQL: TsgcPivotSQLAssignEvent` | [TsgcPivotSQLAssignEvent](../types/TsgcPivotSQLAssignEvent.md) | `__property TsgcPivotSQLAssignEvent OnAssignSQL;` | (Sender, aDataSet, aSQL, var aHandled) in Delphi, (Sender, aCommand, aSQL, ref aHandled) in .NET with a DbCommand. Raised before a statement runs. Set aHandled to True to assign the text yourself. Otherwise Delphi assigns it to the SQL (TStrings) or CommandText property of the DataSet, and .NET to CommandText. With AsyncCalculation it runs in the worker thread. |
| `OnBindParams: TsgcPivotSQLBindParamsEvent` | [TsgcPivotSQLBindParamsEvent](../types/TsgcPivotSQLBindParamsEvent.md) | `__property TsgcPivotSQLBindParamsEvent OnBindParams;` | (Sender, aDataSet or aCommand, aParams, var aHandled). Raised when UseParameters is True. aParams lists the names, values and types. Set aHandled to True to bind them yourself, otherwise Delphi fills the Params or Parameters collection of the DataSet by name, and .NET creates the DbParameter objects. With AsyncCalculation it runs in the worker thread. |

## Methods

Delphi

```pascal
procedure Load;
procedure Refresh;
function BuildSQL: string;
```

C++Builder

```cpp
void __fastcall Load();
void __fastcall Refresh();
UnicodeString __fastcall BuildSQL();
```

| Methods | Description |
| --- | --- |
| `Load` | Hooks the engine, reads the columns and loads the groups now, Active or not. |
| `Refresh` | Runs the statement again, even when its text did not change, and recalculates. It is synchronous, also with AsyncCalculation. |
| `BuildSQL` | The statement of the current layout, without running it. Empty when the layout reads no column. It raises an error when the layout cannot be pushed to the database. |

## Method details

### Load

Hooks the engine, reads the columns and loads the groups now, Active or not.

```pascal
procedure Load;
```

```cpp
void __fastcall Load();
```

### Refresh

Runs the statement again, even when its text did not change, and recalculates. It is synchronous, also with AsyncCalculation.

```pascal
procedure Refresh;
```

```cpp
void __fastcall Refresh();
```

### BuildSQL

The statement of the current layout, without running it. Empty when the layout reads no column. It raises an error when the layout cannot be pushed to the database.

```pascal
function BuildSQL: string;
```

```cpp
UnicodeString __fastcall BuildSQL();
```

**Returns:** string

