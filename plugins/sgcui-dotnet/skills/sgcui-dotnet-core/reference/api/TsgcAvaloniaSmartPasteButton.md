# TsgcAvaloniaSmartPasteButton

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.Avalonia
host: Avalonia
delphi: TsgcVCLSmartPasteButton, TsgcFMXSmartPasteButton (unit sgcUICore_SmartPaste_VCL)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaSmartPasteButton x:Name="AvaloniaSmartPasteButton1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `SmartPasteProperty` | `TsgcAvaloniaSmartPaste` | `TsgcAvaloniaSmartPasteButton` |

## Properties

| Property | Type |
| --- | --- |
| `TsgcAvaloniaSmartPaste SmartPaste { get; set; }` | `TsgcAvaloniaSmartPaste` |

