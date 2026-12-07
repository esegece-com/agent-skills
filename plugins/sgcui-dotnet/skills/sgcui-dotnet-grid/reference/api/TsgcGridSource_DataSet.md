# TsgcGridSource_DataSet

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid
host: none (model, shared by every host)
delphi: TsgcGridSource_DataSet (unit sgcGrid_Source_DataSet)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

Fills a grid from any TDataSet, in the unit sgcGrid_Source_DataSet (DB unit only, no VCL or FMX dependency).

### Two-way editing

WriteBack and SyncCursor need SGC_GRID_EDIT, which the Community edition does not define. With WriteBack the source implements IsgcGridEditSink and registers itself on the grid data while it is Active, WriteBack is True and KeyField is set. With SyncCursor it registers as the cursor sink of the grid data (IsgcGridCursorSink) while it is Active, SyncCursor is True and KeyField is set, whatever WriteBack is. The grid data calls the Sink methods, an application does not.

- KeyField is required: each write locates the record by its key. Without a KeyField at activation nothing is written and the edits stay in the grid; when it is cleared later, every write fails with "The DataSet source has no KeyField, changes cannot be written back".
- A failed post cancels the record and the cell keeps its old value. Read-only, calculated and aggregate fields cannot be written, and with WriteBack AutoColumns makes their columns not editable.
- Lookup fields are edited as a pick list of the LookupResultField values, filled at load when the column has no PickList, and a written value stores the matching key in KeyFields.
- Inserted rows are appended and posted at once, with the defaults of OnNewRecord. The grid adds rows with Ins when its AllowInsert is True and deletes them with Ctrl+Del when its AllowDelete is True.

See DataSet Editing for the write rules, the messages and an example.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Loads the dataset when it is open and keeps following it. |
| `bool ApplyFilter { get; set; }` | `bool` | Applies the grid filter to the DataSet, so RecordCount, reports and exports of the DataSet follow the grid. The source chains OnFilterRecord (your handler still runs first) and sets Filtered; switching it off or deactivating restores both. Needs KeyField, ignored without it. Grouping is not applied and no data is written. False by default. All editions. |
| `bool AutoColumns { get; set; }` | `bool` | Create the columns from the fields when the grid has none. True by default. |
| `List<string> BooleanFields { get; set; }` | `List<string>` | Lines `FIELD=TrueValue;FalseValue` (the FieldsAsBoolean syntax of TrDBGrid; field names ignore case) that turn the columns of those fields into check columns with stored values. Applied when AutoColumns creates the columns, and at activation to the columns with an empty TrueValue. The column DataType stays the type of the field. All editions. |
| `DataTable DataSet { get; set; }` | `DataTable` | The source dataset. |
| `object Grid { get; set; }` | `object` | The grid to fill. See IsgcGridDataHost. |
| `TsgcGridData GridData { get; set; }` | [TsgcGridData](../types/TsgcGridData.md) | A data to fill instead of a grid. Public; wins over Grid. |
| `string KeyField { get; set; }` | `string` | The field whose text is the row key. With a key, rows are updated in place and keep their flash, new keys are appended and missing keys deleted. Without a key every load replaces the rows. WriteBack and SyncCursor need it. |
| `bool LiveUpdates { get; set; }` | `bool` | Follow the dataset: a Post, an insert, a delete, a cancel or a refresh re-synchronises the grid. Unposted edits and scrolling are ignored. True by default. |
| `TsgcGridApplySortEvent OnApplySort { get; set; }` | [TsgcGridApplySortEvent](../types/TsgcGridApplySortEvent.md) | Raised after every sort change of the grid with SortFieldNames in aSortFields, empty when there is no sort, so the application can sort the DataSet the way its class supports. The source never sorts a DataSet itself. All editions. |
| `bool WriteBack { get; set; }` | `bool` | Registered. Grid edits, inserts and deletes are posted to the dataset, by KeyField. False by default. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddLookup(string aField, DataTable aLookupTable, string aKeyColumn, string aDisplayColumn)` | `void` | |
| `void Dispose()` | `void` | |
| `void Load()` | `void` | Loads the dataset now. |
| `void Refresh()` | `void` | Reloads when Active. |
| `TsgcGridData ResolveGridData()` | [TsgcGridData](../types/TsgcGridData.md) | |
| `bool SinkDeleteRow(string aKey, ref string aError)` | `bool` | |
| `bool SinkInsertRow(ref string aKey, ref string aError)` | `bool` | |
| `void SinkRowWritten(string aKey)` | `void` | |
| `bool SinkWriteRow(string aKey, string[] aFields, object[] aValues, ref string aError)` | `bool` | |
| `string SortFieldNames()` | `string` | The sort of the grid as field names in sort order, the descending ones with aDescSuffix, for example `Name;Date:D` (the FireDAC IndexFieldNames form). Empty without a sort. All editions. |
| `string SortFieldNames(string aDescSuffix, string aSeparator)` | `string` | The sort of the grid as field names in sort order, the descending ones with aDescSuffix, for example `Name;Date:D` (the FireDAC IndexFieldNames form). Empty without a sort. All editions. |

