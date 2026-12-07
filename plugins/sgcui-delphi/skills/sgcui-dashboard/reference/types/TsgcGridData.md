# TsgcGridData

kind: class
unit: sgcGrid_Data

## Overview

The framework neutral, thread-safe row store of sgcGrid, in the unit sgcGrid_Data. Every grid owns one in its Data property, and it can be used on its own, for example with TsgcGridRenderer. Create(nil) creates and owns its own columns.

Rows are kept in insertion order and found by key in O(log n). Row indexes of Cells, CellText, KeyOf, RowOfKey and CellChange are view rows (sorted and filtered); column indexes are Columns indexes, hidden columns included. A read out of range returns Null, an empty string or cdNone and never raises, because a writer thread can delete a row between a count and a read.

### Example

```pascal
uses
  SysUtils,
  sgcGrid_Columns, sgcGrid_Data;

    oData.Columns[1].SortOrder := gsoAscending;
    oData.Lock;
    try
      // view rows: sorted and filtered
      for i := 0 to oData.ViewCount - 1 do
        WriteLn(oData.KeyOf(i), ' = ', oData.CellText[i, 1]);
    finally
      oData.Unlock;
    end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `LayoutVersion: Cardinal (read-only)` | `Cardinal` | Incremented when the grouping or tree layout of the view rows may have changed: insert, delete, Clear, any view or column change, a change of the grouped columns, and a value change in a column with GroupIndex 0 or more or in a field passed to SetLayoutFields. A value change in any other column keeps it. The line view of the grids reads it. Read only. |
| `Columns: TsgcGridColumns (read-only)` | [TsgcGridColumns](./TsgcGridColumns.md) | The columns. |
| `Cells[aRow, aCol: Integer]: Variant (read-only)` | `Variant` | The value of a view row. |
| `RawCells[aRow, aCol: Integer]: Variant (read-only)` | `Variant` |  |
| `CellText[aRow, aCol: Integer]: string (read-only)` | `string` | The value formatted with the DisplayFormat of the column. |
| `StoreCells[aStoreRow, aCol: Integer]: Variant (read-only)` | `Variant` | The value of a store row, for OnFilterRow. |
| `FormatSettings: TFormatSettings` | `TFormatSettings` | The settings used to format and to parse values. |
| `FirstDayOfWeek: Integer` | `Integer` | The first day of the week of the This week and Last week filter periods: 0 follows the locale, 1 to 7 is an ISO day (1 Monday). The grids forward their FirstDayOfWeek here. All editions. |
| `AutoInsert: Boolean` | `Boolean` | UpdateRow and UpdateCell insert a missing key. True by default. |
| `MaxRows: Integer` | `Integer` | 0 unlimited, else the oldest rows are dropped on insert. |
| `FilterText: string` | `string` | Keeps the rows whose visible text contains it, case-insensitive. |
| `FindFilterText: string` | `string` | The find text when the find panel shows only the matching rows. Combined with FilterText (both must match), same matching. All editions. See Find Panel. |
| `Virtual: Boolean` | `Boolean` | Virtual mode and its number of rows. See Virtual mode. |
| `VirtualRowCount: Integer` | `Integer` | Virtual mode and its number of rows. See Virtual mode. |
| `Formulas: Boolean` | `Boolean` | A text value that starts with = is a formula, and Cells, CellText, sort, filter, summaries and exports see the computed value. ExcelMode sets it. In Virtual mode a formula text from OnGetValue is evaluated; with an EditSink it has no effect. Column formulas work with or without it. Registered edition only. See Excel Mode. |
| `CursorSink: IsgcGridCursorSink` | [IsgcGridCursorSink](./IsgcGridCursorSink.md) | The cursor sync target. TsgcGridSource_DataSet registers itself here with SyncCursor, whatever WriteBack is (Registered edition). When it is set, the focus calls go to it instead of EditSink. Declared in every edition. |
| `CellFormats: TsgcGridCellFormats (read-only)` | [TsgcGridCellFormats](./TsgcGridCellFormats.md) | Read only. The table of the cell formats, append only, emptied by Clear. Registered edition only. |
| `CalcGraph: TsgcCalcGraph (read-only)` | [TsgcCalcGraph](./TsgcCalcGraph.md) |  |
| `DynamicArrays: Boolean` | `Boolean` |  |
| `ServerMode: Boolean (read-only)` | `Boolean` | Read only. True while a server provider is active on the data. Virtual then reads True and VirtualRowCount the server count, OnGetValue and the VirtualRowCount set by the application are ignored, and the reads, GetFilterValues, the summaries and the Edit* write path go to the provider. A row not loaded reads Null. Registered edition only. |
| `ServerProvider: TComponent (read-only)` | `TComponent` | Read only. The active provider (a TsgcGridServerProvider), nil without server mode. Registered edition only. |
| `ServerHost: IsgcGridServerHost` | [IsgcGridServerHost](./IsgcGridServerHost.md) | The grid that posts the server work to the UI thread. TsgcVCLGrid and TsgcFMXGrid set it. Registered edition only. |
| `ServerLoading: Boolean (read-only)` | `Boolean` | Read only. A request to the provider is pending. Registered edition only. |
| `ServerCountExact: Boolean (read-only)` | `Boolean` | Read only. The row count is exact, not estimated; True without server mode. Registered edition only. |
| `ServerQueryVersion: Cardinal (read-only)` | `Cardinal` | Read only. Moves with every new query of the provider (sort, filters, texts, grouped columns); 0 without server mode. Registered edition only. |
| `EditSink: IsgcGridEditSink` | [IsgcGridEditSink](./IsgcGridEditSink.md) | The two-way write target. TsgcGridSource_DataSet registers itself here when WriteBack is True. Registered edition only. See DataSet Editing. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnChange: TsgcGridChangeEvent` | [TsgcGridChangeEvent](./TsgcGridChangeEvent.md) | gckData, gckView or gckStructure, raised after the lock is released on the writer thread. |
| `OnFilterRow: TsgcGridFilterRowEvent` | [TsgcGridFilterRowEvent](./TsgcGridFilterRowEvent.md) | Accept or reject a store row. Called with the lock held. |
| `OnGetValue: TsgcGridGetValueEvent` | [TsgcGridGetValueEvent](./TsgcGridGetValueEvent.md) | The values of virtual mode. |
| `OnGetTick: TsgcGridGetTickEvent` | [TsgcGridGetTickEvent](./TsgcGridGetTickEvent.md) | Replace the clock of the change stamps, for example in tests. |
| `OnResolveSheet: TsgcGridResolveSheetEvent` | [TsgcGridResolveSheetEvent](./TsgcGridResolveSheetEvent.md) | Returns the data of a sheet prefix (Sheet2!A1). TsgcGridWorkbook sets it; without it a sheet reference is #REF!. Registered edition only. |

