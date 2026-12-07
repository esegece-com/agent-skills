# TsgcPivotEngine

kind: class
unit: sgcPivotGrid_Engine

## Overview

**Unit:** sgcPivotGrid_Engine

**TsgcPivotEngine** holds the source rows in a typed column store, the layout, and the calculated result. The grids own one, published as Pivot, and it also works on its own, without any UI. It descends from TPersistent, implements IsgcUITable without reference counting, and is created with `Create(aOwner: TPersistent = nil)`. In C++ pass NULL explicitly.

### Example

Reading the result: the row labels and the cell texts, between Lock and Unlock.

```pascal
uses
  SysUtils, Classes,
  sgcPivotGrid_Types, sgcPivotGrid_Result, sgcPivotGrid_Engine;

procedure ListRows(aEngine: TsgcPivotEngine; aLines: TStrings);
var
  oResult: TsgcPivotResult;
  oItem: TsgcPivotItem;
  i, j: Integer;
  vLine: string;
begin
  aEngine.Lock;
  try
    oResult := aEngine.Result;
    if oResult = nil then
      Exit; // not calculated yet
    for i := 0 to oResult.ItemCount(pvxRows) - 1 do
    begin
      oItem := oResult.Item(pvxRows, i);
      if oItem.Kind = pvkGrandTotal then
        vLine := aEngine.GrandTotalCaption
      else
        vLine := StringOfChar(' ', oItem.Level * 2) +
          oResult.NodeLabel(pvxRows, oItem.Node);
      for j := 0 to oResult.DataColCount - 1 do
        vLine := vLine + #9 + oResult.CellText(i, j);
      aLines.Add(vLine);
    end;
  finally
    aEngine.Unlock;
  end;
end;
```

### Column captions

The caption of a source column is shown everywhere the column is shown: the field list, the drag text, the row and column headers, the member filter popup, the XLSX, CSV, HTML and JSON exports, print and PDF, and the accessibility names. FieldName stays the identity of the column. The layout JSON saves column names, not captions, so a saved layout stays valid when a caption or the UI language changes, and filters, drill-down, expressions and the AI bridge keep using column names.

