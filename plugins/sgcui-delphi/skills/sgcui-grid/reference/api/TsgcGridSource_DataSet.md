# TsgcGridSource_DataSet

unit: sgcGrid_Source_DataSet

Add `sgcGrid_Source_DataSet` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Fills a grid from any TDataSet, in the unit sgcGrid_Source_DataSet (DB unit only, no VCL or FMX dependency).

### Two-way editing

WriteBack and SyncCursor need SGC_GRID_EDIT, which the Community edition does not define. With WriteBack the source implements IsgcGridEditSink and registers itself on the grid data while it is Active, WriteBack is True and KeyField is set. With SyncCursor it registers as the cursor sink of the grid data (IsgcGridCursorSink) while it is Active, SyncCursor is True and KeyField is set, whatever WriteBack is. The grid data calls the Sink methods, an application does not.

- KeyField is required: each write locates the record by its key. Without a KeyField at activation nothing is written and the edits stay in the grid; when it is cleared later, every write fails with "The DataSet source has no KeyField, changes cannot be written back".
- A failed post cancels the record and the cell keeps its old value. Read-only, calculated and aggregate fields cannot be written, and with WriteBack AutoColumns makes their columns not editable.
- Lookup fields are edited as a pick list of the LookupResultField values, filled at load when the column has no PickList, and a written value stores the matching key in KeyFields.
- Inserted rows are appended and posted at once, with the defaults of OnNewRecord. The grid adds rows with Ins when its AllowInsert is True and deletes them with Ctrl+Del when its AllowDelete is True.

See DataSet Editing for the write rules, the messages and an example.

### Example

```pascal
uses
  Windows, SysUtils, Classes, Variants, Forms, Controls, DB,
  sgcUICore_Canvas, sgcUICore_Theme, sgcUICore_Table, sgcGrid_Columns,
  sgcGrid_Data, sgcGrid_Format, sgcGrid_Render, sgcGrid_IO,
  sgcGrid_Source_DataSet, sgcGrid_VCL;

function BindDataSet(Grid: TsgcVCLGrid; DataSet: TDataSet)
  : TsgcGridSource_DataSet;
begin
  Result := TsgcGridSource_DataSet.Create(Grid.Owner);
  Result.Grid := Grid;
  Result.DataSet := DataSet;
  Result.KeyField := 'ID'; // rows are updated in place by ID
  Result.AutoColumns := True; // columns from the fields when the grid has none
  Result.LiveUpdates := True; // follow Post, Delete and Refresh
  Result.Active := True;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `GridData: TsgcGridData` | [TsgcGridData](../types/TsgcGridData.md) | `__property TsgcGridData * GridData;` | A data to fill instead of a grid. Public; wins over Grid. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Loads the dataset when it is open and keeps following it. |
| `ApplyFilter: Boolean` | `Boolean` | `__property bool ApplyFilter;` | Applies the grid filter to the DataSet, so RecordCount, reports and exports of the DataSet follow the grid. The source chains OnFilterRecord (your handler still runs first) and sets Filtered; switching it off or deactivating restores both. Needs KeyField, ignored without it. Grouping is not applied and no data is written. False by default. All editions. |
| `AutoColumns: Boolean` | `Boolean` | `__property bool AutoColumns;` | Create the columns from the fields when the grid has none. True by default. |
| `BooleanFields: TStrings` | `TStrings` | `__property TStrings * BooleanFields;` | Lines `FIELD=TrueValue;FalseValue` (the FieldsAsBoolean syntax of TrDBGrid; field names ignore case) that turn the columns of those fields into check columns with stored values. Applied when AutoColumns creates the columns, and at activation to the columns with an empty TrueValue. The column DataType stays the type of the field. All editions. |
| `DataSet: TDataSet` | `TDataSet` | `__property TDataSet * DataSet;` | The source dataset. |
| `Grid: TComponent` | `TComponent` | `__property TComponent * Grid;` | The grid to fill. See IsgcGridDataHost. |
| `KeyField: string` | `string` | `__property UnicodeString KeyField;` | The field whose text is the row key. With a key, rows are updated in place and keep their flash, new keys are appended and missing keys deleted. Without a key every load replaces the rows. WriteBack and SyncCursor need it. |
| `LiveUpdates: Boolean` | `Boolean` | `__property bool LiveUpdates;` | Follow the dataset: a Post, an insert, a delete, a cancel or a refresh re-synchronises the grid. Unposted edits and scrolling are ignored. True by default. |
| `SyncCursor: Boolean` | `Boolean` | `__property bool SyncCursor;` | Registered. The current record and the focused grid row follow each other, in both directions. Needs Grid and KeyField. It works with WriteBack False too (it moves the cursor and never writes data), so a read only grid can drive the current record. False by default. |
| `WriteBack: Boolean` | `Boolean` | `__property bool WriteBack;` | Registered. Grid edits, inserts and deletes are posted to the dataset, by KeyField. False by default. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnApplySort: TsgcGridApplySortEvent` | [TsgcGridApplySortEvent](../types/TsgcGridApplySortEvent.md) | `__property TsgcGridApplySortEvent OnApplySort;` | Raised after every sort change of the grid with SortFieldNames in aSortFields, empty when there is no sort, so the application can sort the DataSet the way its class supports. The source never sorts a DataSet itself. All editions. |

