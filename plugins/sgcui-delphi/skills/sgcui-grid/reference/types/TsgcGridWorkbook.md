# TsgcGridWorkbook

kind: class
unit: sgcGrid_Workbook

## Overview

The sheets of a grid in Excel mode, in the unit sgcGrid_Workbook. A sheet, TsgcGridSheet, is a TsgcGridData with its TsgcGridColumns. The grid creates the workbook on first use and returns it from its Sheets property. Sheet 0 at creation is the Data and the Columns of the grid. See Sheets.

Registered edition only (SGC_GRID_ADVANCED). The whole unit is empty in the Community edition.

### TsgcGridWorkbook

| Member | Returns | Description |
| --- | --- | --- |
| Create(aData, aColumns) |  | aData and aColumns are the pair of the host, sheet 0. The workbook does not own them. |
| Count | Integer | The number of sheets, at least 1. |
| Sheets[aIndex] | TsgcGridSheet | Default property (an indexer in .NET). The sheet at aIndex. |
| IndexOf(aName) | Integer | The index of the sheet with that name, ignoring case, -1 when there is none. |
| ValidName(aName) | Boolean | Class function (static in .NET). True for 1 to 31 characters, none of [ ] : * ? / \, not starting or ending with a quote, and not History. |
| Add(aName = '') | Integer | Adds a sheet at the end. An empty name gives a unique default name. Returns the index, -1 for an invalid or duplicate name. |
| Insert(aIndex, aName = '') | Integer | Inserts a sheet at aIndex (0 to Count). -1 for an invalid index or name. |
| Delete(aIndex) | Boolean | Deletes a sheet. False for an invalid index and for the last sheet. References to the sheet stay as text and evaluate to #REF!. |
| Move(aFrom, aTo) | Boolean | Moves a sheet. |
| Rename(aIndex, aName) | Boolean | Renames a sheet and rewrites the references to the old name in every sheet. False for an invalid index or name, or the name of another sheet. |
| Reset |  | Back to one sheet, the host pair, cleared (rows, columns and formats). |
| OnChange | TNotifyEvent | Raised when the sheet list or a sheet name changed. |

Inside a grid, use AddSheet, DeleteSheet, RenameSheet and MoveSheet of the grid: they also raise the grid events and keep the tab strip and the active sheet in step. Every sheet of a workbook shares one lock and one calculation serial, so a change in any sheet recalculates the formulas of all of them.

### TsgcGridSheet

| Member | Type | Description |
| --- | --- | --- |
| Name | string | Read only. Rename a sheet through the workbook or the grid. |
| Data | TsgcGridData | The rows of the sheet. It can be filled while the sheet is not active. |
| Columns | TsgcGridColumns | The columns of the sheet. |

The public fields TopRow, LeftCol, FocusRow, FocusCol and Undo hold the view and the undo history of the sheet while another sheet is active. The grid manages them.

### Formula functions

The unit sgcGrid_Formula has the functions for sheet references.

| Function | Description |
| --- | --- |
| sgcGridFormulaEvaluateSheet(aFormula, aGetCell) | Evaluates a formula whose references may have a sheet prefix. aGetCell (TsgcGridFormulaGetSheetCell) receives the sheet name, empty for the sheet of the formula, the row and the column. sgcGridFormulaEvaluate keeps working and gives #REF! for a sheet reference. |
| sgcGridFormulaRenameSheet(aFormula, aOldName, aNewName) | The formula with the prefixes of aOldName (ignoring case) changed to aNewName. |
| sgcGridFormulaSheetPrefix(aName) | The prefix to write before a reference: Name!, or 'Name'! with doubled quotes when the name needs quotes. |

### Example