## Methods

```pascal
procedure Lock;
procedure Unlock;
procedure BeginUpdate;
procedure EndUpdate;
function IsUpdating: Boolean;
function AppendRow(const aKey: string; const aValues: array of Variant): Integer;
procedure UpdateRow(const aKey: string; const aFields: array of string; const aValues: array of Variant);
procedure UpdateCell(const aKey, aField: string; const aValue: Variant);
function DeleteRow(const aKey: string): Boolean;
procedure Clear;
function RowCount: Integer;
function ViewCount: Integer;
function ViewRow(aRow: Integer): Integer;
function KeyOf(aRow: Integer): string;
function FieldValue(aRow: Integer; const aFieldName: string): Variant;
function GetViewKeys(aFirst, aLast: Integer; var aKeys: array of string): Integer;
function RowOfKey(const aKey: string): Integer;
function StoreKeyOf(aStoreRow: Integer): string;
function CellChange(aRow, aCol: Integer; aNow: Int64): TsgcGridCellChange;
function CellChange(aRow, aCol: Integer): TsgcGridCellChange;
function GetTick: Int64;
procedure InvalidateView;
procedure UseInvariantFormat;
function ColumnFiltersActive: Boolean;
procedure GetFilterValues(aCol: Integer; aList: TsgcGridFilterValueList; aCascade: Boolean = True);
function SetFilterCondition(aFilter: TsgcUIFilter): Boolean;
procedure ClearFilterCondition;
function HasFilterCondition: Boolean;
procedure GetFilterCondition(aFilter: TsgcUIFilter);
procedure SetLayoutFields(const aFields: array of string);
function IsFormula(aRow, aCol: Integer): Boolean;
procedure FocusRowChanged(const aKey: string);
function CellFormatId(aRow, aCol: Integer): Integer;
procedure SetCellFormatId(aRow, aCol, aId: Integer);
function CellFormat(aRow, aCol: Integer): TsgcGridCellFormat;
function CellClearedFormatId(aRow, aCol: Integer): Integer;
procedure SetCellFormat(aRow, aCol: Integer; const aFormat: TsgcGridCellFormat);
function StoreCellFormatId(aStoreRow, aCol: Integer): Integer;
function CellFormatIdByKey(const aKey, aField: string): Integer;
function SetCellFormatIdByKey(const aKey, aField: string; aId: Integer): Boolean;
function HasCellFormats: Boolean;
procedure ClearCellFormats;
procedure ShareLock(aOwner: TsgcGridData);
function IsSpilled(aRow, aCol: Integer): Boolean;
procedure Recalculate;
procedure ServerRefresh;
procedure ServerProcess;
function ServerRowLoaded(aRow: Integer): Boolean;
function ServerRowFailed(aRow: Integer): Boolean;
function ServerEnsureRows(aFirst, aLast: Integer; aWait: Boolean = False): Boolean;
function ServerSummary(aCol: Integer): Variant;
procedure BeginServerReads;
procedure EndServerReads;
function EditWriteRow(const aKey: string; const aFields: array of string; const aValues: array of Variant; out aError: string): Boolean;
function EditInsertRow(out aKey: string; out aError: string): Boolean;
function EditDeleteRow(const aKey: string; out aError: string): Boolean;
procedure EditFocusRow(const aKey: string);
function MoveRowByKey(const aKey: string; aStoreIndex: Integer): Boolean;
function StoreIndexOfKey(const aKey: string): Integer;
function SortActive: Boolean;
function CanMoveStoreRows: Boolean;
function TableRowCount: Integer;
function TableColCount: Integer;
function TableColName(aCol: Integer): string;
function TableValue(aRow, aCol: Integer): Variant;
function TableText(aRow, aCol: Integer): string;
procedure TableLock;
procedure TableUnlock;
function TableVersion: Cardinal;
procedure TableAddListener(aListener: TNotifyEvent);
procedure TableRemoveListener(aListener: TNotifyEvent);
```

