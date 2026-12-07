# TsgcGridWorkbook

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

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

### .NET

TsgcGridWorkbook implements IDisposable. TsgcWinFormsGrid disposes its workbook with the control. TsgcWpfGrid has no Dispose hook, so its workbook lives with the control and is left to the garbage collector.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool DynamicArrays { get; set; }` | `bool` | |
| `TsgcGridSheet this[int aIndex] { get; }` | [TsgcGridSheet](TsgcGridSheet.md) | |
| `TsgcGridNames Names { get; }` | [TsgcGridNames](TsgcGridNames.md) | |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | Raised when the sheet list or a sheet name changed. |
| `object XLSXExtension { get; set; }` | `object` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `int Add(string aName)` | `int` | Adds a sheet at the end. An empty name gives a unique default name. Returns the index, -1 for an invalid or duplicate name. |
| `void AdjustReferences(int aSheet, bool aRows, int aAt, int aCount)` | `void` | |
| `int Count()` | `int` | The number of sheets, at least 1. |
| `bool Delete(int aIndex)` | `bool` | Deletes a sheet. False for an invalid index and for the last sheet. References to the sheet stay as text and evaluate to #REF!. |
| `void Dispose()` | `void` | |
| `int IndexOf(string aName)` | `int` | The index of the sheet with that name, ignoring case, -1 when there is none. |
| `int Insert(int aIndex, string aName)` | `int` | Inserts a sheet at aIndex (0 to Count). -1 for an invalid index or name. |
| `bool Move(int aFrom, int aTo)` | `bool` | Moves a sheet. |
| `void Recalculate()` | `void` | |
| `bool Rename(int aIndex, string aName)` | `bool` | Renames a sheet and rewrites the references to the old name in every sheet. False for an invalid index or name, or the name of another sheet. |
| `void Reset()` | `void` | Back to one sheet, the host pair, cleared (rows, columns and formats). |

