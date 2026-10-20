# TsgcPDFExporter

unit: sgcPDF_Export

Add `sgcPDF_Export` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Options: TsgcPDFExportOptions` | [TsgcPDFExportOptions](../types/TsgcPDFExportOptions.md) | `__property TsgcPDFExportOptions Options;` |

## Methods

Delphi

```pascal
procedure ExportPage(ADocument: TsgcPDFDocument; APageIndex: Integer; const AFileName: string);
procedure ExportPageToStream(ADocument: TsgcPDFDocument; APageIndex: Integer; AStream: TStream; const AOptions: TsgcPDFExportOptions);
procedure ExportAllPages(ADocument: TsgcPDFDocument; const AOutputDir, AFilePrefix: string);
procedure ExportPages(ADocument: TsgcPDFDocument; AFromPage, AToPage: Integer; const AOutputDir, AFilePrefix: string; const AOptions: TsgcPDFExportOptions);
procedure ExportThumbnail(ADocument: TsgcPDFDocument; APageIndex: Integer; const AFileName: string; AMaxWidth, AMaxHeight: Integer);
procedure ExportAllThumbnails(ADocument: TsgcPDFDocument; const AOutputDir, AFilePrefix: string; AMaxWidth, AMaxHeight: Integer);
```

C++Builder

```cpp
void __fastcall ExportPage(TsgcPDFDocument * ADocument, int APageIndex, const UnicodeString AFileName);
void __fastcall ExportPageToStream(TsgcPDFDocument * ADocument, int APageIndex, TStream * AStream, const TsgcPDFExportOptions &AOptions);
void __fastcall ExportAllPages(TsgcPDFDocument * ADocument, const UnicodeString AOutputDir, const UnicodeString AFilePrefix);
void __fastcall ExportPages(TsgcPDFDocument * ADocument, int AFromPage, int AToPage, const UnicodeString AOutputDir, const UnicodeString AFilePrefix, const TsgcPDFExportOptions &AOptions);
void __fastcall ExportThumbnail(TsgcPDFDocument * ADocument, int APageIndex, const UnicodeString AFileName, int AMaxWidth, int AMaxHeight);
void __fastcall ExportAllThumbnails(TsgcPDFDocument * ADocument, const UnicodeString AOutputDir, const UnicodeString AFilePrefix, int AMaxWidth, int AMaxHeight);
```

