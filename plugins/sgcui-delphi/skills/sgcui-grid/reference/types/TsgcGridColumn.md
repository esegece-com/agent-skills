# TsgcGridColumn

kind: class
unit: sgcGrid_Columns

## Overview

A column of a grid, an item of TsgcGridColumns, in the unit sgcGrid_Columns. The data addresses values by the column ID, so moving or deleting a column never shifts the values of the others.

### Example

```pascal
uses
  Windows, SysUtils, Classes, Variants, Forms, Controls, DB,
  sgcUICore_Canvas, sgcUICore_Theme, sgcUICore_Table, sgcGrid_Columns,
  sgcGrid_Data, sgcGrid_Format, sgcGrid_Render, sgcGrid_IO,
  sgcGrid_Source_DataSet, sgcGrid_VCL;

procedure SetupColumns(Grid: TsgcVCLGrid);
var
  oColumn: TsgcGridColumn;
begin
  Grid.Columns.Clear;
  Grid.Columns.Add('Symbol', 'Symbol');
  oColumn := Grid.Columns.Add('Price', 'Price', gdtFloat);
  oColumn.DisplayFormat := '#,##0.00';
  oColumn.Width := 90;
  Grid.Columns.Add('Change', 'Change %', gdtFloat).DisplayFormat :=
    '+0.00;-0.00;0.00';
  Grid.Columns.Add('Volume', 'Volume', gdtInteger).DisplayFormat := '#,##0';
  Grid.Columns.Add('Time', 'Updated', gdtDateTime).DisplayFormat := 'hh:nn:ss';
  Grid.Columns.Add('Halted', 'Halted', gdtBoolean);
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Filter: TsgcGridColumnFilter (read-only)` | [TsgcGridColumnFilter](./TsgcGridColumnFilter.md) | Public, read only. The column filter: a value list and up to two conditions. All editions. See Column Filter. |
| `FieldName: string` | `string` | The name the data, the feeds, the imports and the format rules use for the column. |
| `Caption: string` | `string` | The header text. |
| `DataType: TsgcGridDataType` | [TsgcGridDataType](./TsgcGridDataType.md) | gdtText (default), gdtInteger, gdtFloat, gdtCurrency, gdtDateTime or gdtBoolean. It drives sorting, formatting, alignment, editing and the rule comparisons. |
| `Width: Integer` | `Integer` | The width (100) and the smallest width a mouse resize allows (20), in logical pixels. |
| `MinWidth: Integer` | `Integer` | The width (100) and the smallest width a mouse resize allows (20), in logical pixels. |
| `MaxWidth: Integer` | `Integer` | The largest width in logical pixels, 0 (default) for no limit. It caps the mouse resize, the best fit and a loaded layout, and it is kept at least MinWidth. All editions. |
| `Alignment: TsgcGridAlignment` | [TsgcGridAlignment](./TsgcGridAlignment.md) | gaLeft, gaCenter, gaRight or gaAuto (default): numbers right, text left, booleans centred. |
| `DisplayFormat: string` | `string` | A FormatFloat format for numbers or a FormatDateTime format for dates. A boolean column without DisplayFormat is drawn as a check mark. |
| `TrueValue: string` | `string` | The stored values of a check column, empty by default. A column with a TrueValue paints a check box, checked when the trimmed cell text equals TrueValue ignoring case; a toggle writes TrueValue or FalseValue converted to the DataType, for example 'S' and 'N' or 1 and 0 (an empty FalseValue writes an empty value, Null for a non text DataType). Painting all editions, toggling Registered edition only. See Cell Types. |
| `FalseValue: string` | `string` | The stored values of a check column, empty by default. A column with a TrueValue paints a check box, checked when the trimmed cell text equals TrueValue ignoring case; a toggle writes TrueValue or FalseValue converted to the DataType, for example 'S' and 'N' or 1 and 0 (an empty FalseValue writes an empty value, Null for a non text DataType). Painting all editions, toggling Registered edition only. See Cell Types. |
| `Visible: Boolean` | `Boolean` | Show the column. Hidden columns keep their values and their index. |
| `Editable: Boolean` | `Boolean` | The column can be edited in place when the grid is not ReadOnly. True by default. |
| `SortOrder: TsgcGridSortOrder` | [TsgcGridSortOrder](./TsgcGridSortOrder.md) | gsoNone, gsoAscending or gsoDescending, and the rank of the column in a multi-column sort. |
| `SortIndex: Integer` | `Integer` | gsoNone, gsoAscending or gsoDescending, and the rank of the column in a multi-column sort. |
| `Tag: Integer` | `Integer` | Free for the application. |
| `PickList: TStrings` | `TStrings` | The values of the combo box editor of the column. |
| `GroupIndex: Integer` | `Integer` | 0 or more groups the grid by this column at that level (levels ordered by GroupIndex, then Index); -1 (default) does not group. See Grouping. |
| `SummaryType: TsgcGridSummaryType` | [TsgcGridSummaryType](./TsgcGridSummaryType.md) | gsuNone (default), gsuSum, gsuCount, gsuAverage, gsuMin or gsuMax: the summary of the column in the footer and in the group rows. See Summaries. |
| `SummaryFormat: string` | `string` | The FormatFloat or FormatDateTime picture of the summary, literal text in double quotes; empty uses DisplayFormat, and 0 for gsuCount. |
| `Band: Integer` | `Integer` | Index of the band in Grid.Bands that the column sits under. Default -1; an invalid or hidden band means no band. All editions. See Bands. |
| `CellKind: TsgcGridCellKind` | [TsgcGridCellKind](./TsgcGridCellKind.md) | gcdText (default), gcdImage, gcdProgress, gcdSparkline, gcdTags or gcdLink (the text drawn as a link that raises OnLinkClick). All editions. See Cell Types. |
| `EditorKind: TsgcGridEditorKind` | [TsgcGridEditorKind](./TsgcGridEditorKind.md) | The in-place editor of the column. Default gedAuto. gedMemo (a multi line memo) and gedLookup (a list with search) are chosen explicitly, gedAuto never picks them. Published in every edition; editing itself is Registered only. See Cell Editors. |
| `FilterRowOperator: TsgcGridFilterOperator` | [TsgcGridFilterOperator](./TsgcGridFilterOperator.md) | The operator the filter row applies to this column. Default gfcAuto (contains for text, equals otherwise). All editions. See Filter Row. |
| `ProgressMin: Double` | `Double` | The values of an empty and a full progress bar. Default 0 and 100. All editions. |
| `ProgressMax: Double` | `Double` | The values of an empty and a full progress bar. Default 0 and 100. All editions. |
| `ProgressColor: TsgcUIColor` | `TsgcUIColor` | Colour of the progress bar and of the sparkline. Default 0, which uses the AccentColor of the grid. All editions. |
| `SparklineColor: TsgcUIColor` | `TsgcUIColor` | Colour of the progress bar and of the sparkline. Default 0, which uses the AccentColor of the grid. All editions. |
| `SparklineKind: TsgcGridSparklineKind` | [TsgcGridSparklineKind](./TsgcGridSparklineKind.md) | gskLine (default), gskArea or gskBar. All editions. |
| `TagSeparator: string` | `string` | The text between two tags of a gcdTags cell. Default ','; an empty value behaves as ','. All editions. |
| `TagMaxVisible: Integer` | `Integer` | The most chips a gcdTags cell draws; the tags left out become a +N chip. Default 0, as many as fit. A negative value is stored as 0. All editions. |
| `TagColors: TsgcGridTagColors` | [TsgcGridTagColors](./TsgcGridTagColors.md) | The colours of known tags, TsgcGridTagColor items with Text, BackColor and ForeColor (0 is automatic). Add adds an item, and Find(aTag) returns the item of a tag (trimmed, case insensitive), nil when there is none. All editions. See Cell Types. |
| `WordWrap: Boolean` | `Boolean` | The cell text wraps into the lines of the RowLines of the grid, with an ellipsis on the last visible line. A best fit measures the longest unwrapped line. False by default. All editions. |
| `MemoLines: Integer` | `Integer` | The height in text lines of the gedMemo editor, 6 by default; a value below 1 is stored as 1. Enter adds a line break, Ctrl+Enter or leaving the editor commits, Esc cancels. |
| `LookupItems: TStrings` | `TStrings` | The rows of the gedLookup editor, cells separated by '\|'. TsgcGridSource_DataSet fills them for lookup fields from the LookupDataSet. The OnGetLookupItems event of the grid can supply the rows instead. |
| `LookupKeyColumn: Integer` | `Integer` | The cell of a LookupItems row that holds the key (0 by default) and the text shown (1 by default). |
| `LookupDisplayColumn: Integer` | `Integer` | The cell of a LookupItems row that holds the key (0 by default) and the text shown (1 by default). |
| `LookupListFields: string` | `string` | More fields of the LookupDataSet, separated by ';', shown as extra columns of the gedLookup list. |
| `LinkField: string` | `string` | For a gcdLink column, the field whose text is the link target, passed as aURL to OnLinkClick; empty (default) uses the cell text. All editions. |
| `HeaderImageIndex: Integer` | `Integer` | A CellImages image drawn left of the caption (right in RTL), -1 (default) for none. It is printed too. All editions. |
| `HeaderButton: Boolean` | `Boolean` | Shows a button at the right of the header that raises OnHeaderButtonClick. It does not sort, drag or open the menu, it is mouse only and it is not printed. False by default. All editions. |
| `HeaderButtonImageIndex: Integer` | `Integer` | The CellImages image of the header button; -1 (default) or an index out of range draws an ellipsis. All editions. |
| `ImagePreview: Boolean` | `Boolean` | With ShowHint on the grid, resting the mouse on an image cell shows the image at up to the ImagePreviewSize of the grid instead of the text hint. False by default. All editions. |
| `ShowInChooser: Boolean` | `Boolean` | False hides an internal column from the column chooser, and a loaded layout does not change its Visible (the layout still saves it). True by default. All editions. |
| `AutoFit: Boolean` | `Boolean` | With the AutoFitColumns of the grid, the column shares the client width in proportion to its Width; False keeps its Width. True by default. All editions. |
| `Formula: string` | `string` | A computed column: a formula written for row 1 (the leading = is optional); row r evaluates it moved down r - 1 rows, the $ parts stay. Stored values are ignored and the cells are read only. Needs a FieldName. Works with or without Data.Formulas, in Virtual mode and with a DataSet source, which never binds nor writes the column. Declared in every edition, no effect in Community. See Column Formulas. |
| `SpellCheck: Boolean` | `Boolean` | The text and memo editors of the column check spelling with the SpellChecker of the grid. True by default. See In-place editing. |
| `Validation: TsgcGridColumnValidation` | [TsgcGridColumnValidation](./TsgcGridColumnValidation.md) | The rules checked before a value of the column is written by a commit, a toggle or a paste: Required, MinValue, MaxValue (numbers, ISO dates or text lengths, in an invariant format), EditMask, Pattern (a regular expression the whole text must match) and ErrorText (replaces the message). Active returns True when a rule is set. Published in every edition; the rules are checked in the Registered edition only, like editing. See Validation Rules. |
| `CellMerging: Boolean` | `Boolean` | Adjacent data rows whose display text in this column is equal are drawn as one cell, on screen, in print, in the PDF export and as merged ranges in XLSX. An empty text never merges, and a run never crosses a group row, a detail band, a change of tree level or the end of the frozen rows. Not in the card view, never on the tree column. False by default. All editions. See Cell Merging. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function IsNumeric: Boolean;
function EffectiveAlignment: TsgcGridAlignment;
```

| Methods | Description |
| --- | --- |
| `IsNumeric` | True for gdtInteger, gdtFloat and gdtCurrency. |
| `EffectiveAlignment` | The alignment gaAuto resolves to. |

## Method details

### IsNumeric

True for gdtInteger, gdtFloat and gdtCurrency.

```pascal
function IsNumeric: Boolean;
```

```cpp
bool __fastcall IsNumeric();
```

**Returns:** Boolean

### EffectiveAlignment

The alignment gaAuto resolves to.

```pascal
function EffectiveAlignment: TsgcGridAlignment;
```

```cpp
TsgcGridAlignment __fastcall EffectiveAlignment();
```

**Returns:** TsgcGridAlignment

