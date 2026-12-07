# TsgcAvaloniaReportHighlightsEditor

namespace: esegece.sgcReports
assembly: esegece.sgcReports.Avalonia
host: Avalonia

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="using:esegece.sgcReports"

<sgc:TsgcAvaloniaReportHighlightsEditor x:Name="AvaloniaReportHighlightsEditor1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `Button AddButton { get; }` | `Button` |
| `Button ConditionButton { get; }` | `Button` |
| `TextBox ConditionEdit { get; }` | `TextBox` |
| `Button DeleteButton { get; }` | `Button` |
| `Button DownButton { get; }` | `Button` |
| `int ItemIndex { get; set; }` | `int` |
| `ListBox List { get; }` | `ListBox` |
| `TextBlock Status { get; }` | `TextBlock` |
| `ComboBox StyleCombo { get; }` | `ComboBox` |
| `Button UpButton { get; }` | `Button` |

## Methods

| Method | Returns |
| --- | --- |
| `bool Check()` | `bool` |
| `bool CloseQuery(bool aOk)` | `bool` |
| `void LoadHighlights(List<string> aConditions, List<string> aStyleNames, List<string> aStyles)` | `void` |
| `void SaveHighlights(List<string> aConditions, List<string> aStyleNames)` | `void` |

