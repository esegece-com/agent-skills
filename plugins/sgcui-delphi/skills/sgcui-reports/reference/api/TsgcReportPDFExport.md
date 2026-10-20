# TsgcReportPDFExport

unit: sgcReports_Export_PDF

Add `sgcReports_Export_PDF` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `FontManager: TsgcReportFontManager` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) | `__property TsgcReportFontManager * FontManager;` |
| `FixedCreationDate: TDateTime` | `TDateTime` | `__property System::TDateTime FixedCreationDate;` |
| `FixedDocumentID: string` | `string` | `__property UnicodeString FixedDocumentID;` |
| `Compress: Boolean` | `Boolean` | `__property bool Compress;` |
| `PDFA: TsgcReportPDFAMode` | [TsgcReportPDFAMode](../types/TsgcReportPDFAMode.md) | `__property TsgcReportPDFAMode PDFA;` |
| `PDFUA: Boolean` | `Boolean` | `__property bool PDFUA;` |
| `PDFUAPart: TsgcReportPDFUAPart` | [TsgcReportPDFUAPart](../types/TsgcReportPDFUAPart.md) | `__property TsgcReportPDFUAPart PDFUAPart;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `Author: string` | `string` | `__property UnicodeString Author;` |
| `Subject: string` | `string` | `__property UnicodeString Subject;` |
| `Keywords: string` | `string` | `__property UnicodeString Keywords;` |
| `Language: string` | `string` | `__property UnicodeString Language;` |
| `Creator: string` | `string` | `__property UnicodeString Creator;` |
| `Producer: string` | `string` | `__property UnicodeString Producer;` |
| `Warnings: TStrings (read-only)` | `TStrings` | `__property TStrings * Warnings /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnAfterRender: TsgcReportPDFDocumentEvent` | [TsgcReportPDFDocumentEvent](../types/TsgcReportPDFDocumentEvent.md) | `__property TsgcReportPDFDocumentEvent OnAfterRender;` |

## Methods

Delphi

```pascal
procedure SaveToStream(aPages: TsgcReportPreparedPages; aStream: TStream);
procedure SaveToFile(aPages: TsgcReportPreparedPages; const aFileName: string);
```

C++Builder

```cpp
void __fastcall SaveToStream(TsgcReportPreparedPages * aPages, TStream * aStream);
void __fastcall SaveToFile(TsgcReportPreparedPages * aPages, const UnicodeString aFileName);
```

