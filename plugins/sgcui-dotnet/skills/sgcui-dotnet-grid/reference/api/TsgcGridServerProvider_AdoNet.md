# TsgcGridServerProvider_AdoNet

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid
host: none (model, shared by every host)
delphi: TsgcGridServerProvider_DataSet (unit sgcGrid_Server_SQL)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

The server mode provider for SQL databases, in the unit sgcGrid_Server_SQL (DB and TypInfo units only, no driver unit), Registered edition only (SGC_GRID_ADVANCED). It works with any query component: TFDQuery, TSQLQuery, TADOQuery, TIBQuery, TUniQuery, TZQuery and others, on Delphi 7 and later. It descends from TsgcGridServerProvider and has its properties too (Active, Grid, KeyField, PageSize, CountMode, MaxGroups and the others).

Every page, the row count, the footer summaries, the filter values and the group lists are one statement over SelectSQL, opened on DataSet and closed again. The statements run synchronously on the UI thread, never inside a paint, because database connections are bound to their thread.

### Statements

Every statement reads SelectSQL through the alias T, as `SELECT * FROM (SelectSQL) T WHERE ... ORDER BY ...` plus the paging clause (no AS, so Oracle accepts it). The order is the sort columns and then KeyField ascending, so the pages are stable. Every filter value is a bound parameter named p1, p2 and so on; only the paging numbers are written into the text.

| Dialect | Quotes | Paging |
| --- | --- | --- |
| gsdSQLServer | [x] | OFFSET n ROWS FETCH NEXT m ROWS ONLY (SQL Server 2012 and later). The average of an integer column is computed as FLOAT. |
| gsdOracle | "x" | OFFSET n ROWS FETCH NEXT m ROWS ONLY (Oracle 12c and later). |
| gsdPostgreSQL | "x" | LIMIT m OFFSET n |
| gsdSQLite | "x" | LIMIT m OFFSET n |
| gsdMySQL | `x` | LIMIT n, m |
| gsdFirebird, gsdInterBase | "x" | ROWS n+1 TO n+m. The average of an integer column is computed as DOUBLE PRECISION. |
| gsdGeneric | "x" | None: OnBuildPageSQL must return the paged statement. |

- Equals, not equals, less and greater are T.f op :p. Not equals also keeps the blank rows (OR T.f IS NULL), as in memory. A date without time compares whole days.
- Contains, begins with and ends with are UPPER(T.f) LIKE :p ESCAPE '!' with the value in upper case and ! % _ escaped. Not contains also keeps the blank rows. On a column that is not text, a text operator compares for equality when the value is a valid value of the column, else the condition is left out.
- Blank is T.f IS NULL, plus T.f = '' on text columns. Date periods are a range T.f >= :a AND T.f < :b.
- A value list is T.f IN (...), in chunks of 500 values joined with OR. Exclude negates it.
- FilterText and FindText: every word must match, each word in any of the searched columns (LIKE on text columns, equality on numeric columns when the word is a number).
- The filter values of a column are SELECT T.f, COUNT(*) under every other filter, grouped and ordered by T.f, at most MaxFilterValues + 1 rows.
- The groups of a level are SELECT T.g, COUNT(*), SUM(T.a) ... WHERE the filters and the members of the parent groups (IS NULL for the blank one) GROUP BY T.g, at most MaxGroups + 1 rows.

### Statement text and parameters

The statement text goes to the published TStrings property SQL of DataSet, else to its string property CommandText. Without OnBindParams the parameters are bound through the published collection Params or Parameters of DataSet: each item is found by its Name, its DataType is set from the value type when the item has a TFieldType DataType property (so a type left over from an earlier statement does not convert the value), and then its Value is set. No driver unit is used, so no package dependency is added.

