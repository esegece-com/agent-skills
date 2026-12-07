# TsgcPDFViewer

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.WinForms
host: WinForms
delphi: TsgcPDFViewer (unit sgcPDF_Viewer)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPDF_Viewer

A PDF viewer implemented as a native Windows window. It does not depend on the VCL, so it works in VCL applications (embedded in any windowed control through its Handle) and in console or non visual programs (as a top level window). Pages are drawn with the GDI renderer.

### Window

| Method | Description |
| --- | --- |
| CreateWindow(AParent: HWND; X, Y, W, H: Integer) | Creates the viewer as a child window, for example of a TPanel.Handle. |
| CreateWindow(X, Y, W, H: Integer; const ATitle: AnsiString) | Creates a top level window. |
| Show / Hide / Invalidate / DestroyWindow | Window management. |
| RunMessageLoop | Runs a message loop until the window is closed. Use it only in programs without their own message loop, such as console programs. |

### Document and Navigation

| Method | Description |
| --- | --- |
| LoadFromFile(const AFileName: string) | Opens a PDF file. |
| LoadDocument(ADocument: TsgcPDFDocument; AOwns: Boolean = False) | Shows a document already in memory. |
| CloseDocument | Closes the document. |
| FirstPage / LastPage / NextPage / PrevPage / GotoPage(AIndex) | Navigation. |
| ZoomIn / ZoomOut / ZoomFit / ZoomFitPage / ZoomFitHeight / SetZoom(APercent: Double) | Zoom. ZoomFitHeight makes the whole height of the current page fit the client height. |
| RotateLeft / RotateRight | Turn the view 90 degrees counterclockwise or clockwise (ViewRotation). The document is not changed. |
| FindText(const AText: WideString): Boolean / FindNext / ClearSearch | Text search. |
| Print / PrintPage(APageIndex: Integer) | Printing. Both show the print dialog; Print prints the chosen page range and PrintPage one page. The number of copies chosen in the dialog is printed by the viewer, collated when asked, also on printers that cannot make copies themselves. |
| GetPageText(APageIndex: Integer): WideString | Text of a page. |
| ExportPageToBitmap(APageIndex: Integer; const AFileName: string; AWidth, AHeight: Integer) | Renders a page to a BMP file. |

The window also responds to the keyboard: Left and Page Up go to the previous page, Right and Page Down to the next one, Home and End to the first and last page, the plus and minus keys zoom, and Up and Down scroll.

### Example

```csharp
static void ShowViewer(string AFileName)
{
  using (TsgcPDFViewer oViewer = new TsgcPDFViewer())
  {
    oViewer.ViewMode = TsgcPDFViewerMode.vmContinuous;
    // top level window; use CreateWindow(AParent, X, Y, W, H) to embed it
    oViewer.CreateWindow(100, 100, 800, 900, "My PDF Viewer");
    oViewer.LoadFromFile(AFileName);
    oViewer.ZoomFit();
    oViewer.Show();
    oViewer.RunMessageLoop();
  }
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint BackColor { get; set; }` | `uint` | Background color around the pages. Default $00C8C8C8. |
| `int CurrentPage { get; }` | `int` | Zero based index of the current page. |
| `TsgcPDFDocument Document { get; }` | `TsgcPDFDocument` | The document being shown. |
| `IntPtr Handle { get; }` | `IntPtr` | Window handle. |
| `TsgcPDFLoadProgressEvent OnLoadProgress { get; set; }` | [TsgcPDFLoadProgressEvent](../types/TsgcPDFLoadProgressEvent.md) | Passed to the document that LoadFromFile creates, see TsgcPDFDocument.OnLoadProgress. LoadFromFile closes the current document first, so a cancelled load raises EAbort and leaves the viewer with an empty document. |
| `TsgcPDFViewerRenderProgressEvent OnRenderProgress { get; set; }` | [TsgcPDFViewerRenderProgressEvent](../types/TsgcPDFViewerRenderProgressEvent.md) | Called while a page is drawn in the window or by ExportPageToBitmap: APosition drawing operators of ATotal have been executed, about 100 calls per page at most. Not called for printing. Set ACancel to True to stop drawing the page; what was drawn so far stays and the annotations are skipped. |
| `int PageCount { get; }` | `int` | Number of pages. |
| `bool ShowAnnotations { get; set; }` | `bool` | Draws annotations. Default True. |
| `TsgcPDFViewerMode ViewMode { get; set; }` | [TsgcPDFViewerMode](../types/TsgcPDFViewerMode.md) | vmSinglePage (default) or vmContinuous. |
| `TsgcPDFViewerViewRotation ViewRotation { get; set; }` | [TsgcPDFViewerViewRotation](../types/TsgcPDFViewerViewRotation.md) | vr0 (default), vr90, vr180 or vr270: turns the view of the page 90 degrees at a time, clockwise. ZoomFit, ZoomFitPage, ZoomFitHeight and the scroll range use the turned page size. The document, printing and ExportPageToBitmap are not changed. |
| `double Zoom { get; }` | `double` | Current zoom. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ClearSearch()` | `void` | |
| `void CloseDocument()` | `void` | |
| `void CreateWindow(IntPtr AParent, int X, int Y, int W, int H)` | `void` | |
| `void CreateWindow(int X, int Y, int W, int H, string ATitle)` | `void` | |
| `void DestroyWindow()` | `void` | |
| `void ExportPageToBitmap(int APageIndex, string AFileName, int AWidth, int AHeight)` | `void` | |
| `bool FindNext()` | `bool` | |
| `bool FindText(string AText)` | `bool` | |
| `void FirstPage()` | `void` | |
| `string GetPageText(int APageIndex)` | `string` | |
| `void GotoPage(int AIndex)` | `void` | |
| `void Hide()` | `void` | |
| `void Invalidate()` | `void` | |
| `void LastPage()` | `void` | |
| `void LoadDocument(TsgcPDFDocument ADocument, bool AOwns)` | `void` | |
| `void LoadFromFile(string AFileName)` | `void` | |
| `void NextPage()` | `void` | |
| `void PrevPage()` | `void` | |
| `void Print()` | `void` | |
| `void PrintPage(int APageIndex)` | `void` | |
| `void RotateLeft()` | `void` | |
| `void RotateRight()` | `void` | |
| `void RunMessageLoop()` | `void` | |
| `void SetZoom(double APercent)` | `void` | |
| `void Show()` | `void` | |
| `void ZoomFit()` | `void` | |
| `void ZoomFitHeight()` | `void` | |
| `void ZoomFitPage()` | `void` | |
| `void ZoomIn()` | `void` | |
| `void ZoomOut()` | `void` | |