| Methods | Description |
| --- | --- |
| `Lock` | Hold the internal lock across several reads. |
| `Unlock` | Hold the internal lock across several reads. |
| `BeginUpdate` | Coalesce changes into one OnChange. |
| `EndUpdate` | Coalesce changes into one OnChange. |
| `IsUpdating` | Coalesce changes into one OnChange. |
| `AppendRow` | Adds a row with the values in column order and returns its store row. An empty key generates a unique key #<n>; an existing key updates that row. |
| `UpdateRow` | Sets the given fields of a row. Unknown fields are ignored. |
| `UpdateCell` | Sets one field of a row. |
| `DeleteRow` | Deletes the row of a key. |
| `Clear` | Deletes every row. |
| `RowCount` | The stored rows (VirtualRowCount in virtual mode) and the rows that pass the filter. |
| `ViewCount` | The stored rows (VirtualRowCount in virtual mode) and the rows that pass the filter. |
| `ViewRow` | The store row of a view row, -1 when out of range. |
| `KeyOf` | Convert between view rows, store rows and keys. RowOfKey returns -1 when the key is missing or filtered out. |
| `GetViewKeys` | Copies the keys of the view rows aFirst..aLast into aKeys under one lock, much faster than KeyOf per row. Stops at the end of the view or of aKeys and returns the number written; 0 when aFirst is not a view row, and in virtual mode. All editions. |
| `RowOfKey` | Convert between view rows, store rows and keys. RowOfKey returns -1 when the key is missing or filtered out. |
| `StoreKeyOf` | Convert between view rows, store rows and keys. RowOfKey returns -1 when the key is missing or filtered out. |
| `CellChange` | The Direction (cdNone, cdUp, cdDown, cdChanged) and the Age in milliseconds of the last change of a cell. |
| `GetTick` | The monotonic millisecond clock of the change stamps. |
| `InvalidateView` | Rebuilds the view, for example after the logic of OnFilterRow changed. |
| `UseInvariantFormat` | Sets FormatSettings to a dot decimal separator, a comma thousands separator, yyyy-mm-dd and hh:nn:ss. |
| `ColumnFiltersActive` | True when a column filter (Columns[i].Filter) can remove rows. All editions. |
| `GetFilterValues` | Fills a TsgcGridFilterValueList with the distinct values of the column and their row counts, in one locked scan over the rows that pass the other filters (aCascade) or over all rows. Empty in virtual mode. All editions. See Column Filter. |
| `SetFilterCondition` | Sets the filter condition: a copy of a TsgcUIFilter tree, tested after the column filters and before OnFilterRow, for what the column filters cannot hold (OR across columns, NOT groups, Like). nil or an empty filter removes it. False, and nothing changes, when the tree does not validate against the fields of the columns. It is compiled again when the columns change, and a field that no column has any more makes it reject every row. It is part of the server query (Registered) and of the rows that ApplyFilter of TsgcGridSource_DataSet mirrors. All editions. See Filter Builder. |
| `ClearFilterCondition` | Removes the filter condition. |
| `HasFilterCondition` | True while a filter condition is set. |
| `GetFilterCondition` | Copies the filter condition into aFilter, cleared when there is none. aFilter keeps its Fields. |
| `SetLayoutFields` | Fields (FieldName, case-insensitive) whose value changes also move LayoutVersion, like the grouped columns; an empty array clears the list. |
| `FocusRowChanged` | Tells CursorSink, or else EditSink, that the grid focused the row of aKey (cursor sync). The grids call it. Declared in every edition. |
| `CellFormatId` | The id of the format of a cell in CellFormats, 0 for none. Ids outside 0 to CellFormats.Count are ignored. Registered edition only. |
| `SetCellFormatId` | The id of the format of a cell in CellFormats, 0 for none. Ids outside 0 to CellFormats.Count are ignored. Registered edition only. |
| `CellFormat` | The format of a cell (view row, Columns index). SetCellFormat adds the format to CellFormats; an empty format removes the format of the cell. Not recorded for undo. No formats in Virtual mode. Registered edition only. See Cell Formatting. |
| `SetCellFormat` | The format of a cell (view row, Columns index). SetCellFormat adds the format to CellFormats; an empty format removes the format of the cell. Not recorded for undo. No formats in Virtual mode. Registered edition only. See Cell Formatting. |
| `StoreCellFormatId` | The format id of a store row. Registered edition only. |
| `CellFormatIdByKey` | The format id of a cell by row key and field name, 0 or False when the key or the field is missing. Registered edition only. |
| `SetCellFormatIdByKey` | The format id of a cell by row key and field name, 0 or False when the key or the field is missing. Registered edition only. |
| `HasCellFormats` | True once a cell got a format, until ClearCellFormats or Clear. Registered edition only. |
| `ClearCellFormats` | Removes the format of every cell; CellFormats keeps its ids. Registered edition only. |
| `ShareLock` | Uses the lock and the calculation serial of aOwner, so a change in any sheet recalculates every formula. TsgcGridWorkbook calls it on every new sheet. Registered edition only. |
| `ServerRefresh` | UI thread. Drops every row and the count and asks them again. Registered edition only. |
| `ServerProcess` | UI thread, never inside a paint. Raises the queued errors and asks the count, the summaries and the wanted pages. The grids call it. Registered edition only. |
| `ServerRowLoaded` | The view row aRow is loaded; True without server mode. Registered edition only. |
| `ServerRowFailed` | The page of the view row aRow failed; ServerRefresh retries. Registered edition only. |
| `ServerEnsureRows` | Asks the view rows aFirst to aLast. Without aWait they are asked like the visible rows; with aWait they are fetched on the calling thread, waiting up to the provider Timeout. True when every row is loaded. Registered edition only. |
| `ServerSummary` | The footer summary of the column aCol from the provider, Null until it answered. Registered edition only. |
| `BeginServerReads` | Between them (nested) a read of a row not loaded fetches its page on the calling thread. The grids use them for the exports, Print and the clipboard copy. Registered edition only. |
| `EndServerReads` | Between them (nested) a read of a row not loaded fetches its page on the calling thread. The grids use them for the exports, Print and the clipboard copy. Registered edition only. |
| `EditWriteRow` | The write path of the grid editors, paste and undo. Without EditSink it updates the existing row of aKey; with EditSink the sink writes first, without the data lock, and the row is updated only when it succeeds. False with the reason in aError. Registered edition only. |
| `EditInsertRow` | Adds a row: an empty row with an automatic key, or through EditSink. aKey is the key of the new row. Registered edition only. |
| `EditDeleteRow` | Deletes the row of aKey, through EditSink first when one is set. Registered edition only. |
| `EditFocusRow` | Calls FocusRowChanged. Registered edition only. |

