# TsgcPDFThumbnailView

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.WinForms
host: WinForms
delphi: TsgcPDFThumbnailView (unit sgcPDF_ViewerVCL)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `int ItemCount { get; }` | `int` |
| `int SelectionBorderWidth { get; set; }` | `int` |
| `Color SelectionColor { get; set; }` | `Color` |
| `TsgcPDFThumbnailSelectionStyle SelectionStyle { get; set; }` | [TsgcPDFThumbnailSelectionStyle](../types/TsgcPDFThumbnailSelectionStyle.md) |
| `Color SelectionTextColor { get; set; }` | `Color` |
| `int ThumbnailWidth { get; set; }` | `int` |
| `bool UseUITheme { get; set; }` | `bool` |
| `TsgcPDFViewerControl Viewer { get; set; }` | `TsgcPDFViewerControl` |

## Methods

| Method | Returns |
| --- | --- |
| `int CachedThumbnailCount()` | `int` |
| `TRect GetItemRect(int AIndex)` | [TRect](../types/TRect.md) |
| `int ItemAtPos(int X, int Y)` | `int` |
| `void RenderVisibleThumbnails()` | `void` |

