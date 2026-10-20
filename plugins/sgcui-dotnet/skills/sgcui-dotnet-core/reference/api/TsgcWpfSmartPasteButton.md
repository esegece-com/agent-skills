# TsgcWpfSmartPasteButton

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.Wpf
host: Wpf
delphi: TsgcVCLSmartPasteButton, TsgcFMXSmartPasteButton (unit sgcUICore_SmartPaste_VCL)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfSmartPasteButton x:Name="WpfSmartPasteButton1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `SmartPasteProperty` | `TsgcWpfSmartPaste` | `TsgcWpfSmartPasteButton` |

## Properties

| Property | Type |
| --- | --- |
| `TsgcWpfSmartPaste SmartPaste { get; set; }` | `TsgcWpfSmartPaste` |

