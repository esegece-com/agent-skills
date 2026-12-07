# TsgcWpfPDFThumbnailView

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.Wpf

## Properties

| Property | Type |
| --- | --- |
| `double SelectionBorderWidth { get; set; }` | `double` |
| `Brush SelectionBrush { get; set; }` | `Brush` |
| `bool SelectionFill { get; set; }` | `bool` |
| `Brush SelectionTextBrush { get; set; }` | `Brush` |
| `int ThumbnailWidth { get; set; }` | `int` |
| `bool UseUITheme { get; set; }` | `bool` |
| `TsgcWpfPDFViewer Viewer { get; set; }` | [TsgcWpfPDFViewer](TsgcWpfPDFViewer.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int CachedThumbnailCount()` | `int` |
| `Rect GetItemRect(int AIndex)` | `Rect` |
| `int ItemAtPos(Point APoint)` | `int` |

