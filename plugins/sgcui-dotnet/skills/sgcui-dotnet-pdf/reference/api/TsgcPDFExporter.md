# TsgcPDFExporter

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.WinForms
host: WinForms
delphi: TsgcPDFExporter (unit sgcPDF_Export)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPDF_Export

Renders the pages of a TsgcPDFDocument to BMP, PNG or JPEG images using the GDI renderer (TsgcPDFRendererGDI).

### TsgcPDFExportOptions

| Field | Default | Description |
| --- | --- | --- |
| Format | efPNG | efBMP, efPNG or efJPEG. |
| DPI | 150 | Resolution. 72 DPI renders one pixel per point. |
| JPEGQuality | 85 | JPEG quality, 1 to 100. |
| BackgroundColor | $00FFFFFF | Page background (COLORREF). |
| AntiAlias | False | Smooths the output. |

Get the defaults with `sgcPDFDefaultExportOptions`.

### Helper Functions

| Function | Description |
| --- | --- |
| sgcPDFPageToImage(const APDFFile, AImageFile: string; APageIndex: Integer; ADPI: Integer = 150) | Opens a file and renders one page. |
| sgcPDFToImages(const APDFFile, AOutputDir: string; AFormat: TsgcPDFExportFormat = efPNG; ADPI: Integer = 150) | Opens a file and renders every page. |

### Example

```csharp
static void ExportPages(string AFileName)
{
  using (TsgcPDFDocument oPDF = new TsgcPDFDocument())
  using (TsgcPDFExporter oExporter = new TsgcPDFExporter())
  {
    oPDF.LoadFromFile(AFileName);
    TsgcPDFExportOptions oOptions = sgcPDF_Export.sgcPDFDefaultExportOptions();
    oOptions.Format = TsgcPDFExportFormat.efPNG;
    oOptions.DPI = 150;
    oExporter.ExportPage(oPDF, 0, @"out\page1.png", oOptions);
    oExporter.ExportThumbnail(oPDF, 0, @"out\thumb1.bmp", 200, 200);
  }
  // one call helpers that open the file themselves
  sgcPDF_Export.sgcPDFPageToImage(AFileName, @"out\page1_96.png", 0, 96);
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcPDFExportOptions Options { get; set; }` | [TsgcPDFExportOptions](../types/TsgcPDFExportOptions.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ExportAllPages(TsgcPDFDocument ADocument, string AOutputDir, string AFilePrefix)` | `void` | Renders every page to a folder. |
| `void ExportAllPages(TsgcPDFDocument ADocument, string AOutputDir, string AFilePrefix, TsgcPDFExportOptions AOptions)` | `void` | Renders every page to a folder. |
| `void ExportAllThumbnails(TsgcPDFDocument ADocument, string AOutputDir, string AFilePrefix, int AMaxWidth, int AMaxHeight)` | `void` | Thumbnails of every page. |
| `void ExportPage(TsgcPDFDocument ADocument, int APageIndex, string AFileName)` | `void` | Renders a page with the Options property. |
| `void ExportPage(TsgcPDFDocument ADocument, int APageIndex, string AFileName, TsgcPDFExportOptions AOptions)` | `void` | Renders a page with the Options property. |
| `void ExportPageToStream(TsgcPDFDocument ADocument, int APageIndex, Stream AStream, TsgcPDFExportOptions AOptions)` | `void` | Renders a page to a stream. |
| `void ExportPages(TsgcPDFDocument ADocument, int AFromPage, int AToPage, string AOutputDir, string AFilePrefix, TsgcPDFExportOptions AOptions)` | `void` | Renders a page range. |
| `void ExportThumbnail(TsgcPDFDocument ADocument, int APageIndex, string AFileName, int AMaxWidth, int AMaxHeight)` | `void` | Renders a page scaled to fit the given box. |

