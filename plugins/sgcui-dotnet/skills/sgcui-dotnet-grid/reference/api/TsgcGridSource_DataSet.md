# TsgcGridSource_DataSet

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid
host: none (model, shared by every host)
delphi: TsgcGridSource_DataSet (unit sgcGrid_Source_DataSet)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `bool ApplyFilter { get; set; }` | `bool` |
| `bool AutoColumns { get; set; }` | `bool` |
| `List<string> BooleanFields { get; set; }` | `List<string>` |
| `DataTable DataSet { get; set; }` | `DataTable` |
| `object Grid { get; set; }` | `object` |
| `TsgcGridData GridData { get; set; }` | [TsgcGridData](../types/TsgcGridData.md) |
| `string KeyField { get; set; }` | `string` |
| `bool LiveUpdates { get; set; }` | `bool` |
| `TsgcGridApplySortEvent OnApplySort { get; set; }` | [TsgcGridApplySortEvent](../types/TsgcGridApplySortEvent.md) |
| `bool WriteBack { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddLookup(string aField, DataTable aLookupTable, string aKeyColumn, string aDisplayColumn)` | `void` |
| `void Dispose()` | `void` |
| `void Load()` | `void` |
| `void Refresh()` | `void` |
| `TsgcGridData ResolveGridData()` | [TsgcGridData](../types/TsgcGridData.md) |
| `bool SinkDeleteRow(string aKey, ref string aError)` | `bool` |
| `bool SinkInsertRow(ref string aKey, ref string aError)` | `bool` |
| `void SinkRowWritten(string aKey)` | `void` |
| `bool SinkWriteRow(string aKey, string[] aFields, object[] aValues, ref string aError)` | `bool` |
| `string SortFieldNames()` | `string` |
| `string SortFieldNames(string aDescSuffix, string aSeparator)` | `string` |

