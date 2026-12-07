# TsgcWpfReportScriptEditor

namespace: esegece.sgcReports
assembly: esegece.sgcReports.Wpf
host: Wpf

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="clr-namespace:esegece.sgcReports;assembly=esegece.sgcReports.Wpf"

<sgc:TsgcWpfReportScriptEditor x:Name="WpfReportScriptEditor1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `TextBlock CaretLabel { get; }` | `TextBlock` |
| `Button CheckButton { get; }` | `Button` |
| `TextBox Memo { get; }` | `TextBox` |
| `TextBlock Status { get; }` | `TextBlock` |

## Methods

| Method | Returns |
| --- | --- |
| `bool Check()` | `bool` |
| `bool CloseQuery(bool aOk)` | `bool` |
| `void InsertTab()` | `void` |

