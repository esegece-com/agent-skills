# TsgcReportPreviewVCL

namespace: esegece.sgcReports
assembly: esegece.sgcReports.WinForms
host: WinForms
delphi: TsgcReportPreviewVCL (unit sgcReports_Preview_VCL)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `int CurrentPage { get; set; }` | `int` |
| `TsgcReportEngine Engine { get; set; }` | `TsgcReportEngine` |
| `TsgcReportFontManager FontManager { get; set; }` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) |
| `TNotifyEvent OnPageChange { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) |
| `int PageCount { get; }` | `int` |
| `bool ShowToolbar { get; set; }` | `bool` |
| `TsgcPDFViewerControl Viewer { get; }` | [TsgcPDFViewerControl](../types/TsgcPDFViewerControl.md) |
| `double Zoom { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `void FirstPage()` | `void` |
| `void FitPage()` | `void` |
| `void FitWidth()` | `void` |
| `void LastPage()` | `void` |
| `void LoadPrepared(TsgcReportPreparedPages aPages)` | `void` |
| `void NextPage()` | `void` |
| `void Prepare()` | `void` |
| `void Print(string aTitle)` | `void` |
| `void PriorPage()` | `void` |
| `void SaveToPDF(string aFileName)` | `void` |
| `void ZoomIn()` | `void` |
| `void ZoomOut()` | `void` |

