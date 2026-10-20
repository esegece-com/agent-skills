# TsgcReportPDFExport

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReportPDFExport (unit sgcReports_Export_PDF)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string Author { get; set; }` | `string` |
| `bool Compress { get; set; }` | `bool` |
| `string Creator { get; set; }` | `string` |
| `DateTime FixedCreationDate { get; set; }` | `DateTime` |
| `string FixedDocumentID { get; set; }` | `string` |
| `TsgcReportFontManager FontManager { get; set; }` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) |
| `string Keywords { get; set; }` | `string` |
| `string Language { get; set; }` | `string` |
| `TsgcReportPDFDocumentEvent OnAfterRender { get; set; }` | [TsgcReportPDFDocumentEvent](../types/TsgcReportPDFDocumentEvent.md) |
| `TsgcReportPDFAMode PDFA { get; set; }` | [TsgcReportPDFAMode](../types/TsgcReportPDFAMode.md) |
| `bool PDFUA { get; set; }` | `bool` |
| `TsgcReportPDFUAPart PDFUAPart { get; set; }` | [TsgcReportPDFUAPart](../types/TsgcReportPDFUAPart.md) |
| `string Producer { get; set; }` | `string` |
| `string Subject { get; set; }` | `string` |
| `string Title { get; set; }` | `string` |
| `TsgcStringList Warnings { get; }` | [TsgcStringList](../types/TsgcStringList.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void SaveToFile(TsgcReportPreparedPages aPages, string aFileName)` | `void` |
| `void SaveToStream(TsgcReportPreparedPages aPages, Stream aStream)` | `void` |

