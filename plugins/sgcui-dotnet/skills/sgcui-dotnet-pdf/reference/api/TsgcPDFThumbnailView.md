# TsgcPDFThumbnailView

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.WinForms
host: WinForms
delphi: TsgcPDFThumbnailView (unit sgcPDF_ViewerVCL)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFThumbnailView** (unit sgcPDF_ViewerVCL) shows a scrollable column of page thumbnails for a TsgcPDFViewerControl. Click a thumbnail to go to that page. The current page is highlighted, and thumbnails are rendered on demand and cached.

In .NET, TsgcPDFThumbnailView is a Windows Forms control of the esegece.sgcPDF.WinForms package. The WPF and Avalonia viewers have their own thumbnail views, TsgcWpfPDFThumbnailView and TsgcAvaloniaPDFThumbnailView, with the Viewer and ThumbnailWidth properties and a configurable highlight of the current page. See TsgcWpfPDFViewer and TsgcAvaloniaPDFViewer.

| Member | Description |
| --- | --- |
| Viewer: TsgcPDFViewerControl | The viewer whose document is shown. The thumbnails follow its document and current page. |
| ThumbnailWidth: Integer | Width of a thumbnail in pixels. Default 120. |
| ItemCount | Number of thumbnails (pages). |
| GetItemRect(AIndex): TRect, ItemAtPos(X, Y): Integer | Layout of the thumbnails in client coordinates. |
| RenderVisibleThumbnails, CachedThumbnailCount | Rendering and cache control. |

The usual VCL properties (Align, Color, Font, PopupMenu...) and OnClick, OnMouseDown and OnResize are published. See the example in TsgcPDFViewerControl.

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

