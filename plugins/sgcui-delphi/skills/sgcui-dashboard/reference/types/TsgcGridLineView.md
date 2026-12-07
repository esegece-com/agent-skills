# TsgcGridLineView

kind: class
unit: sgcGrid_Lines

## Overview

The framework neutral line view of sgcGrid, in the unit sgcGrid_Lines. It maps the display lines of a grid onto the view rows of its TsgcGridData. Every grid owns one in its Lines property, and it can be used on its own with a TsgcGridData and the TsgcGridRenderer. It does not own the data: free it before the data.

A line view is view state. The data, its view rows and IsgcUITable do not change. Every line is one row tall, so a line index is a scroll position. With no grouped column (and no tree or expanded detail band in the Registered edition), or with a virtual data, nothing is built and line i is view row i: this is the identity, the flat grid.

### Line kinds

| TsgcGridLineKind | Line |
| --- | --- |
| glkRow | A view row. Row returns it. |
| glkGroup | A group row. Group returns the group, Row returns -1. |
| glkDetail | A line of a detail band (Registered edition, see Master Detail). Row returns the master row. |

Grouped lines are the group rows in depth first order, each followed by its child groups, and a group of the last level by its view rows. Group lines have Level 0 on the outermost level, row lines Level = GroupLevels.

### TsgcGridGroupInfo

| Field | Type | Description |
| --- | --- | --- |
| Level | Integer | 0 for the outermost level. |
| Parent | Integer | The parent group, -1 on level 0. |
| Column | Integer | The Columns index of the grouped column. |
| RowCount | Integer | The view rows in the group, its child groups included. |
| FirstRow | Integer | The view row of the first row of the group, in line order. |
| Text | string | The member text, (blank) for the blank member. |
| Value | Variant | The typed value of the first row, Null for the blank member. |
| Blank, Expanded | Boolean | Whether the group is the blank member, and its state. |
| Line | Integer | The line of the group row, -1 inside a collapsed group. |
| Path | string | The member texts from level 0, joined by #1. |

TsgcGridFlatLines is a record with Count and the arrays Kind, Ref (the view row or the group), Level and Hidden.

### Threading

Call the line view from the thread that owns the grid, the main thread for a control. Writer threads keep writing to the data; the line view rebuilds on its next read when the LayoutVersion of the data moved, and only refreshes the group summaries when only values changed. TsgcGridGrouper (unit sgcGrid_Group) does the grouping for it.

### Example

Groups three rows by Region without a control and prints each group with its row count and the sum of Amount, then the products under it.

