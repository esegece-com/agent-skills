# TsgcWpfPDFThumbnailView

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.Wpf
host: Wpf
delphi: TsgcPDFThumbnailViewFMX (unit sgcPDF_ViewerFMX)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfPDFThumbnailView x:Name="WpfPDFThumbnailView1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `SelectionBorderWidthProperty` | `double` | `TsgcWpfPDFThumbnailView` |
| `SelectionBrushProperty` | `Brush` | `TsgcWpfPDFThumbnailView` |
| `SelectionFillProperty` | `bool` | `TsgcWpfPDFThumbnailView` |
| `SelectionTextBrushProperty` | `Brush` | `TsgcWpfPDFThumbnailView` |
| `ThumbnailWidthProperty` | `int` | `TsgcWpfPDFThumbnailView` |
| `UseUIThemeProperty` | `bool` | `TsgcWpfPDFThumbnailView` |
| `ViewerProperty` | `TsgcWpfPDFViewer` | `TsgcWpfPDFThumbnailView` |

## Properties

| Property | Type |
| --- | --- |
| `double SelectionBorderWidth { get; set; }` | `double` |
| `Brush SelectionBrush { get; set; }` | `Brush` |
| `bool SelectionFill { get; set; }` | `bool` |
| `Brush SelectionTextBrush { get; set; }` | `Brush` |
| `int ThumbnailWidth { get; set; }` | `int` |
| `bool UseUITheme { get; set; }` | `bool` |
| `TsgcWpfPDFViewer Viewer { get; set; }` | `TsgcWpfPDFViewer` |

## Methods

| Method | Returns |
| --- | --- |
| `int CachedThumbnailCount()` | `int` |
| `Rect GetItemRect(int AIndex)` | `Rect` |
| `int ItemAtPos(Point APoint)` | `int` |

