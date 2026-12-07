# TsgcAvaloniaReportScriptEditor

namespace: esegece.sgcReports
assembly: esegece.sgcReports.Avalonia
host: Avalonia

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="using:esegece.sgcReports"

<sgc:TsgcAvaloniaReportScriptEditor x:Name="AvaloniaReportScriptEditor1" />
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

