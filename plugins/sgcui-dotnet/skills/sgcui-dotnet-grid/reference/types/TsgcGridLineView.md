# TsgcGridLineView

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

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

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcGridData Data { get; }` | [TsgcGridData](TsgcGridData.md) | The data of the line view. Read only. |
| `TsgcGridDetailSet Detail { get; }` | [TsgcGridDetailSet](TsgcGridDetailSet.md) | |
| `TsgcGridDetailOptions DetailOptions { get; set; }` | [TsgcGridDetailOptions](TsgcGridDetailOptions.md) | |
| `bool GroupsExpanded { get; set; }` | `bool` | The state of the groups that were not toggled and of new groups. Setting it keeps the state of the current groups. |
| `TsgcGridServerGroups ServerGroupTree { get; }` | [TsgcGridServerGroups](TsgcGridServerGroups.md) | |
| `TsgcGridTreeBuilder Tree { get; }` | [TsgcGridTreeBuilder](TsgcGridTreeBuilder.md) | |
| `TsgcGridTreeOptions TreeOptions { get; set; }` | [TsgcGridTreeOptions](TsgcGridTreeOptions.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ClearGrouping()` | `void` | Set GroupIndex on the named columns (level 0 first) and -1 on the others, or -1 on every column. |
| `void ClearPins()` | `void` | |
| `void CollapseAll()` | `void` | Every group, and the new groups from now on. |
| `int Count()` | `int` | The number of display lines. |
| `bool DetailExpandable(int aRow)` | `bool` | |
| `bool DetailExpanded(int aRow)` | `bool` | |
| `int DetailIndex(int aLine)` | `int` | |
| `TsgcGridDetailView DetailView(int aRow)` | [TsgcGridDetailView](TsgcGridDetailView.md) | |
| `void ExpandAll()` | `void` | Every group, and the new groups from now on. |
| `bool Expandable(int aLine)` | `bool` | Whether the line can be expanded or collapsed, and its state. |
| `bool Expanded(int aLine)` | `bool` | Whether the line can be expanded or collapsed, and its state. |
| `TsgcGridFlatLines FlattenAll()` | [TsgcGridFlatLines](TsgcGridFlatLines.md) | Every group row and every view row in line order, whatever is collapsed; Hidden marks the lines inside a collapsed group. Detail lines are not listed. |
| `void GetPinnedKeys(TsgcGridPinPosition aPosition, IList<string> aKeys)` | `void` | |
| `int Group(int aLine)` | `int` | The group of a group line, the innermost group of a row line, -1 in identity or out of range. |
| `void GroupBy(string[] aFieldNames)` | `void` | Set GroupIndex on the named columns (level 0 first) and -1 on the others, or -1 on every column. |
| `int GroupCount()` | `int` | The number of grouped levels and of groups. |
| `TsgcGridGroupInfo GroupInfo(int aGroup)` | [TsgcGridGroupInfo](TsgcGridGroupInfo.md) | A group, `0` to `GroupCount - 1` in depth first order. |
| `int GroupLevels()` | `int` | The number of grouped levels and of groups. |
| `object GroupSummary(int aGroup, int aCol)` | `object` | The summary of a column (Columns index) over the rows of the group; Null when the column has no SummaryType or aGroup is out of range. |
| `bool Identity()` | `bool` | True when line i is view row i. |
| `void Invalidate()` | `void` | Forces a rebuild on the next read. |
| `TsgcGridLineKind Kind(int aLine)` | [TsgcGridLineKind](TsgcGridLineKind.md) | The kind of a line, glkRow out of range. |
| `int Level(int aLine)` | `int` | The indentation level of a line. |
| `int LineOfRow(int aRow)` | `int` | The line of a view row, -1 inside a collapsed group or out of range. |
| `bool NodeExpanded(int aRow)` | `bool` | |
| `TsgcGridPinPosition PinOf(string aKey)` | [TsgcGridPinPosition](TsgcGridPinPosition.md) | |
| `void PinRow(string aKey, TsgcGridPinPosition aPosition)` | `void` | |
| `int PinnedBottomCount()` | `int` | |
| `int PinnedTopCount()` | `int` | |
| `bool PinsApplied()` | `bool` | |
| `int Row(int aLine)` | `int` | The view row of a row line, the master row of a detail line, -1 for a group line or out of range. |
| `void SetDetailExpanded(int aRow, bool aExpanded)` | `void` | |
| `void SetGroupExpanded(int aGroup, bool aExpanded)` | `void` | Expands or collapses one group. |
| `void SetNodeExpanded(int aRow, bool aExpanded)` | `void` | |
| `void SetPinnedKeys(TsgcGridPinPosition aPosition, IEnumerable<string> aKeys)` | `void` | |
| `bool ToggleDetail(int aLine)` | `bool` | |
| `bool ToggleLine(int aLine)` | `bool` | Toggles the line; False when it has nothing to toggle. |
| `bool TreeMode()` | `bool` | |
| `void UnpinRow(string aKey)` | `void` | |
| `void Update()` | `void` | Brings the lines up to date with the data. Every reader below calls it, so it costs nothing when nothing changed. |