## Method details

### Lock

Hold the internal lock across several reads.

```pascal
procedure Lock;
```

```cpp
void __fastcall Lock();
```

### Unlock

Hold the internal lock across several reads.

```pascal
procedure Unlock;
```

```cpp
void __fastcall Unlock();
```

### BeginUpdate

Coalesce changes into one OnChange.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Coalesce changes into one OnChange.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### IsUpdating

Coalesce changes into one OnChange.

```pascal
function IsUpdating: Boolean;
```

```cpp
bool __fastcall IsUpdating();
```

### AppendRow

Adds a row with the values in column order and returns its store row. An empty key generates a unique key #<n>; an existing key updates that row.

```pascal
function AppendRow(const aKey: string; const aValues: array of Variant): Integer;
```

```cpp
int __fastcall AppendRow(const UnicodeString aKey, const System::Variant *aValues, const NativeInt aValues_High);
```

**Returns:** Integer

### UpdateRow

Sets the given fields of a row. Unknown fields are ignored.

```pascal
procedure UpdateRow(const aKey: string; const aFields: array of string; const aValues: array of Variant);
```

```cpp
void __fastcall UpdateRow(const UnicodeString aKey, const UnicodeString *aFields, const NativeInt aFields_High, const System::Variant *aValues, const NativeInt aValues_High);
```

