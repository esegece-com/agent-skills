# TsgcAvaloniaPDFThumbnailView

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.Avalonia
host: Avalonia
delphi: TsgcPDFThumbnailViewFMX (unit sgcPDF_ViewerFMX)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaPDFThumbnailView x:Name="AvaloniaPDFThumbnailView1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `BackgroundProperty` | `IBrush` | `TsgcAvaloniaPDFThumbnailView` |
| `ForegroundProperty` | `IBrush` | `TsgcAvaloniaPDFThumbnailView` |
| `SelectionBorderWidthProperty` | `int` | `TsgcAvaloniaPDFThumbnailView` |
| `SelectionBrushProperty` | `IBrush` | `TsgcAvaloniaPDFThumbnailView` |
| `SelectionFillProperty` | `bool` | `TsgcAvaloniaPDFThumbnailView` |
| `SelectionTextBrushProperty` | `IBrush` | `TsgcAvaloniaPDFThumbnailView` |
| `ThumbnailWidthProperty` | `int` | `TsgcAvaloniaPDFThumbnailView` |
| `UseUIThemeProperty` | `bool` | `TsgcAvaloniaPDFThumbnailView` |
| `ViewerProperty` | `TsgcAvaloniaPDFViewer` | `TsgcAvaloniaPDFThumbnailView` |

## Properties

| Property | Type |
| --- | --- |
| `IBrush Background { get; set; }` | `IBrush` |
| `IBrush Foreground { get; set; }` | `IBrush` |
| `int SelectionBorderWidth { get; set; }` | `int` |
| `IBrush SelectionBrush { get; set; }` | `IBrush` |
| `bool SelectionFill { get; set; }` | `bool` |
| `IBrush SelectionTextBrush { get; set; }` | `IBrush` |
| `int ThumbnailWidth { get; set; }` | `int` |
| `bool UseUITheme { get; set; }` | `bool` |
| `TsgcAvaloniaPDFViewer Viewer { get; set; }` | `TsgcAvaloniaPDFViewer` |

## Methods

| Method | Returns |
| --- | --- |
| `int CachedThumbnailCount()` | `int` |
| `Rect GetItemRect(int AIndex)` | `Rect` |
| `int ItemAtPos(Point APoint)` | `int` |
| `void Render(DrawingContext context)` | `void` |

