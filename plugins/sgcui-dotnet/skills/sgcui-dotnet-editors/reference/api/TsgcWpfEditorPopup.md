# TsgcWpfEditorPopup

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Wpf
host: Wpf

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfEditorPopup x:Name="WpfEditorPopup1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWpfCustomEditor Editor { get; }` | `TsgcWpfCustomEditor` |
| `TsgcEditorModel Model { get; set; }` | [TsgcEditorModel](../types/TsgcEditorModel.md) |
| `TsgcWpfEditorPopupView View { get; }` | `TsgcWpfEditorPopupView` |

## Methods

| Method | Returns |
| --- | --- |
| `void ClosePopup()` | `void` |
| `void Popup(double aWidth, double aHeight, DpiScale aDpi)` | `void` |

