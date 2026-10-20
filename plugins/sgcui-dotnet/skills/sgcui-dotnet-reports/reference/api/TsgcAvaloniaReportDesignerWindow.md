# TsgcAvaloniaReportDesignerWindow

namespace: esegece.sgcReports
assembly: esegece.sgcReports.Avalonia
host: Avalonia

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="using:esegece.sgcReports"

<sgc:TsgcAvaloniaReportDesignerWindow x:Name="AvaloniaReportDesignerWindow1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `bool Accepted { get; }` | `bool` |
| `TsgcAvaloniaReportDesigner Designer { get; }` | `TsgcAvaloniaReportDesigner` |

## Methods

| Method | Returns |
| --- | --- |
| `void Accept()` | `void` |

