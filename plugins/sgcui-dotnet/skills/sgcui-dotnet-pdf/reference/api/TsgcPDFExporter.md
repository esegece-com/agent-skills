# TsgcPDFExporter

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.WinForms
host: WinForms
delphi: TsgcPDFExporter (unit sgcPDF_Export)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcPDFExportOptions Options { get; set; }` | [TsgcPDFExportOptions](../types/TsgcPDFExportOptions.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ExportAllPages(TsgcPDFDocument ADocument, string AOutputDir, string AFilePrefix)` | `void` |
| `void ExportAllPages(TsgcPDFDocument ADocument, string AOutputDir, string AFilePrefix, TsgcPDFExportOptions AOptions)` | `void` |
| `void ExportAllThumbnails(TsgcPDFDocument ADocument, string AOutputDir, string AFilePrefix, int AMaxWidth, int AMaxHeight)` | `void` |
| `void ExportPage(TsgcPDFDocument ADocument, int APageIndex, string AFileName)` | `void` |
| `void ExportPage(TsgcPDFDocument ADocument, int APageIndex, string AFileName, TsgcPDFExportOptions AOptions)` | `void` |
| `void ExportPageToStream(TsgcPDFDocument ADocument, int APageIndex, Stream AStream, TsgcPDFExportOptions AOptions)` | `void` |
| `void ExportPages(TsgcPDFDocument ADocument, int AFromPage, int AToPage, string AOutputDir, string AFilePrefix, TsgcPDFExportOptions AOptions)` | `void` |
| `void ExportThumbnail(TsgcPDFDocument ADocument, int APageIndex, string AFileName, int AMaxWidth, int AMaxHeight)` | `void` |

