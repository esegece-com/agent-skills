# TsgcGridData

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Overview

The framework neutral, thread-safe row store of sgcGrid, in the unit sgcGrid_Data. Every grid owns one in its Data property, and it can be used on its own, for example with TsgcGridRenderer. Create(nil) creates and owns its own columns.

Rows are kept in insertion order and found by key in O(log n). Row indexes of Cells, CellText, KeyOf, RowOfKey and CellChange are view rows (sorted and filtered); column indexes are Columns indexes, hidden columns included. A read out of range returns Null, an empty string or cdNone and never raises, because a writer thread can delete a row between a count and a read.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool AutoInsert { get; set; }` | `bool` | UpdateRow and UpdateCell insert a missing key. True by default. |
| `TsgcCalcGraph CalcGraph { get; }` | [TsgcCalcGraph](TsgcCalcGraph.md) | |
| `TsgcGridCellFormats CellFormats { get; }` | [TsgcGridCellFormats](TsgcGridCellFormats.md) | Read only. The table of the cell formats, append only, emptied by Clear. Registered edition only. |
| `TsgcGridColumns Columns { get; }` | [TsgcGridColumns](TsgcGridColumns.md) | The columns. |
| `bool DynamicArrays { get; set; }` | `bool` | |
| `IsgcGridEditSink EditSink { get; set; }` | [IsgcGridEditSink](IsgcGridEditSink.md) | The two-way write target. TsgcGridSource_DataSet registers itself here when WriteBack is True. Registered edition only. See DataSet Editing. |
| `string FilterText { get; set; }` | `string` | Keeps the rows whose visible text contains it, case-insensitive. |
| `string FindFilterText { get; set; }` | `string` | The find text when the find panel shows only the matching rows. Combined with FilterText (both must match), same matching. All editions. See Find Panel. |
| `int FirstDayOfWeek { get; set; }` | `int` | The first day of the week of the This week and Last week filter periods: 0 follows the locale, 1 to 7 is an ISO day (1 Monday). The grids forward their FirstDayOfWeek here. All editions. |
| `TsgcGridFormatSettings FormatSettings { get; set; }` | [TsgcGridFormatSettings](TsgcGridFormatSettings.md) | The settings used to format and to parse values. |
| `bool Formulas { get; set; }` | `bool` | A text value that starts with = is a formula, and Cells, CellText, sort, filter, summaries and exports see the computed value. ExcelMode sets it. In Virtual mode a formula text from OnGetValue is evaluated; with an EditSink it has no effect. Column formulas work with or without it. Registered edition only. See Excel Mode. |
| `uint LayoutVersion { get; }` | `uint` | Incremented when the grouping or tree layout of the view rows may have changed: insert, delete, Clear, any view or column change, a change of the grouped columns, and a value change in a column with GroupIndex 0 or more or in a field passed to SetLayoutFields. A value change in any other column keeps it. The line view of the grids reads it. Read only. |
| `int MaxRows { get; set; }` | `int` | 0 unlimited, else the oldest rows are dropped on insert. |
| `TsgcGridChangeEvent OnChange { get; set; }` | [TsgcGridChangeEvent](TsgcGridChangeEvent.md) | gckData, gckView or gckStructure, raised after the lock is released on the writer thread. |
| `TsgcGridFilterRowEvent OnFilterRow { get; set; }` | [TsgcGridFilterRowEvent](TsgcGridFilterRowEvent.md) | Accept or reject a store row. Called with the lock held. |
| `TsgcGridGetTickEvent OnGetTick { get; set; }` | [TsgcGridGetTickEvent](TsgcGridGetTickEvent.md) | Replace the clock of the change stamps, for example in tests. |
| `TsgcGridGetValueEvent OnGetValue { get; set; }` | [TsgcGridGetValueEvent](TsgcGridGetValueEvent.md) | The values of virtual mode. |
| `TsgcGridResolveSheetEvent OnResolveSheet { get; set; }` | [TsgcGridResolveSheetEvent](TsgcGridResolveSheetEvent.md) | Returns the data of a sheet prefix (Sheet2!A1). TsgcGridWorkbook sets it; without it a sheet reference is #REF!. Registered edition only. |
| `bool ServerCountExact { get; }` | `bool` | Read only. The row count is exact, not estimated; True without server mode. Registered edition only. |
| `IsgcGridServerHost ServerHost { get; set; }` | [IsgcGridServerHost](IsgcGridServerHost.md) | The grid that posts the server work to the UI thread. TsgcVCLGrid and TsgcFMXGrid set it. Registered edition only. |
| `bool ServerLoading { get; }` | `bool` | Read only. A request to the provider is pending. Registered edition only. |
| `bool ServerMode { get; }` | `bool` | Read only. True while a server provider is active on the data. Virtual then reads True and VirtualRowCount the server count, OnGetValue and the VirtualRowCount set by the application are ignored, and the reads, GetFilterValues, the summaries and the Edit* write path go to the provider. A row not loaded reads Null. Registered edition only. |
| `TsgcGridServerProvider ServerProvider { get; }` | [TsgcGridServerProvider](TsgcGridServerProvider.md) | Read only. The active provider (a TsgcGridServerProvider), nil without server mode. Registered edition only. |
| `uint ServerQueryVersion { get; }` | `uint` | Read only. Moves with every new query of the provider (sort, filters, texts, grouped columns); 0 without server mode. Registered edition only. |
| `bool Virtual { get; set; }` | `bool` | Virtual mode and its number of rows. See Virtual mode. |
| `int VirtualRowCount { get; set; }` | `int` | Virtual mode and its number of rows. See Virtual mode. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `int AppendRow(string aKey, object[] aValues)` | `int` | Adds a row with the values in column order and returns its store row. An empty key generates a unique key #<n>; an existing key updates that row. |
| `void BeginServerReads()` | `void` | Between them (nested) a read of a row not loaded fetches its page on the calling thread. The grids use them for the exports, Print and the clipboard copy. Registered edition only. |
| `void BeginUpdate()` | `void` | Coalesce changes into one OnChange. |
| `bool CanMoveStoreRows()` | `bool` | |
| `TsgcGridCellChange CellChange(int aRow, int aCol, long aNow)` | [TsgcGridCellChange](TsgcGridCellChange.md) | The Direction (cdNone, cdUp, cdDown, cdChanged) and the Age in milliseconds of the last change of a cell. |
| `TsgcGridCellChange CellChange(int aRow, int aCol)` | [TsgcGridCellChange](TsgcGridCellChange.md) | The Direction (cdNone, cdUp, cdDown, cdChanged) and the Age in milliseconds of the last change of a cell. |
| `int CellClearedFormatId(int aRow, int aCol)` | `int` | |
| `TsgcGridCellFormat CellFormat(int aRow, int aCol)` | [TsgcGridCellFormat](TsgcGridCellFormat.md) | The format of a cell (view row, Columns index). SetCellFormat adds the format to CellFormats; an empty format removes the format of the cell. Not recorded for undo. No formats in Virtual mode. Registered edition only. See Cell Formatting. |
| `int CellFormatId(int aRow, int aCol)` | `int` | The id of the format of a cell in CellFormats, 0 for none. Ids outside 0 to CellFormats.Count are ignored. Registered edition only. |
| `int CellFormatIdByKey(string aKey, string aField)` | `int` | The format id of a cell by row key and field name, 0 or False when the key or the field is missing. Registered edition only. |
| `string CellText(int aRow, int aCol)` | `string` | The value formatted with the DisplayFormat of the column. |
| `object Cells(int aRow, int aCol)` | `object` | The value of a view row. |
| `void Clear()` | `void` | Deletes every row. |
| `void ClearCellFormats()` | `void` | Removes the format of every cell; CellFormats keeps its ids. Registered edition only. |
| `void ClearFilterCondition()` | `void` | Removes the filter condition. |
| `bool ColumnFiltersActive()` | `bool` | True when a column filter (Columns[i].Filter) can remove rows. All editions. |
| `bool DeleteRow(string aKey)` | `bool` | Deletes the row of a key. |
| `bool EditDeleteRow(string aKey, out string aError)` | `bool` | Deletes the row of aKey, through EditSink first when one is set. Registered edition only. |
| `bool EditInsertRow(out string aKey, out string aError)` | `bool` | Adds a row: an empty row with an automatic key, or through EditSink. aKey is the key of the new row. Registered edition only. |
| `bool EditWriteRow(string aKey, string[] aFields, object[] aValues, out string aError)` | `bool` | The write path of the grid editors, paste and undo. Without EditSink it updates the existing row of aKey; with EditSink the sink writes first, without the data lock, and the row is updated only when it succeeds. False with the reason in aError. Registered edition only. |
| `void EndServerReads()` | `void` | Between them (nested) a read of a row not loaded fetches its page on the calling thread. The grids use them for the exports, Print and the clipboard copy. Registered edition only. |
| `void EndUpdate()` | `void` | Coalesce changes into one OnChange. |
| `void GetFilterCondition(TsgcUIFilter aFilter)` | `void` | Copies the filter condition into aFilter, cleared when there is none. aFilter keeps its Fields. |
| `void GetFilterValues(int aCol, TsgcGridFilterValueList aList, bool aCascade)` | `void` | Fills a TsgcGridFilterValueList with the distinct values of the column and their row counts, in one locked scan over the rows that pass the other filters (aCascade) or over all rows. Empty in virtual mode. All editions. See Column Filter. |
| `long GetTick()` | `long` | The monotonic millisecond clock of the change stamps. |
| `int GetViewKeys(int aFirst, int aLast, string[] aKeys)` | `int` | Copies the keys of the view rows aFirst..aLast into aKeys under one lock, much faster than KeyOf per row. Stops at the end of the view or of aKeys and returns the number written; 0 when aFirst is not a view row, and in virtual mode. All editions. |
| `bool HasCellFormats()` | `bool` | True once a cell got a format, until ClearCellFormats or Clear. Registered edition only. |
| `bool HasFilterCondition()` | `bool` | True while a filter condition is set. |
| `int InsertRow(int aStoreIndex, string aKey, object[] aValues)` | `int` | |
| `void InvalidateView()` | `void` | Rebuilds the view, for example after the logic of OnFilterRow changed. |
| `bool IsFormula(int aRow, int aCol)` | `bool` | |
| `bool IsSpilled(int aRow, int aCol)` | `bool` | |
| `bool IsUpdating()` | `bool` | Coalesce changes into one OnChange. |
| `string KeyOf(int aRow)` | `string` | Convert between view rows, store rows and keys. RowOfKey returns -1 when the key is missing or filtered out. |
| `void Lock()` | `void` | Hold the internal lock across several reads. |
| `bool MoveRow(string aKey, int aStoreIndex)` | `bool` | |
| `bool MoveRowByKey(string aKey, int aStoreIndex)` | `bool` | |
| `object RawCells(int aRow, int aCol)` | `object` | |
| `void Recalculate()` | `void` | |
| `int RowCount()` | `int` | The stored rows (VirtualRowCount in virtual mode) and the rows that pass the filter. |
| `int RowOfKey(string aKey)` | `int` | Convert between view rows, store rows and keys. RowOfKey returns -1 when the key is missing or filtered out. |
| `bool ServerEnsureRows(int aFirst, int aLast, bool aWait)` | `bool` | Asks the view rows aFirst to aLast. Without aWait they are asked like the visible rows; with aWait they are fetched on the calling thread, waiting up to the provider Timeout. True when every row is loaded. Registered edition only. |
| `void ServerProcess()` | `void` | UI thread, never inside a paint. Raises the queued errors and asks the count, the summaries and the wanted pages. The grids call it. Registered edition only. |
| `void ServerRefresh()` | `void` | UI thread. Drops every row and the count and asks them again. Registered edition only. |
| `bool ServerRowFailed(int aRow)` | `bool` | The page of the view row aRow failed; ServerRefresh retries. Registered edition only. |
| `bool ServerRowLoaded(int aRow)` | `bool` | The view row aRow is loaded; True without server mode. Registered edition only. |
| `object ServerSummary(int aCol)` | `object` | The footer summary of the column aCol from the provider, Null until it answered. Registered edition only. |
| `void SetCellFormat(int aRow, int aCol, TsgcGridCellFormat aFormat)` | `void` | The format of a cell (view row, Columns index). SetCellFormat adds the format to CellFormats; an empty format removes the format of the cell. Not recorded for undo. No formats in Virtual mode. Registered edition only. See Cell Formatting. |
| `void SetCellFormatId(int aRow, int aCol, int aId)` | `void` | The id of the format of a cell in CellFormats, 0 for none. Ids outside 0 to CellFormats.Count are ignored. Registered edition only. |
| `bool SetCellFormatIdByKey(string aKey, string aField, int aId)` | `bool` | The format id of a cell by row key and field name, 0 or False when the key or the field is missing. Registered edition only. |
| `bool SetFilterCondition(TsgcUIFilter aFilter)` | `bool` | Sets the filter condition: a copy of a TsgcUIFilter tree, tested after the column filters and before OnFilterRow, for what the column filters cannot hold (OR across columns, NOT groups, Like). nil or an empty filter removes it. False, and nothing changes, when the tree does not validate against the fields of the columns. It is compiled again when the columns change, and a field that no column has any more makes it reject every row. It is part of the server query (Registered) and of the rows that ApplyFilter of TsgcGridSource_DataSet mirrors. All editions. See Filter Builder. |
| `void SetLayoutFields(string[] aFields)` | `void` | Fields (FieldName, case-insensitive) whose value changes also move LayoutVersion, like the grouped columns; an empty array clears the list. |
| `void ShareLock(TsgcGridData aOwner)` | `void` | Uses the lock and the calculation serial of aOwner, so a change in any sheet recalculates every formula. TsgcGridWorkbook calls it on every new sheet. Registered edition only. |
| `bool SortActive()` | `bool` | |
| `int StoreCellFormatId(int aStoreRow, int aCol)` | `int` | The format id of a store row. Registered edition only. |
| `object StoreCells(int aStoreRow, int aCol)` | `object` | The value of a store row, for OnFilterRow. |
| `int StoreIndexOfKey(string aKey)` | `int` | |
| `string StoreKeyOf(int aStoreRow)` | `string` | Convert between view rows, store rows and keys. RowOfKey returns -1 when the key is missing or filtered out. |
| `void TableAddListener(TsgcUINotifyEvent aListener)` | `void` | |
| `int TableColCount()` | `int` | |
| `string TableColName(int aCol)` | `string` | |
| `void TableLock()` | `void` | |
| `void TableRemoveListener(TsgcUINotifyEvent aListener)` | `void` | |
| `int TableRowCount()` | `int` | |
| `string TableText(int aRow, int aCol)` | `string` | |
| `void TableUnlock()` | `void` | |
| `object TableValue(int aRow, int aCol)` | `object` | |
| `uint TableVersion()` | `uint` | |
| `void Unlock()` | `void` | Hold the internal lock across several reads. |
| `void UpdateCell(string aKey, string aField, object aValue)` | `void` | Sets one field of a row. |
| `void UpdateRow(string aKey, string[] aFields, object[] aValues)` | `void` | Sets the given fields of a row. Unknown fields are ignored. |
| `void UseInvariantFormat()` | `void` | Sets FormatSettings to a dot decimal separator, a comma thousands separator, yyyy-mm-dd and hh:nn:ss. |
| `int ViewCount()` | `int` | The stored rows (VirtualRowCount in virtual mode) and the rows that pass the filter. |
| `int ViewRow(int aRow)` | `int` | The store row of a view row, -1 when out of range. |

