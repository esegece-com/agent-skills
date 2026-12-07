# TsgcGridColumns

kind: class
unit: sgcGrid_Columns

## Overview

The collection of TsgcGridColumn items of a grid or of a standalone TsgcGridData, in the unit sgcGrid_Columns.

### Example

```pascal
uses
  Windows, SysUtils, Classes, Variants, Forms, Controls, DB,
  sgcUICore_Canvas, sgcUICore_Theme, sgcUICore_Table, sgcGrid_Columns,
  sgcGrid_Data, sgcGrid_Format, sgcGrid_Render, sgcGrid_IO,
  sgcGrid_Source_DataSet, sgcGrid_VCL;

procedure SortByChange(Grid: TsgcVCLGrid);
begin
  Grid.Data.BeginUpdate;
  try
    // first by Change, highest first, then by Symbol
    Grid.Columns.FindByField('Change').SortIndex := 0;
    Grid.Columns.FindByField('Change').SortOrder := gsoDescending;
    Grid.Columns.FindByField('Symbol').SortIndex := 1;
    Grid.Columns.FindByField('Symbol').SortOrder := gsoAscending;
  finally
    Grid.Data.EndUpdate;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `VisibleColumn[Index: Integer]: TsgcGridColumn (read-only)` | [TsgcGridColumn](./TsgcGridColumn.md) | The visible columns in order. |
| `Items[Index: Integer]: TsgcGridColumn` | [TsgcGridColumn](./TsgcGridColumn.md) | The columns, default property. |
| `Version: Cardinal (read-only)` | `Cardinal` | Incremented on every change of the columns. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | Any property of a column changed. |
| `OnModelChange: TNotifyEvent` | `TNotifyEvent` | A change that affects the data or the view, such as a sort or a new column. |

## Methods

```pascal
function Add: TsgcGridColumn;
function Add(const aFieldName, aCaption: string; aDataType: TsgcGridDataType = gdtText): TsgcGridColumn;
function FindByField(const aFieldName: string): TsgcGridColumn;
function IndexOfField(const aFieldName: string): Integer;
function VisibleCount: Integer;
```

| Methods | Description |
| --- | --- |
| `Add` | Adds an empty column. |
| `FindByField` | The column of a field name, nil when there is none. |
| `IndexOfField` | The index of the column of a field name, -1 when there is none. |
| `VisibleCount` | The number of visible columns. |

## Method details

### Add

Adds an empty column.

```pascal
function Add: TsgcGridColumn;
function Add(const aFieldName, aCaption: string; aDataType: TsgcGridDataType = gdtText): TsgcGridColumn;
```

```cpp
TsgcGridColumn * __fastcall Add();
TsgcGridColumn * __fastcall Add(const UnicodeString aFieldName, const UnicodeString aCaption, TsgcGridDataType aDataType = gdtText);
```

**Returns:** TsgcGridColumn

### FindByField

The column of a field name, nil when there is none.

```pascal
function FindByField(const aFieldName: string): TsgcGridColumn;
```

```cpp
TsgcGridColumn * __fastcall FindByField(const UnicodeString aFieldName);
```

**Returns:** TsgcGridColumn

### IndexOfField

The index of the column of a field name, -1 when there is none.

```pascal
function IndexOfField(const aFieldName: string): Integer;
```

```cpp
int __fastcall IndexOfField(const UnicodeString aFieldName);
```

**Returns:** Integer

### VisibleCount

The number of visible columns.

```pascal
function VisibleCount: Integer;
```

```cpp
int __fastcall VisibleCount();
```

**Returns:** Integer