| Data access library | Component | Text, parameters | Notes |
| --- | --- | --- | --- |
| FireDAC | TFDQuery | SQL, Params (TFDParams) | ResourceOptions.ParamCreate must stay True (the default). Checked by the QA tests, which run every statement on SQLite. |
| dbExpress | TSQLQuery | SQL, Params (TParams) | dbExpress creates the parameters from the statement text only when SQLConnection is assigned (the connection does not need to be open). Checked by the QA tests. |
| ADO (dbGo) | TADOQuery | SQL, Parameters (TParameters) | Windows only. Checked by the QA tests. |
| ADO (dbGo) | TADODataSet | CommandText, Parameters | The CommandText route. |
| IBX, BDE | TIBQuery, TQuery | SQL, Params (TParams) | Same route as dbExpress. |
| UniDAC, Zeos | TUniQuery, TZQuery | SQL, Params | Same route, by the published properties. |
| Any other | a TDataSet | OnBindParams | A DataSet without such properties raises EsgcGridError (CS_SGC_GRID_SERVER_BIND) unless OnBindParams handles it. |

The parameter values are typed: integers (Int64 when they do not fit an Integer), floats, currency, dates, booleans and text, bound as ftInteger or ftLargeint, ftFloat, ftCurrency, ftDateTime, ftBoolean and ftWideString (ftString before Delphi 2009).

### TsgcGridSQLParams

The parameters of one statement, in OnBindParams and OnExecSQL.

| Member | Description |
| --- | --- |
| Count | The number of parameters. |
| Names[i] | The name without the prefix: p1, p2 and so on. |
| Values[i], DataTypes[i] | The value (a Variant, Null for NULL) and its TsgcGridDataType. |
| ParamPrefix | The placeholder prefix, ':' by default. |

### Writing back

With UpdateTableName and OnExecSQL the grid edits become statements keyed by KeyField: an edit is an UPDATE of the edited fields, a new row an INSERT with DEFAULT VALUES (the new key is unknown, so the rows are asked again), and a deleted row a DELETE. OnExecSQL runs them, usually on a second query component, so the reading query is never disturbed. Without OnExecSQL the provider is read only.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | |
| `bool AutoColumns { get; set; }` | `bool` | When the provider activates on a grid without columns, creates one column per field of SelectSQL (opened with WHERE 1=0), with the data types of TsgcGridSource_DataSet. True by default. |
| `Func<object, string, int, int, string, string> BuildPageSql { get; set; }` | `Func<object, string, int, int, string, string>` | |
| `int CacheBlocks { get; set; }` | `int` | |
| `int CommandTimeout { get; set; }` | `int` | |
| `DbConnection Connection { get; set; }` | `DbConnection` | |
| `Func<DbConnection> ConnectionFactory { get; set; }` | `Func<DbConnection>` | |
| `TsgcGridServerCountMode CountMode { get; set; }` | [TsgcGridServerCountMode](../types/TsgcGridServerCountMode.md) | |
| `TsgcGridSQLDialect Dialect { get; set; }` | [TsgcGridSQLDialect](../types/TsgcGridSQLDialect.md) | The SQL flavour: identifier quotes, paging clause and the average of integer columns. gsdGeneric by default. |
| `Func<object, int, string, string> GetFieldExpression { get; set; }` | `Func<object, int, string, string>` | |
| `object Grid { get; set; }` | `object` | |
| `TsgcGridData GridData { get; set; }` | [TsgcGridData](../types/TsgcGridData.md) | |
| `string KeyField { get; set; }` | `string` | |
| `int MaxFilterValues { get; set; }` | `int` | |
| `int MaxGroups { get; set; }` | `int` | |
| `TsgcGridServerErrorEvent OnFetchError { get; set; }` | [TsgcGridServerErrorEvent](../types/TsgcGridServerErrorEvent.md) | |
| `int PageSize { get; set; }` | `int` | |
| `int PrefetchBlocks { get; set; }` | `int` | |
| `bool QuoteIdentifiers { get; set; }` | `bool` | Quotes the field names: [x] for SQL Server, `x` for MySQL, "x" for the others. False by default. |
| `string SelectSQL { get; set; }` | `string` | A SELECT statement, or a bare table name used verbatim. |
| `int Timeout { get; set; }` | `int` | |
| `string UpdateTableName { get; set; }` | `string` | The table of the UPDATE, INSERT and DELETE statements. Empty (default): read only. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |

