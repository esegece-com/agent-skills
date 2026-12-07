# TsgcAvaloniaPDFThumbnailView

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.Avalonia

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
| `TsgcAvaloniaPDFViewer Viewer { get; set; }` | [TsgcAvaloniaPDFViewer](TsgcAvaloniaPDFViewer.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int CachedThumbnailCount()` | `int` |
| `Rect GetItemRect(int AIndex)` | `Rect` |
| `int ItemAtPos(Point APoint)` | `int` |
| `void Render(DrawingContext context)` | `void` |

