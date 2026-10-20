# TsgcPDFViewer

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.WinForms
host: WinForms
delphi: TsgcPDFViewer (unit sgcPDF_Viewer)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint BackColor { get; set; }` | `uint` |
| `int CurrentPage { get; }` | `int` |
| `TsgcPDFDocument Document { get; }` | `TsgcPDFDocument` |
| `IntPtr Handle { get; }` | `IntPtr` |
| `TsgcPDFLoadProgressEvent OnLoadProgress { get; set; }` | [TsgcPDFLoadProgressEvent](../types/TsgcPDFLoadProgressEvent.md) |
| `TsgcPDFViewerRenderProgressEvent OnRenderProgress { get; set; }` | [TsgcPDFViewerRenderProgressEvent](../types/TsgcPDFViewerRenderProgressEvent.md) |
| `int PageCount { get; }` | `int` |
| `bool ShowAnnotations { get; set; }` | `bool` |
| `TsgcPDFViewerMode ViewMode { get; set; }` | [TsgcPDFViewerMode](../types/TsgcPDFViewerMode.md) |
| `TsgcPDFViewerViewRotation ViewRotation { get; set; }` | [TsgcPDFViewerViewRotation](../types/TsgcPDFViewerViewRotation.md) |
| `double Zoom { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void ClearSearch()` | `void` |
| `void CloseDocument()` | `void` |
| `void CreateWindow(IntPtr AParent, int X, int Y, int W, int H)` | `void` |
| `void CreateWindow(int X, int Y, int W, int H, string ATitle)` | `void` |
| `void DestroyWindow()` | `void` |
| `void ExportPageToBitmap(int APageIndex, string AFileName, int AWidth, int AHeight)` | `void` |
| `bool FindNext()` | `bool` |
| `bool FindText(string AText)` | `bool` |
| `void FirstPage()` | `void` |
| `string GetPageText(int APageIndex)` | `string` |
| `void GotoPage(int AIndex)` | `void` |
| `void Hide()` | `void` |
| `void Invalidate()` | `void` |
| `void LastPage()` | `void` |
| `void LoadDocument(TsgcPDFDocument ADocument, bool AOwns)` | `void` |
| `void LoadFromFile(string AFileName)` | `void` |
| `void NextPage()` | `void` |
| `void PrevPage()` | `void` |
| `void Print()` | `void` |
| `void PrintPage(int APageIndex)` | `void` |
| `void RotateLeft()` | `void` |
| `void RotateRight()` | `void` |
| `void RunMessageLoop()` | `void` |
| `void SetZoom(double APercent)` | `void` |
| `void Show()` | `void` |
| `void ZoomFit()` | `void` |
| `void ZoomFitHeight()` | `void` |
| `void ZoomFitPage()` | `void` |
| `void ZoomIn()` | `void` |
| `void ZoomOut()` | `void` |

