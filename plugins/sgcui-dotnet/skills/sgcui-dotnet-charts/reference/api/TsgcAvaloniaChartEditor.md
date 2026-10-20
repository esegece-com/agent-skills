# TsgcAvaloniaChartEditor

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts.Avalonia
host: Avalonia

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaChartEditor x:Name="AvaloniaChartEditor1" />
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
| `ListBox GroupList { get; }` | `ListBox` |
| `HeaderedContentControl KindGroup { get; }` | `HeaderedContentControl` |
| `TextBox LabelFormatEdit { get; }` | `TextBox` |
| `TsgcChartEditorModel Model { get; }` | [TsgcChartEditorModel](../types/TsgcChartEditorModel.md) |
| `Button OKButton { get; }` | `Button` |
| `ComboBox PieSeriesCombo { get; }` | `ComboBox` |
| `CheckBox RowTotalsCheck { get; }` | `CheckBox` |
| `HeaderedContentControl SeriesByGroup { get; }` | `HeaderedContentControl` |
| `TextBox TopCountEdit { get; }` | `TextBox` |

## Methods

| Method | Returns |
| --- | --- |
| `void ApplyChanges()` | `void` |
| `void LoadLink(TsgcChartTableLink aLink)` | `void` |

