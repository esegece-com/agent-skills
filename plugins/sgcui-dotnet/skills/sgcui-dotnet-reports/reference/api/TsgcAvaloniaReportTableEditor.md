# TsgcAvaloniaReportTableEditor

namespace: esegece.sgcReports
assembly: esegece.sgcReports.Avalonia
host: Avalonia

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="using:esegece.sgcReports"

<sgc:TsgcAvaloniaReportTableEditor x:Name="AvaloniaReportTableEditor1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `CheckBox CanGrowCheck { get; }` | `CheckBox` |
| `TextBlock CellLabel { get; }` | `TextBlock` |
| `TextBox ColumnCountEdit { get; }` | `TextBox` |
| `AutoCompleteBox ColumnStyleCombo { get; }` | `AutoCompleteBox` |
| `AutoCompleteBox DataSourceCombo { get; }` | `AutoCompleteBox` |
| `Button DeleteColumnButton { get; }` | `Button` |
| `Button DeleteRowButton { get; }` | `Button` |
| `TsgcAvaloniaReportDesigner Designer { get; set; }` | `TsgcAvaloniaReportDesigner` |
| `TextBox FormatEdit { get; }` | `TextBox` |
| `Grid Grid { get; }` | `Grid` |
| `ComboBox HAlignCombo { get; }` | `ComboBox` |
| `Button HighlightsButton { get; }` | `Button` |
| `TextBox HyperlinkEdit { get; }` | `TextBox` |
| `Button InsertColumnLeftButton { get; }` | `Button` |
| `Button InsertColumnRightButton { get; }` | `Button` |
| `Button InsertRowAboveButton { get; }` | `Button` |
| `Button InsertRowBelowButton { get; }` | `Button` |
| `string ItemStyleName { get; set; }` | `string` |
| `Button MergeButton { get; }` | `Button` |
| `CheckBox RepeatHeaderCheck { get; }` | `CheckBox` |
| `TextBox RowCountEdit { get; }` | `TextBox` |
| `CheckBox RowHeaderCheck { get; }` | `CheckBox` |
| `TextBox RowHeightEdit { get; }` | `TextBox` |
| `ComboBox RowKindCombo { get; }` | `ComboBox` |
| `AutoCompleteBox RowStyleCombo { get; }` | `AutoCompleteBox` |
| `int SelectedColSpan { get; }` | `int` |
| `int SelectedColumn { get; }` | `int` |
| `int SelectedRow { get; }` | `int` |
| `int SelectedRowSpan { get; }` | `int` |
| `Button SplitButton { get; }` | `Button` |
| `TextBlock Status { get; }` | `TextBlock` |
| `AutoCompleteBox StyleCombo { get; }` | `AutoCompleteBox` |
| `TsgcReportTableOptions Table { get; }` | [TsgcReportTableOptions](../types/TsgcReportTableOptions.md) |
| `Button TextButton { get; }` | `Button` |
| `TextBox TextEdit { get; }` | `TextBox` |
| `ComboBox VAlignCombo { get; }` | `ComboBox` |
| `TextBox WidthEdit { get; }` | `TextBox` |
| `ComboBox WidthModeCombo { get; }` | `ComboBox` |

## Methods

| Method | Returns |
| --- | --- |
| `bool Apply()` | `bool` |
| `bool CloseQuery(bool aOk)` | `bool` |
| `void LoadTable(TsgcReportTableOptions aTable, List<string> aStyles, List<string> aSources)` | `void` |
| `void SaveTable(TsgcReportTableOptions aTable)` | `void` |
| `void SelectCells(int aRow, int aColumn, int aRowSpan, int aColSpan)` | `void` |
| `void SetCellHighlights(List<string> aConditions, List<string> aStyleNames)` | `void` |

