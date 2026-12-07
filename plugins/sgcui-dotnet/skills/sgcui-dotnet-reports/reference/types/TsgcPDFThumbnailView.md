# TsgcPDFThumbnailView

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.WinForms

## Properties

| Property | Type |
| --- | --- |
| `int ItemCount { get; }` | `int` |
| `int SelectionBorderWidth { get; set; }` | `int` |
| `Color SelectionColor { get; set; }` | `Color` |
| `TsgcPDFThumbnailSelectionStyle SelectionStyle { get; set; }` | [TsgcPDFThumbnailSelectionStyle](TsgcPDFThumbnailSelectionStyle.md) |
| `Color SelectionTextColor { get; set; }` | `Color` |
| `int ThumbnailWidth { get; set; }` | `int` |
| `bool UseUITheme { get; set; }` | `bool` |
| `TsgcPDFViewerControl Viewer { get; set; }` | [TsgcPDFViewerControl](TsgcPDFViewerControl.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int CachedThumbnailCount()` | `int` |
| `TRect GetItemRect(int AIndex)` | [TRect](TRect.md) |
| `int ItemAtPos(int X, int Y)` | `int` |
| `void RenderVisibleThumbnails()` | `void` |

