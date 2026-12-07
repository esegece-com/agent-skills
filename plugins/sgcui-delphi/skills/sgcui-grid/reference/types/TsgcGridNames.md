# TsgcGridNames

kind: class
unit: sgcGrid_Workbook

## Properties

| Delphi | Type |
| --- | --- |
| `Items[aIndex: Integer]: TsgcGridName (read-only)` | `TsgcGridName` |

## Methods

```pascal
function Count: Integer;
class function ValidName(const aName: string): Boolean;
function Add(const aName, aDefinition: string; aSheet: Integer = -1): Integer;
function IndexOf(const aName: string; aSheet: Integer = -1): Integer;
function Delete(aIndex: Integer): Boolean;
function Rename(aIndex: Integer; const aNewName: string): Boolean;
function SetDefinition(aIndex: Integer; const aDefinition: string): Boolean;
procedure Clear;
function Resolve(aSheet: TsgcGridSheet; const aName: string; out aDefinition: string): Boolean;
```

