# TsgcWpfReportTableEditor

namespace: esegece.sgcReports
assembly: esegece.sgcReports.Wpf
host: Wpf

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="clr-namespace:esegece.sgcReports;assembly=esegece.sgcReports.Wpf"

<sgc:TsgcWpfReportTableEditor x:Name="WpfReportTableEditor1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `CheckBox CanGrowCheck { get; }` | `CheckBox` |
| `GroupBox CellGroup { get; }` | `GroupBox` |
| `TextBox ColumnCountEdit { get; }` | `TextBox` |
| `ComboBox ColumnStyleCombo { get; }` | `ComboBox` |
| `ComboBox DataSourceCombo { get; }` | `ComboBox` |
| `Button DeleteColumnButton { get; }` | `Button` |
| `Button DeleteRowButton { get; }` | `Button` |
| `TsgcWpfReportDesigner Designer { get; set; }` | `TsgcWpfReportDesigner` |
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
| `ComboBox RowStyleCombo { get; }` | `ComboBox` |
| `int SelectedColSpan { get; }` | `int` |
| `int SelectedColumn { get; }` | `int` |
| `int SelectedRow { get; }` | `int` |
| `int SelectedRowSpan { get; }` | `int` |
| `Button SplitButton { get; }` | `Button` |
| `TextBlock Status { get; }` | `TextBlock` |
| `ComboBox StyleCombo { get; }` | `ComboBox` |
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

