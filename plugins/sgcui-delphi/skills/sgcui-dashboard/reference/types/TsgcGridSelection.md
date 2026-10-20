# TsgcGridSelection

kind: class
unit: sgcGrid_Selection

## Properties

| Delphi | Type |
| --- | --- |
| `Version: Cardinal (read-only)` | `Cardinal` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Clear;
procedure SelectAll;
procedure InvertSelection;
function AllSelected: Boolean;
function IsKeySelected(const aKey: string): Boolean;
function IsRowSelected(aRow: Integer): Boolean;
procedure SetRowSelected(aRow: Integer; aValue: Boolean);
procedure SelectRows(aFrom, aTo: Integer; aAdd: Boolean);
function Count: Integer;
function Rows: TsgcGridIntArray;
procedure GetKeys(aKeys: TStrings);
procedure SetAnchor(aRow, aCol: Integer);
procedure SetFocusCell(aRow, aCol: Integer);
function Range: TsgcGridCellRange;
function IsCellSelected(aRow, aCol: Integer): Boolean;
```

