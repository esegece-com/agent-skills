# TsgcWpfReportPreview

namespace: esegece.sgcReports
assembly: esegece.sgcReports.Wpf
host: Wpf
delphi: TsgcReportPreviewVCL, TsgcReportPreviewFMX (unit sgcReports_Preview_VCL)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="clr-namespace:esegece.sgcReports;assembly=esegece.sgcReports.Wpf"

<sgc:TsgcWpfReportPreview x:Name="WpfReportPreview1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `int CurrentPage { get; set; }` | `int` |
| `TsgcReportEngine Engine { get; set; }` | `TsgcReportEngine` |
| `TsgcReportFontManager FontManager { get; set; }` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) |
| `int PageCount { get; }` | `int` |
| `bool ShowToolbar { get; set; }` | `bool` |
| `TsgcWpfPDFViewer Viewer { get; }` | [TsgcWpfPDFViewer](../types/TsgcWpfPDFViewer.md) |
| `double Zoom { get; set; }` | `double` |

## Events

| Event | Handler |
| --- | --- |
| `OnPageChange` | [TNotifyEvent](../types/TNotifyEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `void Dispose()` | `void` |
| `void FirstPage()` | `void` |
| `void FitPage()` | `void` |
| `void FitWidth()` | `void` |
| `void LastPage()` | `void` |
| `void LoadPrepared(TsgcReportPreparedPages aPages)` | `void` |
| `void NextPage()` | `void` |
| `byte[] PDFBytes()` | `byte[]` |
| `void Prepare()` | `void` |
| `void Print(string aTitle)` | `void` |
| `bool PrintWithDialog(string aTitle)` | `bool` |
| `void PriorPage()` | `void` |
| `void SaveToPDF(string aFileName)` | `void` |
| `void ZoomIn()` | `void` |
| `void ZoomOut()` | `void` |

