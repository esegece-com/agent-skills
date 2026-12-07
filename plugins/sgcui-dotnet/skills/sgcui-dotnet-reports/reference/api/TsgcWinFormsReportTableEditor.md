# TsgcWinFormsReportTableEditor

namespace: esegece.sgcReports
assembly: esegece.sgcReports.WinForms
host: WinForms

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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
| `TsgcWinFormsReportDesigner Designer { get; set; }` | `TsgcWinFormsReportDesigner` |
| `TextBox FormatEdit { get; }` | `TextBox` |
| `DataGridView Grid { get; }` | `DataGridView` |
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
| `Label Status { get; }` | `Label` |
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

