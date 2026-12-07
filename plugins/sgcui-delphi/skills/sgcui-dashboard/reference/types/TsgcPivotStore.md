# TsgcPivotStore

kind: class
unit: sgcPivotGrid_Store

## Properties

| Delphi | Type |
| --- | --- |
| `ColumnCount: Integer (read-only)` | `Integer` |
| `ColumnName[aCol: Integer]: string (read-only)` | `string` |
| `ColumnCaption[aCol: Integer]: string` | `string` |
| `Loading: Boolean (read-only)` | `Boolean` |
| `RowCount: Integer (read-only)` | `Integer` |
| `Version: Integer (read-only)` | `Integer` |

## Methods

```pascal
procedure BeginLoad(aClear: Boolean = True);
procedure EndLoad;
procedure Clear;
function DefineColumn(const aName: string): Integer;
function DefineColumn(const aName: string; aType: TsgcPivotDataType): Integer;
function DefineColumn(const aName: string; aType: TsgcPivotDataType; const aCaption: string): Integer;
function IndexOfColumn(const aName: string): Integer;
function AppendRow(const aValues: array of Variant): Integer;
function AddRow: Integer;
procedure SetNull(aCol, aRow: Integer);
procedure SetText(aCol, aRow: Integer; const aValue: string);
procedure SetFloat(aCol, aRow: Integer; aValue: Double);
procedure SetDate(aCol, aRow: Integer; aValue: TDateTime);
procedure SetValue(aCol, aRow: Integer; const aValue: Variant);
function ColumnType(aCol: Integer): TsgcPivotDataType;
function IsNull(aCol, aRow: Integer): Boolean;
function AsFloat(aCol, aRow: Integer): Double;
function TextId(aCol, aRow: Integer): Integer;
function TextOf(aCol, aId: Integer): string;
function TextCount(aCol: Integer): Integer;
function ValueAsVariant(aCol, aRow: Integer): Variant;
function TextIdData(aCol: Integer): TsgcPivotIntegers;
function FloatData(aCol: Integer): TsgcPivotDoubles;
procedure SetPartials(aCol: Integer; const aPartials: TsgcPivotStorePartials);
function GetPartials(aCol: Integer; out aPartials: TsgcPivotStorePartials): Boolean;
```

