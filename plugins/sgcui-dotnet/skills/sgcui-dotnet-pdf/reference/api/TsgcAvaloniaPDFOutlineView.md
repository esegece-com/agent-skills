# TsgcAvaloniaPDFOutlineView

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.Avalonia
host: Avalonia
delphi: TsgcPDFOutlineViewFMX (unit sgcPDF_ViewerFMX)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaPDFOutlineView x:Name="AvaloniaPDFOutlineView1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `UseUIThemeProperty` | `bool` | `TsgcAvaloniaPDFOutlineView` |
| `ViewerProperty` | `TsgcAvaloniaPDFViewer` | `TsgcAvaloniaPDFOutlineView` |

## Properties

| Property | Type |
| --- | --- |
| `bool UseUITheme { get; set; }` | `bool` |
| `TsgcAvaloniaPDFViewer Viewer { get; set; }` | `TsgcAvaloniaPDFViewer` |

## Methods

| Method | Returns |
| --- | --- |
| `void NavigateToItem(TreeViewItem AItem)` | `void` |
| `void RebuildOutline()` | `void` |

