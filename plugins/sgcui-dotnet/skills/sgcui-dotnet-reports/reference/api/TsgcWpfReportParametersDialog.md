# TsgcWpfReportParametersDialog

namespace: esegece.sgcReports
assembly: esegece.sgcReports.Wpf
host: Wpf

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="clr-namespace:esegece.sgcReports;assembly=esegece.sgcReports.Wpf"

<sgc:TsgcWpfReportParametersDialog x:Name="WpfReportParametersDialog1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `Button CancelButton { get; }` | `Button` |
| `Button OKButton { get; }` | `Button` |
| `TextBlock Status { get; }` | `TextBlock` |

## Methods

| Method | Returns |
| --- | --- |
| `bool Check()` | `bool` |
| `int EditorCount()` | `int` |
| `Control Editors(int aIndex)` | `Control` |
| `void LoadParameters(TsgcReportEngine aEngine)` | `void` |
| `void SaveParameters(TsgcReportEngine aEngine)` | `void` |