### UpdateCell

Sets one field of a row.

```pascal
procedure UpdateCell(const aKey, aField: string; const aValue: Variant);
```

```cpp
void __fastcall UpdateCell(const UnicodeString aKey, const UnicodeString aField, const System::Variant &aValue);
```

### DeleteRow

Deletes the row of a key.

```pascal
function DeleteRow(const aKey: string): Boolean;
```

```cpp
bool __fastcall DeleteRow(const UnicodeString aKey);
```

**Returns:** Boolean

### Clear

Deletes every row.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### RowCount

The stored rows (VirtualRowCount in virtual mode) and the rows that pass the filter.

```pascal
function RowCount: Integer;
```

```cpp
int __fastcall RowCount();
```

**Returns:** Integer

### ViewCount

The stored rows (VirtualRowCount in virtual mode) and the rows that pass the filter.

```pascal
function ViewCount: Integer;
```

```cpp
int __fastcall ViewCount();
```

**Returns:** Integer

### ViewRow

The store row of a view row, -1 when out of range.

```pascal
function ViewRow(aRow: Integer): Integer;
```

```cpp
int __fastcall ViewRow(int aRow);
```

**Returns:** Integer

### KeyOf

Convert between view rows, store rows and keys. RowOfKey returns -1 when the key is missing or filtered out.

```pascal
function KeyOf(aRow: Integer): string;
```

```cpp
UnicodeString __fastcall KeyOf(int aRow);
```

### GetViewKeys

