# TsgcAvaloniaEditorPopup

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Avalonia
host: Avalonia

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaEditorPopup x:Name="AvaloniaEditorPopup1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `TsgcAvaloniaCustomEditor Editor { get; }` | `TsgcAvaloniaCustomEditor` |
| `TsgcEditorModel Model { get; set; }` | [TsgcEditorModel](../types/TsgcEditorModel.md) |
| `TsgcAvaloniaEditorPopupView View { get; }` | `TsgcAvaloniaEditorPopupView` |

## Methods

| Method | Returns |
| --- | --- |
| `void ClosePopup()` | `void` |
| `void Popup(Control aTarget, double aWidth, double aHeight)` | `void` |

