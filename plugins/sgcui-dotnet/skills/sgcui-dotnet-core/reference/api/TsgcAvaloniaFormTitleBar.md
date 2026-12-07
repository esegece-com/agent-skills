# TsgcAvaloniaFormTitleBar

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.Avalonia
host: Avalonia

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaFormTitleBar x:Name="AvaloniaFormTitleBar1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `ContentControl ContentHost { get; }` | `ContentControl` |
| `TsgcAvaloniaFormTitleBarView View { get; }` | `TsgcAvaloniaFormTitleBarView` |

