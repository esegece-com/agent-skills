# TsgcGridWorkbook

kind: class
unit: sgcGrid_Workbook

## Properties

| Delphi | Type |
| --- | --- |
| `Sheets[aIndex: Integer]: TsgcGridSheet (read-only)` | [TsgcGridSheet](./TsgcGridSheet.md) |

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
```