```pascal
uses
  SysUtils, Classes, Variants,
  sgcGrid_Columns, sgcGrid_Data, sgcGrid_Workbook, sgcGrid_VCL;

procedure ListSheets(Grid: TsgcVCLGrid; aList: TStrings);
var
  oBook: TsgcGridWorkbook;
  i: Integer;
begin
  oBook := Grid.Sheets;
  for i := 0 to oBook.Count - 1 do
    aList.Add(oBook[i].Name + ': ' + IntToStr(oBook[i].Data.RowCount) +
      ' rows');
  if oBook.IndexOf('Summary') >= 0 then
    aList.Add('Total: ' +
      VarToStr(oBook[oBook.IndexOf('Summary')].Data.Cells[0, 1]));
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Names: TsgcGridNames (read-only)` | [TsgcGridNames](./TsgcGridNames.md) |  |
| `DynamicArrays: Boolean` | `Boolean` |  |
| `Sheets[aIndex: Integer]: TsgcGridSheet (read-only)` | [TsgcGridSheet](./TsgcGridSheet.md) | Default property (an indexer in .NET). The sheet at aIndex. |
| `XLSXExtension: TObject` | `TObject` |  |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | Raised when the sheet list or a sheet name changed. |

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

| Methods | Description |
| --- | --- |
| `Count` | The number of sheets, at least 1. |
| `IndexOf` | The index of the sheet with that name, ignoring case, -1 when there is none. |
| `ValidName` | Class function (static in .NET). True for 1 to 31 characters, none of [ ] : * ? / \, not starting or ending with a quote, and not History. |
| `Add` | Adds a sheet at the end. An empty name gives a unique default name. Returns the index, -1 for an invalid or duplicate name. |
| `Insert` | Inserts a sheet at aIndex (0 to Count). -1 for an invalid index or name. |
| `Delete` | Deletes a sheet. False for an invalid index and for the last sheet. References to the sheet stay as text and evaluate to #REF!. |
| `Move` | Moves a sheet. |
| `Rename` | Renames a sheet and rewrites the references to the old name in every sheet. False for an invalid index or name, or the name of another sheet. |
| `Reset` | Back to one sheet, the host pair, cleared (rows, columns and formats). |

## Method details

### Count

The number of sheets, at least 1.

```pascal
function Count: Integer;
```

```cpp
int __fastcall Count();
```

**Returns:** Integer

### IndexOf

The index of the sheet with that name, ignoring case, -1 when there is none.

```pascal
function IndexOf(const aName: string): Integer;
```

```cpp
int __fastcall IndexOf(const UnicodeString aName);
```

**Returns:** Integer

### ValidName

Class function (static in .NET). True for 1 to 31 characters, none of [ ] : * ? / \, not starting or ending with a quote, and not History.

```pascal
class function ValidName(const aName: string): Boolean;
```

```cpp
static bool __fastcall ValidName(const UnicodeString aName);
```

**Returns:** Boolean

### Add

Adds a sheet at the end. An empty name gives a unique default name. Returns the index, -1 for an invalid or duplicate name.

```pascal
function Add(const aName: string = ''): Integer;
```

```cpp
int __fastcall Add(const UnicodeString aName = '');
```

**Returns:** Integer

### Insert

Inserts a sheet at aIndex (0 to Count). -1 for an invalid index or name.

```pascal
function Insert(aIndex: Integer; const aName: string = ''): Integer;
```

```cpp
int __fastcall Insert(int aIndex, const UnicodeString aName = '');
```

**Returns:** Integer

### Delete

Deletes a sheet. False for an invalid index and for the last sheet. References to the sheet stay as text and evaluate to #REF!.

```pascal
function Delete(aIndex: Integer): Boolean;
```

```cpp
bool __fastcall Delete(int aIndex);
```

**Returns:** Boolean

### Move

Moves a sheet.

```pascal
function Move(aFrom, aTo: Integer): Boolean;
```

```cpp
bool __fastcall Move(int aFrom, int aTo);
```

**Returns:** Boolean

### Rename

Renames a sheet and rewrites the references to the old name in every sheet. False for an invalid index or name, or the name of another sheet.

```pascal
function Rename(aIndex: Integer; const aName: string): Boolean;
```

```cpp
bool __fastcall Rename(int aIndex, const UnicodeString aName);
```

**Returns:** Boolean

### Reset

Back to one sheet, the host pair, cleared (rows, columns and formats).

```pascal
procedure Reset;
```

```cpp
void __fastcall Reset();
```