```pascal
PivotGrid1.Pivot.ColumnCaptions.Values['VALOR_TOTAL'] := 'Valor Total';
PivotGrid1.Pivot.ColumnCaptions.Values['DATA_SOLDA'] := 'Data da Solda';
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Calculating: Boolean (read-only)` | `Boolean` | True while a background calculation is running. Advanced edition. |
| `ChartTables[aIndex: Integer]: TComponent (read-only)` | `TComponent` |  |
| `Result: TsgcPivotResult (read-only)` | [TsgcPivotResult](./TsgcPivotResult.md) | Public, read only. The current snapshot, nil before the first calculation. Read it only between Lock and Unlock. |
| `ResultTable: TsgcPivotResultTable (read-only)` | [TsgcPivotResultTable](./TsgcPivotResultTable.md) | Public, read only. The IsgcUITable view of the result. See Export. |
| `Store: TsgcPivotStore (read-only)` | [TsgcPivotStore](./TsgcPivotStore.md) | Public, read only. The column store, used by the sources. |
| `PreAggregated: Boolean (read-only)` | `Boolean` | Public, read only. True when the rows of the store are groups and not source rows: the engine is in server mode (TsgcPivotSource_SQL), or a store column still holds partial aggregates, which stay after the source is deactivated until the next reload. The native PivotTable export is refused while it is True. Always False in the Community edition. |
| `RowLayout: TsgcPivotRowLayout` | [TsgcPivotRowLayout](./TsgcPivotRowLayout.md) | Public. Set by the grids: in the compact and outline layouts a parent item comes before its children (pvlCompact, pvlTabular, pvlOutline). See Report layouts. |
| `RepeatItemLabels: Boolean` | `Boolean` | Public. Default False. Set by the grids: the label of an outer item is repeated on every row of its group in the tabular and outline layouts, in the exports and in the native PivotTable (fillDownLabels). It does not recalculate. |
| `BlankRowAfterItem: Boolean` | `Boolean` | Public. Default False. Set by the grids: adds a blank row (item kind pvkBlank) after every group of an outer row level, after its subtotal. A view change like RowLayout, so the data is not aggregated again. |
| `Fields: TsgcPivotFields` | [TsgcPivotFields](./TsgcPivotFields.md) | The fields of the layout, in the four areas. |
| `CalculatedFields: TsgcPivotCalculatedFields` | [TsgcPivotCalculatedFields](./TsgcPivotCalculatedFields.md) | The calculated fields. Advanced edition. |
| `RowGrandTotals: Boolean` | `Boolean` | Show the grand total row and the grand total column. Default True. |
| `ColumnGrandTotals: Boolean` | `Boolean` | Show the grand total row and the grand total column. Default True. |
| `SubtotalPosition: TsgcPivotSubtotalPosition` | [TsgcPivotSubtotalPosition](./TsgcPivotSubtotalPosition.md) | pvpTop (default) or pvpBottom. See Totals. |
| `AutoRecalculate: Boolean` | `Boolean` | Recalculates after every change of the data or the layout, once per bracket. When False, call Recalculate. Default True. |
| `GrandTotalCaption: string` | `string` | The caption of the grand totals. Default Grand Total. |
| `BlankCaption: string` | `string` | The label of the empty member. Default (blank). |
| `ColumnCaptions: TStrings` | `TStrings` | The display captions of the source columns, one Name=Caption line per column. The column name match is not case sensitive. It works for every source, including TsgcPivotSource_Table and data loaded in code, and an entry wins over the caption given by the source. On the grids it is designable as Pivot.ColumnCaptions. See Column captions. |
| `EmptyText: string` | `string` | The text of a data cell that has no value, empty by default. The grids, the renderer, the HTML export and ResultTable show it, and OnGetCellText receives it and can replace it. SaveToCSV writes an empty field and SaveToJSON null. A change republishes the view without a recalculation. |
| `OthersCaption: string` | `string` | The label of the Others member of Top N. Default Others. Advanced edition. |
| `MaxCells: Integer` | `Integer` | The largest number of cells a layout may create. A recalculation that needs more raises EsgcPivotError. Default 5,000,000. |
| `Prefilter: TsgcUIFilter` | [TsgcUIFilter](./TsgcUIFilter.md) | Published. The source level filter tree, applied to the source rows before the aggregation. Assigning copies the tree in one change, so there is one recalculation, and clears its Fields; nil clears it. It is saved in the layout JSON. ClearLayout keeps it. See Prefilter. |
| `PrefilterEnabled: Boolean` | `Boolean` | Published. Default True. False keeps the Prefilter but does not apply it. |
| `AsyncCalculation: Boolean` | `Boolean` | When True, the automatic recalculations run in a background thread. Default False. Advanced edition. See Async calculation. |
| `ParallelCalculation: Boolean` | `Boolean` | When True, a store of ParallelThreshold rows or more is accumulated on several worker threads and merged in chunk order. Default False. Registered edition, not saved in the layout. See Performance. |
| `MaxThreads: Integer` | `Integer` | Number of worker threads of the parallel calculation. Default 0, one per logical CPU. Capped at 64. 4 to 8 is recommended. Registered edition. |
| `ParallelThreshold: Integer` | `Integer` | Minimum number of rows of the store for the parallel calculation. Default 1000000. Below it the single pass runs. Registered edition. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnPrepareData: TNotifyEvent` | `TNotifyEvent` |  |
| `OnLoadData: TNotifyEvent` | `TNotifyEvent` |  |
| `OnSourceDrillDown: TsgcPivotSourceDrillDownEvent` | [TsgcPivotSourceDrillDownEvent](./TsgcPivotSourceDrillDownEvent.md) |  |
| `OnMemberStore: TsgcPivotMemberStoreEvent` | [TsgcPivotMemberStoreEvent](./TsgcPivotMemberStoreEvent.md) |  |
| `OnCalculated: TNotifyEvent` | `TNotifyEvent` | After a new result was published. On the thread that recalculated, and on the main thread after a background calculation (AsyncCalculation). |
| `OnLayoutChange: TNotifyEvent` | `TNotifyEvent` | After the fields or the layout settings changed. |
| `OnFilterRow: TsgcPivotFilterRowEvent` | [TsgcPivotFilterRowEvent](./TsgcPivotFilterRowEvent.md) | For every source row while assigned: aRow and var aAccept. See Filters. With AsyncCalculation it runs in the background thread and must be thread safe. |
| `OnPrefilterChange: TNotifyEvent` | `TNotifyEvent` | After the Prefilter tree or PrefilterEnabled changed, after the recalculation. See Prefilter. |
| `OnCustomAggregate: TsgcPivotCustomAggregateEvent` | [TsgcPivotCustomAggregateEvent](./TsgcPivotCustomAggregateEvent.md) | For every cell of a data field with pvfCustom that has at least one value: aField, aRowMembers, aColumnMembers, aValues and var aValue (NaN keeps the cell empty). See Aggregations. With AsyncCalculation it runs in the background thread and must be thread safe. |
| `OnCalculateError: TsgcPivotCalculateErrorEvent` | [TsgcPivotCalculateErrorEvent](./TsgcPivotCalculateErrorEvent.md) | (Sender, aMessage): a calculated item formula or a calculated measure Formula that does not compile, or names an unknown or a text column, its cells stay empty and the calculation goes on. Always on the main thread. Advanced edition. See Calculated items and Calculated measures. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginLoad(aClear: Boolean = True);
function DefineColumn(const aName: string): Integer;
function DefineColumn(const aName: string; aType: TsgcPivotDataType): Integer;
function DefineColumn(const aName: string; aType: TsgcPivotDataType; const aCaption: string): Integer;
function AppendRow(const aValues: array of Variant): Integer;
procedure EndLoad;
procedure ClearData;
procedure LoadFromTable(const aTable: IsgcUITable);
function SourceRowCount: Integer;
function SourceColumnCount: Integer;
function SourceColumnName(aIndex: Integer): string;
function SourceColumnCaption(aIndex: Integer): string;
function ColumnCaptionOf(const aColumnName: string): string;
function SourceValue(aRow, aCol: Integer): Variant;
procedure GetMemberLabels(aField: TsgcPivotField; aList: TStrings);
procedure GetPrefilterFields(aFields: TsgcUIFilterFields);
function PrefilterActive: Boolean;
function PrefilterText: string;
function PrefilterRows(out aRows: TsgcPivotIntegers): Boolean;
procedure BeginUpdate;
procedure EndUpdate;
procedure Recalculate;
function RecalculateAsync: Boolean;
procedure CancelCalculation;
function WaitForCalculation(aTimeout: Cardinal = $FFFFFFFF): Boolean;
function AddField(const aFieldName: string; aArea: TsgcPivotArea; aGrouping: TsgcPivotDateGrouping = pvdNone): TsgcPivotField;
function AddDataField(const aFieldName: string; aAggregation: TsgcPivotAggregation = pvfSum): TsgcPivotField;
procedure MoveField(aField: TsgcPivotField; aArea: TsgcPivotArea; aIndex: Integer);
procedure RemoveField(aField: TsgcPivotField);
procedure ClearLayout;
procedure ExpandAll(aAxis: TsgcPivotAxisKind);
procedure CollapseAll(aAxis: TsgcPivotAxisKind);
procedure ExpandLevel(aAxis: TsgcPivotAxisKind; aLevel: Integer);
procedure CollapseLevel(aAxis: TsgcPivotAxisKind; aLevel: Integer);
procedure SetExpanded(aAxis: TsgcPivotAxisKind; aItem: Integer; aValue: Boolean);
procedure ToggleExpanded(aAxis: TsgcPivotAxisKind; aItem: Integer);
procedure GetExpandState(aAxis: TsgcPivotAxisKind; aState: TStrings);
procedure SetExpandState(aAxis: TsgcPivotAxisKind; aState: TStrings);
procedure DoRegisterChartTable(aTable: TComponent; aAdd: Boolean);
function ChartTableCount: Integer;
procedure Lock;
procedure Unlock;
procedure CheckCancelled;
function GetSourceRows(aRowItem, aDataCol: Integer; var aRows: TsgcPivotIntegers): Integer;
function DrillDown(aRowItem, aDataCol: Integer): TsgcPivotSourceView;
procedure SaveToCSV(aStream: TStream);
procedure SaveToCSV(const aFileName: string);
procedure SaveToJSON(aStream: TStream);
procedure SaveToJSON(const aFileName: string);
procedure SaveToHTML(aStream: TStream);
procedure SaveToHTML(const aFileName: string);
procedure SaveToXLSX(aStream: TStream; const aSheetName: string = ''; aPivotTable: Boolean = False);
procedure SaveToXLSX(const aFileName: string; const aSheetName: string = ''; aPivotTable: Boolean = False);
function CalculatedValue(aIndex, aRow: Integer): Double;
function MemberLabelOf(aField: TsgcPivotField; aRow: Integer): string;
function SaveLayoutToString: string;
procedure LoadLayoutFromString(const aJSON: string);
procedure SaveLayoutToFile(const aFileName: string);
procedure LoadLayoutFromFile(const aFileName: string);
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
| `Assign` | Copies the layout and the settings of another engine, not its data. |
| `BeginLoad` | A load bracket. aClear empties the store first. The engine recalculates once, at the outermost EndLoad. |
| `DefineColumn` | Adds a column. Without a type, the first value that is not empty decides it. Names are unique, ignoring case. aCaption is the display text of the column, see SourceColumnCaption. |
| `AppendRow` | Appends a row of Variant values in column order. Null and values that cannot be converted are empty. |
| `EndLoad` | A load bracket. aClear empties the store first. The engine recalculates once, at the outermost EndLoad. |
| `ClearData` | Removes every row and column. |
| `LoadFromTable` | Loads every column and row of an IsgcUITable. |
| `SourceRowCount` | The size of the store. |
| `SourceColumnCount` | The size of the store. |
| `SourceColumnName` | The name of a column. |
| `SourceColumnCaption` | The display text of a column: its ColumnCaptions entry, else the caption given when the column was defined, else the column name. |
| `ColumnCaptionOf` | The display text of a column by name, with the same rule as SourceColumnCaption. |
| `SourceValue` | A stored value, Null when empty. |
| `GetMemberLabels` | The member labels a member filter of aField compares with, in display order, with BlankCaption last when a value is empty. |
| `GetPrefilterFields` | Clears aFields (TsgcUIFilterFields) and fills it with one field per source column, then one float field per calculated field. The editor of the prefilter uses it. |
| `PrefilterActive` | PrefilterEnabled is True and the Prefilter has a condition. |
| `PrefilterText` | The Prefilter as readable text with the column captions, empty when there is none. |
| `PrefilterRows` | The source rows that pass the prefilter, in order. False when the prefilter is not active, in server mode, or without rows. Do not call it while a calculation runs. In C# the parameter is `out int[]`. |
| `BeginUpdate` | A layout bracket with one recalculation at EndUpdate. |
| `EndUpdate` | A layout bracket with one recalculation at EndUpdate. |
| `Recalculate` | Recalculates now. |
| `RecalculateAsync` | Starts a background calculation and returns at once, cancelling and waiting for a running one first. It returns False only during destroy or when called from the worker thread. Advanced edition. See Async calculation. |
| `CancelCalculation` | Cancels the running calculation. The previous result stays on screen and the engine is marked dirty. Advanced edition. |
| `WaitForCalculation` | Waits for the running calculation to end, pumping CheckSynchronize on the main thread. Returns False on timeout. Advanced edition. |
| `AddField` | Adds a row, column, filter or data field at the end of its area. |
| `AddDataField` | Adds a measure. |
| `MoveField` | Moves a field to another area or position. |
| `RemoveField` | Removes one field, or every field. |
| `ClearLayout` | Removes one field, or every field. |
| `ExpandAll` | Expands or collapses every member of pvxRows or pvxColumns. |
| `CollapseAll` | Expands or collapses every member of pvxRows or pvxColumns. |
| `ExpandLevel` | Expands or collapses every member of one level. |
| `CollapseLevel` | Expands or collapses every member of one level. |
| `SetExpanded` | Changes one item of the current snapshot. The expanded state is kept per member path, so it survives a recalculation. See Expand and collapse. |
| `ToggleExpanded` | Changes one item of the current snapshot. The expanded state is kept per member path, so it survives a recalculation. See Expand and collapse. |
| `GetExpandState` | The explicit expanded state of an axis as a string list. Advanced edition. |
| `SetExpandState` | The explicit expanded state of an axis as a string list. Advanced edition. |
| `Lock` | Protect the snapshot while Result is read. |
| `Unlock` | Protect the snapshot while Result is read. |
| `GetSourceRows` | The source rows behind a cell, in row order. aDataCol -1 takes every column, and a total takes every row below it. |
| `DrillDown` | The same rows as an IsgcUITable with every store column. The caller frees it, before the engine. It has no rows after the data changes. |
| `SaveToCSV` | The current view, file or stream. See Export. |
| `SaveToJSON` | The current view, file or stream. See Export. |
| `SaveToHTML` | The current view, file or stream. See Export. |
| `SaveToXLSX` | The current view as an Excel workbook with the RowLayout of the engine. With aPivotTable True it writes a live Excel PivotTable with the source rows instead. Advanced edition. See Export to XLSX. |
| `CalculatedValue` | The value of the calculated field aIndex (in the order of CalculatedFields) in the source row aRow, as of the last calculation. NaN when the cell is empty or not calculated. The native PivotTable export uses it to fill the calculated field columns of the Data sheet. Advanced edition. |
| `SaveLayoutToString` | The layout as JSON. Advanced edition. See Layout persistence. |
| `LoadLayoutFromString` | The layout as JSON. Advanced edition. See Layout persistence. |
| `SaveLayoutToFile` | The layout as JSON. Advanced edition. See Layout persistence. |
| `LoadLayoutFromFile` | The layout as JSON. Advanced edition. See Layout persistence. |

## Method details

### Assign

Copies the layout and the settings of another engine, not its data.

```pascal
procedure Assign(Source: TPersistent);
```

```cpp
void __fastcall Assign(TPersistent * Source);
```

### BeginLoad

A load bracket. aClear empties the store first. The engine recalculates once, at the outermost EndLoad.

```pascal
procedure BeginLoad(aClear: Boolean = True);
```

```cpp
void __fastcall BeginLoad(bool aClear = True);
```

### DefineColumn

Adds a column. Without a type, the first value that is not empty decides it. Names are unique, ignoring case. aCaption is the display text of the column, see SourceColumnCaption.

```pascal
function DefineColumn(const aName: string): Integer;
function DefineColumn(const aName: string; aType: TsgcPivotDataType): Integer;
function DefineColumn(const aName: string; aType: TsgcPivotDataType; const aCaption: string): Integer;
```

```cpp
int __fastcall DefineColumn(const UnicodeString aName);
int __fastcall DefineColumn(const UnicodeString aName, TsgcPivotDataType aType);
int __fastcall DefineColumn(const UnicodeString aName, TsgcPivotDataType aType, const UnicodeString aCaption);
```

**Returns:** Integer

### AppendRow

Appends a row of Variant values in column order. Null and values that cannot be converted are empty.

```pascal
function AppendRow(const aValues: array of Variant): Integer;
```

```cpp
int __fastcall AppendRow(const System::Variant *aValues, const NativeInt aValues_High);
```

**Returns:** Integer

### EndLoad

A load bracket. aClear empties the store first. The engine recalculates once, at the outermost EndLoad.

```pascal
procedure EndLoad;
```

```cpp
void __fastcall EndLoad();
```

### ClearData

Removes every row and column.

```pascal
procedure ClearData;
```

```cpp
void __fastcall ClearData();
```

### LoadFromTable

Loads every column and row of an IsgcUITable.

```pascal
procedure LoadFromTable(const aTable: IsgcUITable);
```

```cpp
void __fastcall LoadFromTable(const _di_IsgcUITable aTable);
```

### SourceRowCount

The size of the store.

```pascal
function SourceRowCount: Integer;
```

```cpp
int __fastcall SourceRowCount();
```

**Returns:** Integer

### SourceColumnCount

The size of the store.

```pascal
function SourceColumnCount: Integer;
```

```cpp
int __fastcall SourceColumnCount();
```

**Returns:** Integer

### SourceColumnName

The name of a column.

```pascal
function SourceColumnName(aIndex: Integer): string;
```

```cpp
UnicodeString __fastcall SourceColumnName(int aIndex);
```

**Returns:** string

### SourceColumnCaption

The display text of a column: its ColumnCaptions entry, else the caption given when the column was defined, else the column name.

```pascal
function SourceColumnCaption(aIndex: Integer): string;
```

```cpp
UnicodeString __fastcall SourceColumnCaption(int aIndex);
```

**Returns:** string

### ColumnCaptionOf

The display text of a column by name, with the same rule as SourceColumnCaption.

```pascal
function ColumnCaptionOf(const aColumnName: string): string;
```

```cpp
UnicodeString __fastcall ColumnCaptionOf(const UnicodeString aColumnName);
```

**Returns:** string

### SourceValue

A stored value, Null when empty.

```pascal
function SourceValue(aRow, aCol: Integer): Variant;
```

```cpp
System::Variant __fastcall SourceValue(int aRow, int aCol);
```

**Returns:** Variant

### GetMemberLabels

The member labels a member filter of aField compares with, in display order, with BlankCaption last when a value is empty.

```pascal
procedure GetMemberLabels(aField: TsgcPivotField; aList: TStrings);
```

```cpp
void __fastcall GetMemberLabels(TsgcPivotField * aField, TStrings * aList);
```

### GetPrefilterFields

Clears aFields (TsgcUIFilterFields) and fills it with one field per source column, then one float field per calculated field. The editor of the prefilter uses it.

```pascal
procedure GetPrefilterFields(aFields: TsgcUIFilterFields);
```

```cpp
void __fastcall GetPrefilterFields(TsgcUIFilterFields * aFields);
```

### PrefilterActive

PrefilterEnabled is True and the Prefilter has a condition.

```pascal
function PrefilterActive: Boolean;
```

```cpp
bool __fastcall PrefilterActive();
```

**Returns:** Boolean

### PrefilterText

The Prefilter as readable text with the column captions, empty when there is none.

```pascal
function PrefilterText: string;
```

```cpp
UnicodeString __fastcall PrefilterText();
```

**Returns:** string

### PrefilterRows

The source rows that pass the prefilter, in order. False when the prefilter is not active, in server mode, or without rows. Do not call it while a calculation runs. In C# the parameter is `out int[]`.

```pascal
function PrefilterRows(out aRows: TsgcPivotIntegers): Boolean;
```

```cpp
bool __fastcall PrefilterRows(TsgcPivotIntegers &aRows);
```

**Returns:** Boolean

### BeginUpdate

A layout bracket with one recalculation at EndUpdate.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

A layout bracket with one recalculation at EndUpdate.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### Recalculate

Recalculates now.

```pascal
procedure Recalculate;
```

```cpp
void __fastcall Recalculate();
```

### RecalculateAsync

Starts a background calculation and returns at once, cancelling and waiting for a running one first. It returns False only during destroy or when called from the worker thread. Advanced edition. See Async calculation.

```pascal
function RecalculateAsync: Boolean;
```

```cpp
bool __fastcall RecalculateAsync();
```

**Returns:** Boolean

### CancelCalculation

Cancels the running calculation. The previous result stays on screen and the engine is marked dirty. Advanced edition.

```pascal
procedure CancelCalculation;
```

```cpp
void __fastcall CancelCalculation();
```

### WaitForCalculation

Waits for the running calculation to end, pumping CheckSynchronize on the main thread. Returns False on timeout. Advanced edition.

```pascal
function WaitForCalculation(aTimeout: Cardinal = $FFFFFFFF): Boolean;
```

```cpp
bool __fastcall WaitForCalculation(unsigned int aTimeout = $FFFFFFFF);
```

**Returns:** aTimeout: Cardinal = $FFFFFFFF; Boolean

### AddField

Adds a row, column, filter or data field at the end of its area.

```pascal
function AddField(const aFieldName: string; aArea: TsgcPivotArea; aGrouping: TsgcPivotDateGrouping = pvdNone): TsgcPivotField;
```

```cpp
TsgcPivotField * __fastcall AddField(const UnicodeString aFieldName, TsgcPivotArea aArea, TsgcPivotDateGrouping aGrouping = pvdNone);
```

**Returns:** TsgcPivotField

### AddDataField

Adds a measure.

```pascal
function AddDataField(const aFieldName: string; aAggregation: TsgcPivotAggregation = pvfSum): TsgcPivotField;
```

```cpp
TsgcPivotField * __fastcall AddDataField(const UnicodeString aFieldName, TsgcPivotAggregation aAggregation = pvfSum);
```

**Returns:** TsgcPivotField

### MoveField

Moves a field to another area or position.

```pascal
procedure MoveField(aField: TsgcPivotField; aArea: TsgcPivotArea; aIndex: Integer);
```

```cpp
void __fastcall MoveField(TsgcPivotField * aField, TsgcPivotArea aArea, int aIndex);
```

### RemoveField

Removes one field, or every field.

```pascal
procedure RemoveField(aField: TsgcPivotField);
```

```cpp
void __fastcall RemoveField(TsgcPivotField * aField);
```

### ClearLayout

Removes one field, or every field.

```pascal
procedure ClearLayout;
```

```cpp
void __fastcall ClearLayout();
```

### ExpandAll

Expands or collapses every member of pvxRows or pvxColumns.

```pascal
procedure ExpandAll(aAxis: TsgcPivotAxisKind);
```

```cpp
void __fastcall ExpandAll(TsgcPivotAxisKind aAxis);
```

### CollapseAll

Expands or collapses every member of pvxRows or pvxColumns.

```pascal
procedure CollapseAll(aAxis: TsgcPivotAxisKind);
```

```cpp
void __fastcall CollapseAll(TsgcPivotAxisKind aAxis);
```

### ExpandLevel

Expands or collapses every member of one level.

```pascal
procedure ExpandLevel(aAxis: TsgcPivotAxisKind; aLevel: Integer);
```

```cpp
void __fastcall ExpandLevel(TsgcPivotAxisKind aAxis, int aLevel);
```

### CollapseLevel

Expands or collapses every member of one level.

```pascal
procedure CollapseLevel(aAxis: TsgcPivotAxisKind; aLevel: Integer);
```

```cpp
void __fastcall CollapseLevel(TsgcPivotAxisKind aAxis, int aLevel);
```

### SetExpanded

Changes one item of the current snapshot. The expanded state is kept per member path, so it survives a recalculation. See Expand and collapse.

```pascal
procedure SetExpanded(aAxis: TsgcPivotAxisKind; aItem: Integer; aValue: Boolean);
```

```cpp
void __fastcall SetExpanded(TsgcPivotAxisKind aAxis, int aItem, bool aValue);
```

### ToggleExpanded

Changes one item of the current snapshot. The expanded state is kept per member path, so it survives a recalculation. See Expand and collapse.

```pascal
procedure ToggleExpanded(aAxis: TsgcPivotAxisKind; aItem: Integer);
```

```cpp
void __fastcall ToggleExpanded(TsgcPivotAxisKind aAxis, int aItem);
```

### GetExpandState

The explicit expanded state of an axis as a string list. Advanced edition.

```pascal
procedure GetExpandState(aAxis: TsgcPivotAxisKind; aState: TStrings);
```

```cpp
void __fastcall GetExpandState(TsgcPivotAxisKind aAxis, TStrings * aState);
```

### SetExpandState

The explicit expanded state of an axis as a string list. Advanced edition.

```pascal
procedure SetExpandState(aAxis: TsgcPivotAxisKind; aState: TStrings);
```

```cpp
void __fastcall SetExpandState(TsgcPivotAxisKind aAxis, TStrings * aState);
```

### Lock

Protect the snapshot while Result is read.

```pascal
procedure Lock;
```

```cpp
void __fastcall Lock();
```

### Unlock

Protect the snapshot while Result is read.

```pascal
procedure Unlock;
```

```cpp
void __fastcall Unlock();
```

### GetSourceRows

The source rows behind a cell, in row order. aDataCol -1 takes every column, and a total takes every row below it.

```pascal
function GetSourceRows(aRowItem, aDataCol: Integer; var aRows: TsgcPivotIntegers): Integer;
```

```cpp
int __fastcall GetSourceRows(int aRowItem, int aDataCol, TsgcPivotIntegers &aRows);
```

**Returns:** Integer

### DrillDown

The same rows as an IsgcUITable with every store column. The caller frees it, before the engine. It has no rows after the data changes.

```pascal
function DrillDown(aRowItem, aDataCol: Integer): TsgcPivotSourceView;
```

```cpp
TsgcPivotSourceView * __fastcall DrillDown(int aRowItem, int aDataCol);
```

**Returns:** TsgcPivotSourceView

### SaveToCSV

The current view, file or stream. See Export.

```pascal
procedure SaveToCSV(aStream: TStream);
procedure SaveToCSV(const aFileName: string);
```

```cpp
void __fastcall SaveToCSV(TStream * aStream);
void __fastcall SaveToCSV(const UnicodeString aFileName);
```

### SaveToJSON

The current view, file or stream. See Export.

```pascal
procedure SaveToJSON(aStream: TStream);
procedure SaveToJSON(const aFileName: string);
```

```cpp
void __fastcall SaveToJSON(TStream * aStream);
void __fastcall SaveToJSON(const UnicodeString aFileName);
```

### SaveToHTML

The current view, file or stream. See Export.

```pascal
procedure SaveToHTML(aStream: TStream);
procedure SaveToHTML(const aFileName: string);
```

```cpp
void __fastcall SaveToHTML(TStream * aStream);
void __fastcall SaveToHTML(const UnicodeString aFileName);
```

### SaveToXLSX

The current view as an Excel workbook with the RowLayout of the engine. With aPivotTable True it writes a live Excel PivotTable with the source rows instead. Advanced edition. See Export to XLSX.

```pascal
procedure SaveToXLSX(aStream: TStream; const aSheetName: string = ''; aPivotTable: Boolean = False);
procedure SaveToXLSX(const aFileName: string; const aSheetName: string = ''; aPivotTable: Boolean = False);
```

```cpp
void __fastcall SaveToXLSX(TStream * aStream, const UnicodeString aSheetName = '', bool aPivotTable = False);
void __fastcall SaveToXLSX(const UnicodeString aFileName, const UnicodeString aSheetName = '', bool aPivotTable = False);
```

### CalculatedValue

The value of the calculated field aIndex (in the order of CalculatedFields) in the source row aRow, as of the last calculation. NaN when the cell is empty or not calculated. The native PivotTable export uses it to fill the calculated field columns of the Data sheet. Advanced edition.

```pascal
function CalculatedValue(aIndex, aRow: Integer): Double;
```

```cpp
double __fastcall CalculatedValue(int aIndex, int aRow);
```

**Returns:** Double

### SaveLayoutToString

The layout as JSON. Advanced edition. See Layout persistence.

```pascal
function SaveLayoutToString: string;
```

```cpp
UnicodeString __fastcall SaveLayoutToString();
```

### LoadLayoutFromString

The layout as JSON. Advanced edition. See Layout persistence.

```pascal
procedure LoadLayoutFromString(const aJSON: string);
```

```cpp
void __fastcall LoadLayoutFromString(const UnicodeString aJSON);
```

### SaveLayoutToFile

The layout as JSON. Advanced edition. See Layout persistence.

```pascal
procedure SaveLayoutToFile(const aFileName: string);
```

```cpp
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
```

### LoadLayoutFromFile

The layout as JSON. Advanced edition. See Layout persistence.

```pascal
procedure LoadLayoutFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
```

