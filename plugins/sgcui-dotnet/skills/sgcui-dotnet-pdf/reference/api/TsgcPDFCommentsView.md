# TsgcPDFCommentsView

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.WinForms
host: WinForms
delphi: TsgcPDFCommentsView, TsgcPDFCommentsViewFMX (unit sgcPDF_ViewerVCL)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool GroupByPage { get; set; }` | `bool` |
| `TsgcPDFAnnotation SelectedAnnotation { get; }` | [TsgcPDFAnnotation](../types/TsgcPDFAnnotation.md) |
| `bool ShowReplies { get; set; }` | `bool` |
| `bool UseUITheme { get; set; }` | `bool` |
| `TsgcPDFViewerControl Viewer { get; set; }` | `TsgcPDFViewerControl` |

## Methods

| Method | Returns |
| --- | --- |
| `void RebuildComments()` | `void` |

