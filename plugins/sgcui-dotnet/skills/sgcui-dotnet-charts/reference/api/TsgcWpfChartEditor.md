# TsgcWpfChartEditor

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts.Wpf
host: Wpf

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfChartEditor x:Name="WpfChartEditor1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `Button CancelButton { get; }` | `Button` |
| `CheckBox ColumnTotalsCheck { get; }` | `CheckBox` |
| `CheckBox DataLabelsCheck { get; }` | `CheckBox` |
| `ListBox ElementList { get; }` | `ListBox` |
| `ComboBox GroupAxisCombo { get; }` | `ComboBox` |
| `ComboBox GroupKindCombo { get; }` | `ComboBox` |
| `ListView GroupList { get; }` | `ListView` |
| `GroupBox KindGroup { get; }` | `GroupBox` |
| `TextBox LabelFormatEdit { get; }` | `TextBox` |
| `TsgcChartEditorModel Model { get; }` | [TsgcChartEditorModel](../types/TsgcChartEditorModel.md) |
| `Button OKButton { get; }` | `Button` |
| `ComboBox PieSeriesCombo { get; }` | `ComboBox` |
| `CheckBox RowTotalsCheck { get; }` | `CheckBox` |
| `GroupBox SeriesByGroup { get; }` | `GroupBox` |
| `TextBox TopCountEdit { get; }` | `TextBox` |

## Methods

| Method | Returns |
| --- | --- |
| `void ApplyChanges()` | `void` |
| `void LoadLink(TsgcChartTableLink aLink)` | `void` |