Copies the keys of the view rows aFirst..aLast into aKeys under one lock, much faster than KeyOf per row. Stops at the end of the view or of aKeys and returns the number written; 0 when aFirst is not a view row, and in virtual mode. All editions.

```pascal
function GetViewKeys(aFirst, aLast: Integer; var aKeys: array of string): Integer;
```

```cpp
int __fastcall GetViewKeys(int aFirst, int aLast, UnicodeString *aKeys, const NativeInt aKeys_High);
```

**Returns:** Integer

### RowOfKey

Convert between view rows, store rows and keys. RowOfKey returns -1 when the key is missing or filtered out.

```pascal
function RowOfKey(const aKey: string): Integer;
```

```cpp
int __fastcall RowOfKey(const UnicodeString aKey);
```

### StoreKeyOf

Convert between view rows, store rows and keys. RowOfKey returns -1 when the key is missing or filtered out.

```pascal
function StoreKeyOf(aStoreRow: Integer): string;
```

```cpp
UnicodeString __fastcall StoreKeyOf(int aStoreRow);
```

### CellChange

The Direction (cdNone, cdUp, cdDown, cdChanged) and the Age in milliseconds of the last change of a cell.

```pascal
function CellChange(aRow, aCol: Integer; aNow: Int64): TsgcGridCellChange;
function CellChange(aRow, aCol: Integer): TsgcGridCellChange;
```

```cpp
TsgcGridCellChange __fastcall CellChange(int aRow, int aCol, long long aNow);
TsgcGridCellChange __fastcall CellChange(int aRow, int aCol);
```

**Returns:** TsgcGridCellChange

### GetTick

The monotonic millisecond clock of the change stamps.

```pascal
function GetTick: Int64;
```

```cpp
long long __fastcall GetTick();
```

**Returns:** Int64

### InvalidateView

Rebuilds the view, for example after the logic of OnFilterRow changed.

```pascal
procedure InvalidateView;
```

```cpp
void __fastcall InvalidateView();
```

### UseInvariantFormat

Sets FormatSettings to a dot decimal separator, a comma thousands separator, yyyy-mm-dd and hh:nn:ss.

```pascal
procedure UseInvariantFormat;
```

```cpp
void __fastcall UseInvariantFormat();
```

### ColumnFiltersActive

True when a column filter (Columns[i].Filter) can remove rows. All editions.

```pascal
function ColumnFiltersActive: Boolean;
```

```cpp
bool __fastcall ColumnFiltersActive();
```

**Returns:** Boolean

### GetFilterValues

Fills a TsgcGridFilterValueList with the distinct values of the column and their row counts, in one locked scan over the rows that pass the other filters (aCascade) or over all rows. Empty in virtual mode. All editions. See Column Filter.

```pascal
procedure GetFilterValues(aCol: Integer; aList: TsgcGridFilterValueList; aCascade: Boolean = True);
```

```cpp
void __fastcall GetFilterValues(int aCol, TsgcGridFilterValueList * aList, bool aCascade = True);
```

### SetFilterCondition

Sets the filter condition: a copy of a TsgcUIFilter tree, tested after the column filters and before OnFilterRow, for what the column filters cannot hold (OR across columns, NOT groups, Like). nil or an empty filter removes it. False, and nothing changes, when the tree does not validate against the fields of the columns. It is compiled again when the columns change, and a field that no column has any more makes it reject every row. It is part of the server query (Registered) and of the rows that ApplyFilter of TsgcGridSource_DataSet mirrors. All editions. See Filter Builder.

```pascal
function SetFilterCondition(aFilter: TsgcUIFilter): Boolean;
```

```cpp
bool __fastcall SetFilterCondition(TsgcUIFilter * aFilter);
```

**Returns:** Boolean

### ClearFilterCondition

Removes the filter condition.

```pascal
procedure ClearFilterCondition;
```

```cpp
void __fastcall ClearFilterCondition();
```

### HasFilterCondition

True while a filter condition is set.

```pascal
function HasFilterCondition: Boolean;
```

```cpp
bool __fastcall HasFilterCondition();
```

**Returns:** Boolean

### GetFilterCondition

