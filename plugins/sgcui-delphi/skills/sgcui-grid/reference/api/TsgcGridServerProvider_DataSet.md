# TsgcGridServerProvider_DataSet

unit: sgcGrid_Server_SQL

Add `sgcGrid_Server_SQL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

### Example

```pascal
uses
  SysUtils, Classes, DB, FireDAC.Comp.Client,
  sgcGrid_Columns, sgcGrid_Data, sgcGrid_Server, sgcGrid_Server_SQL,
  sgcGrid_VCL;

procedure TOrdersForm.ShowOrders(Grid: TsgcVCLGrid);
begin
  FProvider := TsgcGridServerProvider_DataSet.Create(Self);
  FProvider.DataSet := FQuery; // a TFDQuery on the connection
  FProvider.SelectSQL.Text := 'SELECT * FROM orders';
  FProvider.Dialect := gsdSQLite;
  FProvider.KeyField := 'id';
  FProvider.UpdateTableName := 'orders'; // with OnExecSQL: writable
  FProvider.OnExecSQL := ExecSQL;
  FProvider.Grid := Grid;
  FProvider.Active := True;
end;

procedure TOrdersForm.ExecSQL(Sender: TObject; const aSQL: string;
  aParams: TsgcGridSQLParams; var aRowsAffected: Integer);
var
  i: Integer;
begin
  FWrite.SQL.Text := aSQL; // a second TFDQuery
  for i := 0 to aParams.Count - 1 do
    FWrite.ParamByName(aParams.Names[i]).Value := aParams.Values[i];
  FWrite.ExecSQL;
  aRowsAffected := FWrite.RowsAffected;
end;
```

The ServerModeAndCards demo (Delphi and C++Builder) uses this provider on a FireDAC SQLite database of 200,000 orders, see Demos.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `DataSet: TDataSet` | `TDataSet` | `__property TDataSet * DataSet;` | The query component that runs the statements. |
| `SelectSQL: TStrings` | `TStrings` | `__property TStrings * SelectSQL;` | A SELECT statement, or a bare table name used verbatim. |
| `Dialect: TsgcGridSQLDialect` | [TsgcGridSQLDialect](../types/TsgcGridSQLDialect.md) | `__property TsgcGridSQLDialect Dialect;` | The SQL flavour: identifier quotes, paging clause and the average of integer columns. gsdGeneric by default. |
| `QuoteIdentifiers: Boolean` | `Boolean` | `__property bool QuoteIdentifiers;` | Quotes the field names: [x] for SQL Server, `x` for MySQL, "x" for the others. False by default. |
| `AutoColumns: Boolean` | `Boolean` | `__property bool AutoColumns;` | When the provider activates on a grid without columns, creates one column per field of SelectSQL (opened with WHERE 1=0), with the data types of TsgcGridSource_DataSet. True by default. |
| `UpdateTableName: string` | `string` | `__property UnicodeString UpdateTableName;` | The table of the UPDATE, INSERT and DELETE statements. Empty (default): read only. |
| `GridData: TsgcGridData` | [TsgcGridData](../types/TsgcGridData.md) | `__property TsgcGridData * GridData;` |  |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |  |
| `Grid: TComponent` | `TComponent` | `__property TComponent * Grid;` |  |
| `KeyField: string` | `string` | `__property UnicodeString KeyField;` |  |
| `PageSize: Integer` | `Integer` | `__property int PageSize;` |  |
| `CacheBlocks: Integer` | `Integer` | `__property int CacheBlocks;` |  |
| `PrefetchBlocks: Integer` | `Integer` | `__property int PrefetchBlocks;` |  |
| `CountMode: TsgcGridServerCountMode` | [TsgcGridServerCountMode](../types/TsgcGridServerCountMode.md) | `__property TsgcGridServerCountMode CountMode;` |  |
| `MaxFilterValues: Integer` | `Integer` | `__property int MaxFilterValues;` |  |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` |  |
| `MaxGroups: Integer` | `Integer` | `__property int MaxGroups;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBindParams: TsgcGridSQLBindParamsEvent` | [TsgcGridSQLBindParamsEvent](../types/TsgcGridSQLBindParamsEvent.md) | `__property TsgcGridSQLBindParamsEvent OnBindParams;` | The parameters of the statement about to open on aDataSet. Bind them and set aHandled to True to skip the default binding. |
| `OnExecSQL: TsgcGridSQLExecEvent` | [TsgcGridSQLExecEvent](../types/TsgcGridSQLExecEvent.md) | `__property TsgcGridSQLExecEvent OnExecSQL;` | Runs a write statement (UPDATE, INSERT or DELETE on UpdateTableName) with aParams. aRowsAffected arrives -1. Raise an exception to fail the write: its message goes back to the grid. Not assigned: read only. |
| `OnBuildPageSQL: TsgcGridSQLPageEvent` | [TsgcGridSQLPageEvent](../types/TsgcGridSQLPageEvent.md) | `__property TsgcGridSQLPageEvent OnBuildPageSQL;` | aSQL is the ordered statement without paging and aPageSQL the statement paged for the Dialect (empty for gsdGeneric). Replace aPageSQL for a database the dialects do not cover. |
| `OnGetFieldExpression: TsgcGridSQLFieldExpressionEvent` | [TsgcGridSQLFieldExpressionEvent](../types/TsgcGridSQLFieldExpressionEvent.md) | `__property TsgcGridSQLFieldExpressionEvent OnGetFieldExpression;` | aExpr holds T.field of the column aCol. Replace it with any SQL expression over the alias T, for a computed or a collated column. |
| `OnFetchError: TsgcGridServerErrorEvent` | [TsgcGridServerErrorEvent](../types/TsgcGridServerErrorEvent.md) | `__property TsgcGridServerErrorEvent OnFetchError;` |  |