```pascal
uses
  SysUtils, Classes, Variants,
  sgcGrid_Columns, sgcGrid_Data, sgcGrid_Summary, sgcGrid_Lines;

procedure PrintGroups(aOut: TStrings);
var
  oData: TsgcGridData;
  oLines: TsgcGridLineView;
  vAmount: TsgcGridColumn;
  vInfo: TsgcGridGroupInfo;
  i: Integer;
begin
  oData := TsgcGridData.Create(nil);
  try
    oData.Columns.Add('Region', 'Region');
    oData.Columns.Add('Product', 'Product');
    vAmount := oData.Columns.Add('Amount', 'Amount', gdtFloat);
    vAmount.SummaryType := gsuSum;
    oData.AppendRow('1', ['North', 'Apples', 120.0]);
    oData.AppendRow('2', ['South', 'Pears', 80.0]);
    oData.AppendRow('3', ['North', 'Pears', 45.5]);

    oLines := TsgcGridLineView.Create(oData);
    try
      oLines.GroupBy(['Region']);
      for i := 0 to oLines.Count - 1 do
        case oLines.Kind(i) of
          glkGroup:
            begin
              vInfo := oLines.GroupInfo(oLines.Group(i));
              aOut.Add(Format('%s: %d rows, %s', [vInfo.Text, vInfo.RowCount,
                sgcGridSummaryText(vAmount, gsuSum,
                oLines.GroupSummary(oLines.Group(i), vAmount.Index),
                oData.FormatSettings)]));
            end;
          glkRow:
            aOut.Add('  ' + oData.CellText[oLines.Row(i), 1]);
        end;
    finally
      oLines.Free;
    end;
  finally
    oData.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `TreeOptions: TsgcGridTreeOptions` | [TsgcGridTreeOptions](./TsgcGridTreeOptions.md) |  |
| `DetailOptions: TsgcGridDetailOptions` | [TsgcGridDetailOptions](./TsgcGridDetailOptions.md) |  |
| `Tree: TsgcGridTreeBuilder (read-only)` | [TsgcGridTreeBuilder](./TsgcGridTreeBuilder.md) |  |
| `Detail: TsgcGridDetailSet (read-only)` | [TsgcGridDetailSet](./TsgcGridDetailSet.md) |  |
| `ServerGroupTree: TsgcGridServerGroups (read-only)` | [TsgcGridServerGroups](./TsgcGridServerGroups.md) |  |
| `Data: TsgcGridData (read-only)` | [TsgcGridData](./TsgcGridData.md) | The data of the line view. Read only. |
| `GroupsExpanded: Boolean` | `Boolean` | The state of the groups that were not toggled and of new groups. Setting it keeps the state of the current groups. |

## Methods

```pascal
procedure Update;
procedure Invalidate;
function Identity: Boolean;
function Count: Integer;
function Kind(aLine: Integer): TsgcGridLineKind;
function Row(aLine: Integer): Integer;
function Level(aLine: Integer): Integer;
function Group(aLine: Integer): Integer;
function Expandable(aLine: Integer): Boolean;
function Expanded(aLine: Integer): Boolean;
function LineOfRow(aRow: Integer): Integer;
function GroupLevels: Integer;
function GroupCount: Integer;
function GroupInfo(aGroup: Integer): TsgcGridGroupInfo;
function GroupSummary(aGroup, aCol: Integer): Variant;
procedure GroupBy(const aFieldNames: array of string);
procedure ClearGrouping;
procedure SetGroupExpanded(aGroup: Integer; aExpanded: Boolean);
function ToggleLine(aLine: Integer): Boolean;
procedure ExpandAll;
procedure CollapseAll;
function FlattenAll: TsgcGridFlatLines;
procedure PinRow(const aKey: string; aPosition: TsgcGridPinPosition);
procedure UnpinRow(const aKey: string);
procedure ClearPins;
function PinOf(const aKey: string): TsgcGridPinPosition;
procedure GetPinnedKeys(aPosition: TsgcGridPinPosition; aKeys: TStrings);
procedure SetPinnedKeys(aPosition: TsgcGridPinPosition; aKeys: TStrings);
function PinsApplied: Boolean;
function PinnedTopCount: Integer;
function PinnedBottomCount: Integer;
function TreeMode: Boolean;
function NodeExpanded(aRow: Integer): Boolean;
procedure SetNodeExpanded(aRow: Integer; aExpanded: Boolean);
function DetailExpandable(aRow: Integer): Boolean;
function DetailExpanded(aRow: Integer): Boolean;
procedure SetDetailExpanded(aRow: Integer; aExpanded: Boolean);
function ToggleDetail(aLine: Integer): Boolean;
function DetailView(aRow: Integer): TsgcGridDetailView;
function DetailIndex(aLine: Integer): Integer;
```

| Methods | Description |
| --- | --- |
| `Update` | Brings the lines up to date with the data. Every reader below calls it, so it costs nothing when nothing changed. |
| `Invalidate` | Forces a rebuild on the next read. |
| `Identity` | True when line i is view row i. |
| `Count` | The number of display lines. |
| `Kind` | The kind of a line, glkRow out of range. |
| `Row` | The view row of a row line, the master row of a detail line, -1 for a group line or out of range. |
| `Level` | The indentation level of a line. |
| `Group` | The group of a group line, the innermost group of a row line, -1 in identity or out of range. |
| `Expandable` | Whether the line can be expanded or collapsed, and its state. |
| `Expanded` | Whether the line can be expanded or collapsed, and its state. |
| `LineOfRow` | The line of a view row, -1 inside a collapsed group or out of range. |
| `GroupLevels` | The number of grouped levels and of groups. |
| `GroupCount` | The number of grouped levels and of groups. |
| `GroupInfo` | A group, `0` to `GroupCount - 1` in depth first order. |
| `GroupSummary` | The summary of a column (Columns index) over the rows of the group; Null when the column has no SummaryType or aGroup is out of range. |
| `GroupBy` | Set GroupIndex on the named columns (level 0 first) and -1 on the others, or -1 on every column. |
| `ClearGrouping` | Set GroupIndex on the named columns (level 0 first) and -1 on the others, or -1 on every column. |
| `SetGroupExpanded` | Expands or collapses one group. |
| `ToggleLine` | Toggles the line; False when it has nothing to toggle. |
| `ExpandAll` | Every group, and the new groups from now on. |
| `CollapseAll` | Every group, and the new groups from now on. |
| `FlattenAll` | Every group row and every view row in line order, whatever is collapsed; Hidden marks the lines inside a collapsed group. Detail lines are not listed. |

## Method details

### Update

Brings the lines up to date with the data. Every reader below calls it, so it costs nothing when nothing changed.

```pascal
procedure Update;
```

```cpp
void __fastcall Update();
```

### Invalidate

Forces a rebuild on the next read.

```pascal
procedure Invalidate;
```

```cpp
void __fastcall Invalidate();
```

### Identity

True when line i is view row i.

```pascal
function Identity: Boolean;
```

```cpp
bool __fastcall Identity();
```

**Returns:** Boolean

### Count

The number of display lines.

```pascal
function Count: Integer;
```

```cpp
int __fastcall Count();
```

**Returns:** Integer

### Kind

The kind of a line, glkRow out of range.

```pascal
function Kind(aLine: Integer): TsgcGridLineKind;
```

```cpp
TsgcGridLineKind __fastcall Kind(int aLine);
```

**Returns:** TsgcGridLineKind

### Row

The view row of a row line, the master row of a detail line, -1 for a group line or out of range.

```pascal
function Row(aLine: Integer): Integer;
```

```cpp
int __fastcall Row(int aLine);
```

**Returns:** Integer

### Level

The indentation level of a line.

```pascal
function Level(aLine: Integer): Integer;
```

```cpp
int __fastcall Level(int aLine);
```

**Returns:** Integer

### Group

The group of a group line, the innermost group of a row line, -1 in identity or out of range.

```pascal
function Group(aLine: Integer): Integer;
```

```cpp
int __fastcall Group(int aLine);
```

**Returns:** Integer

### Expandable

Whether the line can be expanded or collapsed, and its state.

```pascal
function Expandable(aLine: Integer): Boolean;
```

```cpp
bool __fastcall Expandable(int aLine);
```

**Returns:** Boolean

### Expanded

Whether the line can be expanded or collapsed, and its state.

```pascal
function Expanded(aLine: Integer): Boolean;
```

```cpp
bool __fastcall Expanded(int aLine);
```

**Returns:** Boolean

### LineOfRow

The line of a view row, -1 inside a collapsed group or out of range.

```pascal
function LineOfRow(aRow: Integer): Integer;
```

```cpp
int __fastcall LineOfRow(int aRow);
```

**Returns:** Integer

### GroupLevels

The number of grouped levels and of groups.

```pascal
function GroupLevels: Integer;
```

```cpp
int __fastcall GroupLevels();
```

**Returns:** Integer

### GroupCount

The number of grouped levels and of groups.

```pascal
function GroupCount: Integer;
```

```cpp
int __fastcall GroupCount();
```

**Returns:** Integer

### GroupInfo

A group, `0` to `GroupCount - 1` in depth first order.

```pascal
function GroupInfo(aGroup: Integer): TsgcGridGroupInfo;
```

```cpp
TsgcGridGroupInfo __fastcall GroupInfo(int aGroup);
```

**Returns:** TsgcGridGroupInfo

### GroupSummary

The summary of a column (Columns index) over the rows of the group; Null when the column has no SummaryType or aGroup is out of range.

```pascal
function GroupSummary(aGroup, aCol: Integer): Variant;
```

```cpp
System::Variant __fastcall GroupSummary(int aGroup, int aCol);
```

**Returns:** Variant

### GroupBy

Set GroupIndex on the named columns (level 0 first) and -1 on the others, or -1 on every column.

```pascal
procedure GroupBy(const aFieldNames: array of string);
```

```cpp
void __fastcall GroupBy(const UnicodeString *aFieldNames, const NativeInt aFieldNames_High);
```

### ClearGrouping

Set GroupIndex on the named columns (level 0 first) and -1 on the others, or -1 on every column.

```pascal
procedure ClearGrouping;
```

```cpp
void __fastcall ClearGrouping();
```

### SetGroupExpanded

Expands or collapses one group.

```pascal
procedure SetGroupExpanded(aGroup: Integer; aExpanded: Boolean);
```

```cpp
void __fastcall SetGroupExpanded(int aGroup, bool aExpanded);
```

### ToggleLine

Toggles the line; False when it has nothing to toggle.

```pascal
function ToggleLine(aLine: Integer): Boolean;
```

```cpp
bool __fastcall ToggleLine(int aLine);
```

**Returns:** Boolean

### ExpandAll

Every group, and the new groups from now on.

```pascal
procedure ExpandAll;
```

```cpp
void __fastcall ExpandAll();
```

### CollapseAll

Every group, and the new groups from now on.

```pascal
procedure CollapseAll;
```

```cpp
void __fastcall CollapseAll();
```

### FlattenAll

Every group row and every view row in line order, whatever is collapsed; Hidden marks the lines inside a collapsed group. Detail lines are not listed.

```pascal
function FlattenAll: TsgcGridFlatLines;
```

```cpp
TsgcGridFlatLines __fastcall FlattenAll();
```

**Returns:** TsgcGridFlatLines

