# TsgcGridData

kind: class
unit: sgcGrid_Data

## Properties

| Delphi | Type |
| --- | --- |
| `LayoutVersion: Cardinal (read-only)` | `Cardinal` |
| `Columns: TsgcGridColumns (read-only)` | [TsgcGridColumns](./TsgcGridColumns.md) |
| `Cells[aRow, aCol: Integer]: Variant (read-only)` | `Variant` |
| `RawCells[aRow, aCol: Integer]: Variant (read-only)` | `Variant` |
| `CellText[aRow, aCol: Integer]: string (read-only)` | `string` |
| `StoreCells[aStoreRow, aCol: Integer]: Variant (read-only)` | `Variant` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` |
| `FirstDayOfWeek: Integer` | `Integer` |
| `AutoInsert: Boolean` | `Boolean` |
| `MaxRows: Integer` | `Integer` |
| `FilterText: string` | `string` |
| `FindFilterText: string` | `string` |
| `Virtual: Boolean` | `Boolean` |
| `VirtualRowCount: Integer` | `Integer` |
| `Formulas: Boolean` | `Boolean` |
| `CursorSink: IsgcGridCursorSink` | [IsgcGridCursorSink](./IsgcGridCursorSink.md) |
| `CellFormats: TsgcGridCellFormats (read-only)` | [TsgcGridCellFormats](./TsgcGridCellFormats.md) |
| `CalcGraph: TsgcCalcGraph (read-only)` | [TsgcCalcGraph](./TsgcCalcGraph.md) |
| `DynamicArrays: Boolean` | `Boolean` |
| `ServerMode: Boolean (read-only)` | `Boolean` |
| `ServerProvider: TComponent (read-only)` | `TComponent` |
| `ServerHost: IsgcGridServerHost` | [IsgcGridServerHost](./IsgcGridServerHost.md) |
| `ServerLoading: Boolean (read-only)` | `Boolean` |
| `ServerCountExact: Boolean (read-only)` | `Boolean` |
| `ServerQueryVersion: Cardinal (read-only)` | `Cardinal` |
| `EditSink: IsgcGridEditSink` | [IsgcGridEditSink](./IsgcGridEditSink.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TsgcGridChangeEvent` | [TsgcGridChangeEvent](./TsgcGridChangeEvent.md) |
| `OnFilterRow: TsgcGridFilterRowEvent` | [TsgcGridFilterRowEvent](./TsgcGridFilterRowEvent.md) |
| `OnGetValue: TsgcGridGetValueEvent` | [TsgcGridGetValueEvent](./TsgcGridGetValueEvent.md) |
| `OnGetTick: TsgcGridGetTickEvent` | [TsgcGridGetTickEvent](./TsgcGridGetTickEvent.md) |
| `OnResolveSheet: TsgcGridResolveSheetEvent` | [TsgcGridResolveSheetEvent](./TsgcGridResolveSheetEvent.md) |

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