Copies the filter condition into aFilter, cleared when there is none. aFilter keeps its Fields.

```pascal
procedure GetFilterCondition(aFilter: TsgcUIFilter);
```

```cpp
void __fastcall GetFilterCondition(TsgcUIFilter * aFilter);
```

### SetLayoutFields

Fields (FieldName, case-insensitive) whose value changes also move LayoutVersion, like the grouped columns; an empty array clears the list.

```pascal
procedure SetLayoutFields(const aFields: array of string);
```

```cpp
void __fastcall SetLayoutFields(const UnicodeString *aFields, const NativeInt aFields_High);
```

### FocusRowChanged

Tells CursorSink, or else EditSink, that the grid focused the row of aKey (cursor sync). The grids call it. Declared in every edition.

```pascal
procedure FocusRowChanged(const aKey: string);
```

```cpp
void __fastcall FocusRowChanged(const UnicodeString aKey);
```

### CellFormatId

The id of the format of a cell in CellFormats, 0 for none. Ids outside 0 to CellFormats.Count are ignored. Registered edition only.

```pascal
function CellFormatId(aRow, aCol: Integer): Integer;
```

```cpp
int __fastcall CellFormatId(int aRow, int aCol);
```

**Returns:** Integer

### SetCellFormatId

The id of the format of a cell in CellFormats, 0 for none. Ids outside 0 to CellFormats.Count are ignored. Registered edition only.

```pascal
procedure SetCellFormatId(aRow, aCol, aId: Integer);
```

```cpp
void __fastcall SetCellFormatId(int aRow, int aCol, int aId);
```

### CellFormat

The format of a cell (view row, Columns index). SetCellFormat adds the format to CellFormats; an empty format removes the format of the cell. Not recorded for undo. No formats in Virtual mode. Registered edition only. See Cell Formatting.

```pascal
function CellFormat(aRow, aCol: Integer): TsgcGridCellFormat;
```

```cpp
TsgcGridCellFormat __fastcall CellFormat(int aRow, int aCol);
```

**Returns:** TsgcGridCellFormat

### SetCellFormat

The format of a cell (view row, Columns index). SetCellFormat adds the format to CellFormats; an empty format removes the format of the cell. Not recorded for undo. No formats in Virtual mode. Registered edition only. See Cell Formatting.

```pascal
procedure SetCellFormat(aRow, aCol: Integer; const aFormat: TsgcGridCellFormat);
```

```cpp
void __fastcall SetCellFormat(int aRow, int aCol, const TsgcGridCellFormat &aFormat);
```

### StoreCellFormatId

The format id of a store row. Registered edition only.

```pascal
function StoreCellFormatId(aStoreRow, aCol: Integer): Integer;
```

```cpp
int __fastcall StoreCellFormatId(int aStoreRow, int aCol);
```

**Returns:** Integer

### CellFormatIdByKey

The format id of a cell by row key and field name, 0 or False when the key or the field is missing. Registered edition only.

```pascal
function CellFormatIdByKey(const aKey, aField: string): Integer;
```

```cpp
int __fastcall CellFormatIdByKey(const UnicodeString aKey, const UnicodeString aField);
```

**Returns:** Integer, Boolean

### SetCellFormatIdByKey

The format id of a cell by row key and field name, 0 or False when the key or the field is missing. Registered edition only.

```pascal
function SetCellFormatIdByKey(const aKey, aField: string; aId: Integer): Boolean;
```

```cpp
bool __fastcall SetCellFormatIdByKey(const UnicodeString aKey, const UnicodeString aField, int aId);
```

**Returns:** Integer, Boolean

### HasCellFormats

True once a cell got a format, until ClearCellFormats or Clear. Registered edition only.

```pascal
function HasCellFormats: Boolean;
```

```cpp
bool __fastcall HasCellFormats();
```

**Returns:** Boolean

### ClearCellFormats

Removes the format of every cell; CellFormats keeps its ids. Registered edition only.

```pascal
procedure ClearCellFormats;
```

```cpp
void __fastcall ClearCellFormats();
```

### ShareLock

