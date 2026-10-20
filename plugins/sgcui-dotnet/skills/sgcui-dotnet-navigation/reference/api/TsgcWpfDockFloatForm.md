# TsgcWpfDockFloatForm

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Wpf
host: Wpf

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfDockFloatForm x:Name="WpfDockFloatForm1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `int FloatIndex { get; }` | `int` |

