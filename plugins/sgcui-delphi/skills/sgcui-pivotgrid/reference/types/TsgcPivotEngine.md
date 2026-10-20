# TsgcPivotEngine

kind: class
unit: sgcPivotGrid_Engine

## Properties

| Delphi | Type |
| --- | --- |
| `Calculating: Boolean (read-only)` | `Boolean` |
| `ChartTables[aIndex: Integer]: TComponent (read-only)` | `TComponent` |
| `Result: TsgcPivotResult (read-only)` | [TsgcPivotResult](./TsgcPivotResult.md) |
| `ResultTable: TsgcPivotResultTable (read-only)` | [TsgcPivotResultTable](./TsgcPivotResultTable.md) |
| `Store: TsgcPivotStore (read-only)` | [TsgcPivotStore](./TsgcPivotStore.md) |
| `RowLayout: TsgcPivotRowLayout` | [TsgcPivotRowLayout](./TsgcPivotRowLayout.md) |
| `Fields: TsgcPivotFields` | [TsgcPivotFields](./TsgcPivotFields.md) |
| `CalculatedFields: TsgcPivotCalculatedFields` | [TsgcPivotCalculatedFields](./TsgcPivotCalculatedFields.md) |
| `RowGrandTotals: Boolean` | `Boolean` |
| `ColumnGrandTotals: Boolean` | `Boolean` |
| `SubtotalPosition: TsgcPivotSubtotalPosition` | [TsgcPivotSubtotalPosition](./TsgcPivotSubtotalPosition.md) |
| `AutoRecalculate: Boolean` | `Boolean` |
| `GrandTotalCaption: string` | `string` |
| `BlankCaption: string` | `string` |
| `EmptyText: string` | `string` |
| `OthersCaption: string` | `string` |
| `MaxCells: Integer` | `Integer` |
| `AsyncCalculation: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnCalculated: TNotifyEvent` | `TNotifyEvent` |
| `OnLayoutChange: TNotifyEvent` | `TNotifyEvent` |
| `OnFilterRow: TsgcPivotFilterRowEvent` | [TsgcPivotFilterRowEvent](./TsgcPivotFilterRowEvent.md) |
| `OnCalculateError: TsgcPivotCalculateErrorEvent` | [TsgcPivotCalculateErrorEvent](./TsgcPivotCalculateErrorEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginLoad(aClear: Boolean = True);
function DefineColumn(const aName: string): Integer;
function AppendRow(const aValues: array of Variant): Integer;
procedure EndLoad;
procedure ClearData;
procedure LoadFromTable(const aTable: IsgcUITable);
function SourceRowCount: Integer;
function SourceColumnCount: Integer;
function SourceColumnName(aIndex: Integer): string;
function SourceValue(aRow, aCol: Integer): Variant;
procedure GetMemberLabels(aField: TsgcPivotField; aList: TStrings);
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
function GetSourceRows(aRowItem, aDataCol: Integer; var aRows: TsgcPivotIntegers): Integer;
function DrillDown(aRowItem, aDataCol: Integer): TsgcPivotSourceView;
procedure SaveToCSV(aStream: TStream);
procedure SaveToJSON(aStream: TStream);
procedure SaveToHTML(aStream: TStream);
procedure SaveToXLSX(aStream: TStream; const aSheetName: string = '');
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

