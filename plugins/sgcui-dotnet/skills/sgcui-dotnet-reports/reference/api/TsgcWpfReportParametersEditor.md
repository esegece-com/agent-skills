# TsgcWpfReportParametersEditor

namespace: esegece.sgcReports
assembly: esegece.sgcReports.Wpf
host: Wpf

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="clr-namespace:esegece.sgcReports;assembly=esegece.sgcReports.Wpf"

<sgc:TsgcWpfReportParametersEditor x:Name="WpfReportParametersEditor1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `Button AddButton { get; }` | `Button` |
| `ComboBox DataTypeCombo { get; }` | `ComboBox` |
| `TextBox DefaultExpressionEdit { get; }` | `TextBox` |
| `TextBox DefaultMemo { get; }` | `TextBox` |
| `Button DeleteButton { get; }` | `Button` |
| `TsgcWpfReportDesigner Designer { get; set; }` | `TsgcWpfReportDesigner` |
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
| `TextBlock Status { get; }` | `TextBlock` |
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

