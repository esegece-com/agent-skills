# TsgcGridSource_DataSet

unit: sgcGrid_Source_DataSet

Add `sgcGrid_Source_DataSet` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `GridData: TsgcGridData` | [TsgcGridData](../types/TsgcGridData.md) | `__property TsgcGridData * GridData;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `ApplyFilter: Boolean` | `Boolean` | `__property bool ApplyFilter;` |
| `AutoColumns: Boolean` | `Boolean` | `__property bool AutoColumns;` |
| `BooleanFields: TStrings` | `TStrings` | `__property TStrings * BooleanFields;` |
| `DataSet: TDataSet` | `TDataSet` | `__property TDataSet * DataSet;` |
| `Grid: TComponent` | `TComponent` | `__property TComponent * Grid;` |
| `KeyField: string` | `string` | `__property UnicodeString KeyField;` |
| `LiveUpdates: Boolean` | `Boolean` | `__property bool LiveUpdates;` |
| `SyncCursor: Boolean` | `Boolean` | `__property bool SyncCursor;` |
| `WriteBack: Boolean` | `Boolean` | `__property bool WriteBack;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnApplySort: TsgcGridApplySortEvent` | [TsgcGridApplySortEvent](../types/TsgcGridApplySortEvent.md) | `__property TsgcGridApplySortEvent OnApplySort;` |

## Methods

Delphi

```pascal
function ResolveGridData: TsgcGridData;
class function FieldTypeToDataType(aFieldType: TFieldType) : TsgcGridDataType;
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

