# TsgcPDFViewLayout

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `int CurrentPage { get; set; }` | `int` |
| `int DocumentHeight { get; }` | `int` |
| `bool DocumentRightToLeft { get; }` | `bool` |
| `int DocumentWidth { get; }` | `int` |
| `int PageCount { get; }` | `int` |
| `int PageGap { get; set; }` | `int` |
| `double PixelsPerInch { get; set; }` | `double` |
| `bool RightToLeft { get; set; }` | `bool` |
| `double Scale { get; }` | `double` |
| `int ScrollX { get; set; }` | `int` |
| `int ScrollY { get; set; }` | `int` |
| `TsgcPDFViewerViewMode ViewMode { get; set; }` | [TsgcPDFViewerViewMode](TsgcPDFViewerViewMode.md) |
| `TsgcPDFViewerRotation ViewRotation { get; set; }` | [TsgcPDFViewerRotation](TsgcPDFViewerRotation.md) |
| `double Zoom { get; set; }` | `double` |
| `TsgcPDFViewerZoomMode ZoomMode { get; set; }` | [TsgcPDFViewerZoomMode](TsgcPDFViewerZoomMode.md) |

## Methods

| Method | Returns |
| --- | --- |
| `double ComputeFitZoom(TsgcPDFViewerZoomMode AMode)` | `double` |
| `bool DeviceToPage(int X, int Y, out int APageIndex, out double APDFX, out double APDFY)` | `bool` |
| `TsgcPDFViewerPageInfo GetPageInfo(int APageIndex)` | `TsgcPDFViewerPageInfo` |
| `TsgcPDFViewRect GetPageRect(int APageIndex)` | [TsgcPDFViewRect](TsgcPDFViewRect.md) |
| `TsgcPDFViewRect GetPageViewRect(int APageIndex)` | [TsgcPDFViewRect](TsgcPDFViewRect.md) |
| `double NextZoomStep(bool AZoomIn)` | `double` |
| `int PageAtViewportCenter()` | `int` |
| `void PageToDevice(int APageIndex, double APDFX, double APDFY, out int X, out int Y)` | `void` |
| `int ScaledGap()` | `int` |
| `void ScrollPagePointTo(int APageIndex, double APDFX, double APDFY, int X, int Y)` | `void` |
| `int ScrollStep()` | `int` |
| `void SetClientSize(int AWidth, int AHeight)` | `void` |
| `void Update(TsgcPDFDocument ADocument, TsgcPDFPageBox APageBox)` | `void` |
| `int[] VisiblePages()` | `int[]` |