Uses the lock and the calculation serial of aOwner, so a change in any sheet recalculates every formula. TsgcGridWorkbook calls it on every new sheet. Registered edition only.

```pascal
procedure ShareLock(aOwner: TsgcGridData);
```

```cpp
void __fastcall ShareLock(TsgcGridData * aOwner);
```

### ServerRefresh

UI thread. Drops every row and the count and asks them again. Registered edition only.

```pascal
procedure ServerRefresh;
```

```cpp
void __fastcall ServerRefresh();
```

### ServerProcess

UI thread, never inside a paint. Raises the queued errors and asks the count, the summaries and the wanted pages. The grids call it. Registered edition only.

```pascal
procedure ServerProcess;
```

```cpp
void __fastcall ServerProcess();
```

### ServerRowLoaded

The view row aRow is loaded; True without server mode. Registered edition only.

```pascal
function ServerRowLoaded(aRow: Integer): Boolean;
```

```cpp
bool __fastcall ServerRowLoaded(int aRow);
```

**Returns:** Boolean

### ServerRowFailed

The page of the view row aRow failed; ServerRefresh retries. Registered edition only.

```pascal
function ServerRowFailed(aRow: Integer): Boolean;
```

```cpp
bool __fastcall ServerRowFailed(int aRow);
```

**Returns:** Boolean

### ServerEnsureRows

Asks the view rows aFirst to aLast. Without aWait they are asked like the visible rows; with aWait they are fetched on the calling thread, waiting up to the provider Timeout. True when every row is loaded. Registered edition only.

```pascal
function ServerEnsureRows(aFirst, aLast: Integer; aWait: Boolean = False): Boolean;
```

```cpp
bool __fastcall ServerEnsureRows(int aFirst, int aLast, bool aWait = False);
```

**Returns:** Boolean

### ServerSummary

The footer summary of the column aCol from the provider, Null until it answered. Registered edition only.

```pascal
function ServerSummary(aCol: Integer): Variant;
```

```cpp
System::Variant __fastcall ServerSummary(int aCol);
```

**Returns:** Variant

### BeginServerReads

Between them (nested) a read of a row not loaded fetches its page on the calling thread. The grids use them for the exports, Print and the clipboard copy. Registered edition only.

```pascal
procedure BeginServerReads;
```

```cpp
void __fastcall BeginServerReads();
```

### EndServerReads

Between them (nested) a read of a row not loaded fetches its page on the calling thread. The grids use them for the exports, Print and the clipboard copy. Registered edition only.

```pascal
procedure EndServerReads;
```

```cpp
void __fastcall EndServerReads();
```

### EditWriteRow

The write path of the grid editors, paste and undo. Without EditSink it updates the existing row of aKey; with EditSink the sink writes first, without the data lock, and the row is updated only when it succeeds. False with the reason in aError. Registered edition only.

```pascal
function EditWriteRow(const aKey: string; const aFields: array of string; const aValues: array of Variant; out aError: string): Boolean;
```

```cpp
bool __fastcall EditWriteRow(const UnicodeString aKey, const UnicodeString *aFields, const NativeInt aFields_High, const System::Variant *aValues, const NativeInt aValues_High, UnicodeString &aError);
```

**Returns:** Boolean

### EditInsertRow

Adds a row: an empty row with an automatic key, or through EditSink. aKey is the key of the new row. Registered edition only.

```pascal
function EditInsertRow(out aKey: string; out aError: string): Boolean;
```

```cpp
bool __fastcall EditInsertRow(UnicodeString &aKey, UnicodeString &aError);
```

**Returns:** Boolean

### EditDeleteRow

Deletes the row of aKey, through EditSink first when one is set. Registered edition only.

```pascal
function EditDeleteRow(const aKey: string; out aError: string): Boolean;
```

```cpp
bool __fastcall EditDeleteRow(const UnicodeString aKey, UnicodeString &aError);
```

**Returns:** Boolean

### EditFocusRow

Calls FocusRowChanged. Registered edition only.

```pascal
procedure EditFocusRow(const aKey: string);
```

```cpp
void __fastcall EditFocusRow(const UnicodeString aKey);
```

