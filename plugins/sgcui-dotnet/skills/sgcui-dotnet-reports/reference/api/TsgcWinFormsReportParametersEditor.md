# TsgcWinFormsReportParametersEditor

namespace: esegece.sgcReports
assembly: esegece.sgcReports.WinForms
host: WinForms

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `Button AddButton { get; }` | `Button` |
| `ComboBox DataTypeCombo { get; }` | `ComboBox` |
| `TextBox DefaultExpressionEdit { get; }` | `TextBox` |
| `TextBox DefaultMemo { get; }` | `TextBox` |
| `Button DeleteButton { get; }` | `Button` |
| `TsgcWinFormsReportDesigner Designer { get; set; }` | `TsgcWinFormsReportDesigner` |
| `ComboBox DisplayFieldCombo { get; }` | `ComboBox` |
| `Button DownButton { get; }` | `Button` |
| `int ItemIndex { get; set; }` | `int` |
| `ListView List { get; }` | `ListView` |
| `ComboBox ListSourceCombo { get; }` | `ComboBox` |
| `CheckBox MultiValueCheck { get; }` | `CheckBox` |
| `TextBox NameEdit { get; }` | `TextBox` |
| `TsgcReportParameters Parameters { get; }` | [TsgcReportParameters](../types/TsgcReportParameters.md) |
| `TextBox PromptEdit { get; }` | `TextBox` |
| `CheckBox RequiredCheck { get; }` | `CheckBox` |
| `Label Status { get; }` | `Label` |
| `Button UpButton { get; }` | `Button` |
| `ComboBox ValueFieldCombo { get; }` | `ComboBox` |
| `TextBox ValuesMemo { get; }` | `TextBox` |

## Methods

| Method | Returns |
| --- | --- |
| `bool Apply()` | `bool` |
| `bool CloseQuery(bool aOk)` | `bool` |
| `void LoadParameters(TsgcReportParameters aParameters, TsgcStringList aSources)` | `void` |
| `void SaveParameters(TsgcReportParameters aParameters)` | `void` |

