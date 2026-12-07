# TsgcPDFExporter

unit: sgcPDF_Export

Add `sgcPDF_Export` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

**Events**

TsgcPDFExporter has no events.

### Example

```pascal
procedure ExportPages(const AFileName: string);
var
  oPDF: TsgcPDFDocument;
  oExporter: TsgcPDFExporter;
  oOptions: TsgcPDFExportOptions;
begin
  oPDF := TsgcPDFDocument.Create;
  oExporter := TsgcPDFExporter.Create;
  try
    oPDF.LoadFromFile(AFileName);
    oOptions := sgcPDFDefaultExportOptions;
    oOptions.Format := efPNG;
    oOptions.DPI := 150;
    oExporter.ExportPage(oPDF, 0, 'out\page1.png', oOptions);
    oExporter.ExportThumbnail(oPDF, 0, 'out\thumb1.bmp', 200, 200);
  finally
    oExporter.Free;
    oPDF.Free;
  end;
  // one call helpers that open the file themselves
  sgcPDFPageToImage(AFileName, 'out\page1_96.png', 0, 96);
end;
```

```cpp
void ExportPages(const String AFileName)
{
  TsgcPDFDocument *oPDF = new TsgcPDFDocument();
  TsgcPDFExporter *oExporter = new TsgcPDFExporter();
  try
  {
    oPDF->LoadFromFile(AFileName);
    TsgcPDFExportOptions oOptions = sgcPDFDefaultExportOptions();
    oOptions.Format = efPNG;
    oOptions.DPI = 150;
    oExporter->ExportPage(oPDF, 0, "out\\page1.png", oOptions);
    oExporter->ExportThumbnail(oPDF, 0, "out\\thumb1.bmp", 200, 200);
  }
  __finally
  {
    delete oExporter;
    delete oPDF;
  }
  // one call helpers that open the file themselves
  sgcPDFPageToImage(AFileName, "out\\page1_96.png", 0, 96);
}
```

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Options: TsgcPDFExportOptions` | [TsgcPDFExportOptions](../types/TsgcPDFExportOptions.md) | `__property TsgcPDFExportOptions Options;` |

## Methods

Delphi

```pascal
procedure ExportPage(ADocument: TsgcPDFDocument; APageIndex: Integer; const AFileName: string);
procedure ExportPage(ADocument: TsgcPDFDocument; APageIndex: Integer; const AFileName: string; const AOptions: TsgcPDFExportOptions);
procedure ExportPageToStream(ADocument: TsgcPDFDocument; APageIndex: Integer; AStream: TStream; const AOptions: TsgcPDFExportOptions);
procedure ExportAllPages(ADocument: TsgcPDFDocument; const AOutputDir, AFilePrefix: string);
procedure ExportAllPages(ADocument: TsgcPDFDocument; const AOutputDir, AFilePrefix: string; const AOptions: TsgcPDFExportOptions);
procedure ExportPages(ADocument: TsgcPDFDocument; AFromPage, AToPage: Integer; const AOutputDir, AFilePrefix: string; const AOptions: TsgcPDFExportOptions);
procedure ExportThumbnail(ADocument: TsgcPDFDocument; APageIndex: Integer; const AFileName: string; AMaxWidth, AMaxHeight: Integer);
procedure ExportAllThumbnails(ADocument: TsgcPDFDocument; const AOutputDir, AFilePrefix: string; AMaxWidth, AMaxHeight: Integer);
```

C++Builder

```cpp
void __fastcall ExportPage(TsgcPDFDocument * ADocument, int APageIndex, const UnicodeString AFileName);
void __fastcall ExportPage(TsgcPDFDocument * ADocument, int APageIndex, const UnicodeString AFileName, const TsgcPDFExportOptions &AOptions);
void __fastcall ExportPageToStream(TsgcPDFDocument * ADocument, int APageIndex, TStream * AStream, const TsgcPDFExportOptions &AOptions);
void __fastcall ExportAllPages(TsgcPDFDocument * ADocument, const UnicodeString AOutputDir, const UnicodeString AFilePrefix);
void __fastcall ExportAllPages(TsgcPDFDocument * ADocument, const UnicodeString AOutputDir, const UnicodeString AFilePrefix, const TsgcPDFExportOptions &AOptions);
void __fastcall ExportPages(TsgcPDFDocument * ADocument, int AFromPage, int AToPage, const UnicodeString AOutputDir, const UnicodeString AFilePrefix, const TsgcPDFExportOptions &AOptions);
void __fastcall ExportThumbnail(TsgcPDFDocument * ADocument, int APageIndex, const UnicodeString AFileName, int AMaxWidth, int AMaxHeight);
void __fastcall ExportAllThumbnails(TsgcPDFDocument * ADocument, const UnicodeString AOutputDir, const UnicodeString AFilePrefix, int AMaxWidth, int AMaxHeight);
```

| Methods | Description |
| --- | --- |
| `ExportPage` | Renders a page with the Options property. |
| `ExportPageToStream` | Renders a page to a stream. |
| `ExportAllPages` | Renders every page to a folder. |
| `ExportPages` | Renders a page range. |
| `ExportThumbnail` | Renders a page scaled to fit the given box. |
| `ExportAllThumbnails` | Thumbnails of every page. |

## Method details

### ExportPage

Renders a page with the Options property.

```pascal
procedure ExportPage(ADocument: TsgcPDFDocument; APageIndex: Integer; const AFileName: string);
procedure ExportPage(ADocument: TsgcPDFDocument; APageIndex: Integer; const AFileName: string; const AOptions: TsgcPDFExportOptions);
```

```cpp
void __fastcall ExportPage(TsgcPDFDocument * ADocument, int APageIndex, const UnicodeString AFileName);
void __fastcall ExportPage(TsgcPDFDocument * ADocument, int APageIndex, const UnicodeString AFileName, const TsgcPDFExportOptions &AOptions);
```

### ExportPageToStream

Renders a page to a stream.

```pascal
procedure ExportPageToStream(ADocument: TsgcPDFDocument; APageIndex: Integer; AStream: TStream; const AOptions: TsgcPDFExportOptions);
```

```cpp
void __fastcall ExportPageToStream(TsgcPDFDocument * ADocument, int APageIndex, TStream * AStream, const TsgcPDFExportOptions &AOptions);
```

### ExportAllPages

Renders every page to a folder.

```pascal
procedure ExportAllPages(ADocument: TsgcPDFDocument; const AOutputDir, AFilePrefix: string);
procedure ExportAllPages(ADocument: TsgcPDFDocument; const AOutputDir, AFilePrefix: string; const AOptions: TsgcPDFExportOptions);
```

```cpp
void __fastcall ExportAllPages(TsgcPDFDocument * ADocument, const UnicodeString AOutputDir, const UnicodeString AFilePrefix);
void __fastcall ExportAllPages(TsgcPDFDocument * ADocument, const UnicodeString AOutputDir, const UnicodeString AFilePrefix, const TsgcPDFExportOptions &AOptions);
```

### ExportPages

Renders a page range.

```pascal
procedure ExportPages(ADocument: TsgcPDFDocument; AFromPage, AToPage: Integer; const AOutputDir, AFilePrefix: string; const AOptions: TsgcPDFExportOptions);
```

```cpp
void __fastcall ExportPages(TsgcPDFDocument * ADocument, int AFromPage, int AToPage, const UnicodeString AOutputDir, const UnicodeString AFilePrefix, const TsgcPDFExportOptions &AOptions);
```

### ExportThumbnail

Renders a page scaled to fit the given box.

```pascal
procedure ExportThumbnail(ADocument: TsgcPDFDocument; APageIndex: Integer; const AFileName: string; AMaxWidth, AMaxHeight: Integer);
```

```cpp
void __fastcall ExportThumbnail(TsgcPDFDocument * ADocument, int APageIndex, const UnicodeString AFileName, int AMaxWidth, int AMaxHeight);
```

### ExportAllThumbnails

Thumbnails of every page.

```pascal
procedure ExportAllThumbnails(ADocument: TsgcPDFDocument; const AOutputDir, AFilePrefix: string; AMaxWidth, AMaxHeight: Integer);
```

```cpp
void __fastcall ExportAllThumbnails(TsgcPDFDocument * ADocument, const UnicodeString AOutputDir, const UnicodeString AFilePrefix, int AMaxWidth, int AMaxHeight);
```