## Methods

Delphi

```pascal
function ResolveGridData: TsgcGridData;
class function FieldTypeToDataType(aFieldType: TFieldType): TsgcGridDataType;
procedure Load;
procedure Refresh;
function SortFieldNames(const aDescSuffix: string = ':D'; const aSeparator: string = ';'): string;
function SinkWriteRow(const aKey: string; const aFields: array of string; const aValues: array of Variant; var aError: string): Boolean;
function SinkInsertRow(var aKey: string; var aError: string): Boolean;
function SinkDeleteRow(const aKey: string; var aError: string): Boolean;
procedure SinkRowWritten(const aKey: string);
procedure SinkFocusRow(const aKey: string);
```

C++Builder

```cpp
TsgcGridData * __fastcall ResolveGridData();
static TsgcGridDataType __fastcall FieldTypeToDataType(TFieldType aFieldType);
void __fastcall Load();
void __fastcall Refresh();
UnicodeString __fastcall SortFieldNames(const UnicodeString aDescSuffix = ':D', const UnicodeString aSeparator = ', ');
bool __fastcall SinkWriteRow(const UnicodeString aKey, const UnicodeString *aFields, const NativeInt aFields_High, const System::Variant *aValues, const NativeInt aValues_High, UnicodeString &aError);
bool __fastcall SinkInsertRow(UnicodeString &aKey, UnicodeString &aError);
bool __fastcall SinkDeleteRow(const UnicodeString aKey, UnicodeString &aError);
void __fastcall SinkRowWritten(const UnicodeString aKey);
void __fastcall SinkFocusRow(const UnicodeString aKey);
```

| Methods | Description |
| --- | --- |
| `FieldTypeToDataType` | The column type of a field type. Class function. |
| `Load` | Loads the dataset now. |
| `Refresh` | Reloads when Active. |
| `SortFieldNames` | The sort of the grid as field names in sort order, the descending ones with aDescSuffix, for example `Name;Date:D` (the FireDAC IndexFieldNames form). Empty without a sort. All editions. |

## Method details

### FieldTypeToDataType

The column type of a field type. Class function.

```pascal
class function FieldTypeToDataType(aFieldType: TFieldType): TsgcGridDataType;
```

```cpp
static TsgcGridDataType __fastcall FieldTypeToDataType(TFieldType aFieldType);
```

**Returns:** TsgcGridDataType

### Load

Loads the dataset now.

```pascal
procedure Load;
```

```cpp
void __fastcall Load();
```

### Refresh

Reloads when Active.

```pascal
procedure Refresh;
```

```cpp
void __fastcall Refresh();
```

### SortFieldNames

The sort of the grid as field names in sort order, the descending ones with aDescSuffix, for example `Name;Date:D` (the FireDAC IndexFieldNames form). Empty without a sort. All editions.

```pascal
function SortFieldNames(const aDescSuffix: string = ':D'; const aSeparator: string = ';'): string;
```

```cpp
UnicodeString __fastcall SortFieldNames(const UnicodeString aDescSuffix = ':D', const UnicodeString aSeparator = ', ');
```

**Returns:** string

