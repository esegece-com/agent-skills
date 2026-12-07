# TsgcGridWorkbook

kind: class
unit: sgcGrid_Workbook

## Properties

| Delphi | Type |
| --- | --- |
| `Names: TsgcGridNames (read-only)` | [TsgcGridNames](./TsgcGridNames.md) |
| `DynamicArrays: Boolean` | `Boolean` |
| `Sheets[aIndex: Integer]: TsgcGridSheet (read-only)` | [TsgcGridSheet](./TsgcGridSheet.md) |
| `XLSXExtension: TObject` | `TObject` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function Count: Integer;
function IndexOf(const aName: string): Integer;
class function ValidName(const aName: string): Boolean;
function Add(const aName: string = ''): Integer;
function Insert(aIndex: Integer; const aName: string = ''): Integer;
function Delete(aIndex: Integer): Boolean;
function Move(aFrom, aTo: Integer): Boolean;
function Rename(aIndex: Integer; const aName: string): Boolean;
procedure Reset;
procedure AdjustReferences(aSheet: Integer; aRows: Boolean; aAt, aCount: Integer);
procedure Recalculate;
```

