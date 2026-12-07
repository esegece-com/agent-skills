# TsgcPivotResult

kind: class
unit: sgcPivotGrid_Result

## Properties

| Delphi | Type |
| --- | --- |
| `Finished: Boolean (read-only)` | `Boolean` |
| `EmptyText: string` | `string` |
| `Version: Integer (read-only)` | `Integer` |

## Methods

```pascal
procedure SetLevels(aAxis: TsgcPivotAxisKind; const aCaptions: array of string);
procedure SetMeasures(const aCaptions, aFormats: array of string);
function AddNode(aAxis: TsgcPivotAxisKind; aParent, aLevel: Integer; const aLabel: string): Integer;
procedure AddItem(aAxis: TsgcPivotAxisKind; const aItem: TsgcPivotItem);
function AddCell(aRowNode, aColNode: Integer): Integer;
procedure SetValue(aCell, aMeasure: Integer; const aValue: Double);
procedure Finish;
function ItemCount(aAxis: TsgcPivotAxisKind): Integer;
function Item(aAxis: TsgcPivotAxisKind; aIndex: Integer): TsgcPivotItem;
function NodeCount(aAxis: TsgcPivotAxisKind): Integer;
function NodeLabel(aAxis: TsgcPivotAxisKind; aNode: Integer): string;
function NodeParent(aAxis: TsgcPivotAxisKind; aNode: Integer): Integer;
function NodeLevel(aAxis: TsgcPivotAxisKind; aNode: Integer): Integer;
function NodePath(aAxis: TsgcPivotAxisKind; aNode: Integer; const aSeparator: string = ' / '): string;
function LevelCount(aAxis: TsgcPivotAxisKind): Integer;
function LevelCaption(aAxis: TsgcPivotAxisKind; aLevel: Integer): string;
function MeasureCount: Integer;
function MeasureCaption(aMeasure: Integer): string;
function MeasureFormat(aMeasure: Integer): string;
function DataColCount: Integer;
function CellCount: Integer;
function FindCell(aRowNode, aColNode: Integer): Integer;
function CellRowNode(aCell: Integer): Integer;
function CellColNode(aCell: Integer): Integer;
function ValueOf(aCell, aMeasure: Integer): Double;
function RawValue(aRowItem, aDataCol: Integer; out aValue: Double): Boolean;
function CellValue(aRowItem, aDataCol: Integer; out aValue: Double): Boolean;
function CellText(aRowItem, aDataCol: Integer): string;
function DisplayFormat(aMeasure: Integer): string;
function RunStart(aAxis: TsgcPivotAxisKind; aLevel, aItem: Integer): Integer;
function RunEnd(aAxis: TsgcPivotAxisKind; aLevel, aItem: Integer): Integer;
function AncestorAt(aAxis: TsgcPivotAxisKind; aItem, aLevel: Integer): Integer;
function MeasureRange(aMeasure: Integer; out aMin, aMax: Double): Boolean;
function MeasureValues(aMeasure: Integer): TsgcPivotDoubles;
procedure SetDisplayLayer(aMeasure: Integer; const aValues: TsgcPivotDoubles; const aFormat: string = '');
function Clone: TsgcPivotResult;
```

