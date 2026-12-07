# TsgcReportPDFExport

unit: sgcReports_Export_PDF

Add `sgcReports_Export_PDF` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Export_PDF

Renders prepared pages through sgcPDF: embedded and subset TrueType fonts, base 14 fonts, right to left text, rotation, clipping, justified text, shapes, images and vector barcodes. Produces PDF/UA-1 tagged output by default and optional PDF/A-3 and PDF/A-4 archival output, and PDF/UA-2 accessibility. `TComponent` based.

### EInvoice

EInvoice is a TsgcReportPDFEInvoice. sgcReports embeds the XML that the application supplies and never creates it; sgcSign creates, signs and submits real invoices. With a profile other than reiNone the export is PDF/A-3: PDFA rpaNone is written as PDF/A-3b, rpaA3b and rpaA3a are kept, rpaA4 raises when the document is saved, and so does a profile without XML.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| Profile | TsgcReportEInvoiceProfile | reiNone | reiNone (nothing embedded), reiMinimum, reiBasicWL, reiBasic, reiEN16931, reiExtended or reiXRechnung. Written to fx:ConformanceLevel of the XMP metadata. |
| FileName | string | — | Name of the embedded file. Empty writes factur-x.xml, or xrechnung.xml for reiXRechnung. |
| Version | string | 1.0 | Factur-X version written to fx:Version of the XMP metadata. |
| XML | TBytes | — | Not published (public). The raw XML bytes, embedded unchanged; the property keeps its own copy. byte[] in .NET. |

| Method | Description |
| --- | --- |
| LoadXMLFromFile(const aFileName: string) | Reads the bytes of a file, never transcoded. |
| LoadXMLFromStream(aStream: TStream) | Reads the bytes of a stream from its position to the end, never transcoded. |
| SetXML(const aXML: string) | Stores the XML text as UTF-8 without BOM. |
| Clear | Profile reiNone, empty FileName, Version 1.0 and no XML. |
| Assign(aSource: TPersistent) | Copies the settings and the XML of another TsgcReportPDFEInvoice. |

### Outline

When the prepared pages have bookmarks, SaveToFile and SaveToStream write them as the outline of the PDF: one PDF bookmark per entry, nested like the entries, with a destination at the page and the top of the band or item that created it. Without bookmarks no outline is written, so the PDF does not change. The PDF does not ask the reader to open its bookmarks pane. See Bookmarks and outline.

### Hyperlinks and anchors

Items with a Hyperlink become link annotations: a URI action for an external address, or a jump to the page and the top of an anchor. In tagged output each link is a Link structure element, for PDF/UA and PDF/A-3a. See Hyperlinks and anchors.

### Tables

The cells of a table item are drawn as text with the frames and back colours of their styles. In tagged output each table is one Table structure element, also when it continues on the next pages: THead, TBody and TFoot by row kind, one TR per printed row, TH with Scope Column for the header row cells, TH with Scope Row for the RowHeader cells, and TD for the others, with RowSpan and ColSpan attributes for merged cells. Empty cells are empty TD or TH elements. The AltText of the item is the /Alt of the Table. Header rows repeated on a new page are pagination artifacts, and a row cut across two pages is read as one cell per column: the second part is an artifact and its text is added to the ActualText of the first part. Links in cells are Link elements inside their TD. See Accessibility.

### Example: accessible, archival PDF

```pascal
pdfExport.PDFA := rpaA3a;
pdfExport.PDFUA := True;
pdfExport.Language := 'en-US';
pdfExport.Title := sgcReport.Title;
oPages := sgcEngine.Prepare;
try
  pdfExport.SaveToFile(oPages, 'invoice_pdfa3a_ua1.pdf');
finally
  oPages.Free;
end;
```

### Example: PDF/A-4 with PDF/UA-2

rpaA4 writes PDF/A-4, which has no level A or B. Accessibility comes from PDF/UA, so set PDFUA to True and choose rpuPart2 to claim PDF/UA-2 in the same file. See PDF/A-4 and PDF/UA-2.

```pascal
procedure SavePDFA4(pdfExport: TsgcReportPDFExport; oPages: TsgcReportPreparedPages);
begin
  pdfExport.PDFA := rpaA4;
  pdfExport.PDFUA := True;
  pdfExport.PDFUAPart := rpuPart2;
  pdfExport.Language := 'en-US';
  pdfExport.SaveToFile(oPages, 'invoice_pdfa4_ua2.pdf');
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `FontManager: TsgcReportFontManager` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) | `__property TsgcReportFontManager * FontManager;` | Not published (public). See Fonts. |
| `FixedCreationDate: TDateTime` | `TDateTime` | `__property System::TDateTime FixedCreationDate;` | Not published (public). Pins PDF/A creation and modification dates for byte-identical output. |
| `FixedDocumentID: string` | `string` | `__property UnicodeString FixedDocumentID;` | Not published (public). Pins the /ID to the MD5 of this value. |
| `Compress: Boolean` | `Boolean` | `__property bool Compress;` | Object streams and a compressed cross-reference; content streams are always compressed. |
| `PDFA: TsgcReportPDFAMode` | [TsgcReportPDFAMode](../types/TsgcReportPDFAMode.md) | `__property TsgcReportPDFAMode PDFA;` | rpaNone, rpaA3b, rpaA3a or rpaA4 (PDF/A-4, written as PDF 2.0). See PDF/A. |
| `PDFUA: Boolean` | `Boolean` | `__property bool PDFUA;` | Writes the PDF/UA structure tree (part 1 unless PDFUAPart says otherwise); combinable with PDFA. rpaA4 is tagged only when PDFUA is True. See Accessibility. |
| `PDFUAPart: TsgcReportPDFUAPart` | [TsgcReportPDFUAPart](../types/TsgcReportPDFUAPart.md) | `__property TsgcReportPDFUAPart PDFUAPart;` | rpuPart1 writes PDF/UA-1, rpuPart2 writes PDF/UA-2 (PDF 2.0). Used only when PDFUA is True; with PDFUA False it is ignored. rpuPart2 needs PDFA set to rpaNone or rpaA4, combined with rpaA3b or rpaA3a it raises when the document is saved. See PDF/UA-2. |
| `EInvoice: TsgcReportPDFEInvoice` | [TsgcReportPDFEInvoice](../types/TsgcReportPDFEInvoice.md) | `__property TsgcReportPDFEInvoice * EInvoice;` | E-invoice XML (Factur-X, ZUGFeRD, XRechnung) supplied by the application and embedded as a PDF/A-3 associated file when EInvoice.Profile is not reiNone. Assigning the property copies the settings. See EInvoice below and E-invoice PDF/A-3. |
| `Title: string` | `string` | `__property UnicodeString Title;` | PDF document metadata. |
| `Author: string` | `string` | `__property UnicodeString Author;` | PDF document metadata. |
| `Subject: string` | `string` | `__property UnicodeString Subject;` | PDF document metadata. |
| `Keywords: string` | `string` | `__property UnicodeString Keywords;` | PDF document metadata. |
| `Language: string` | `string` | `__property UnicodeString Language;` | BCP 47 natural language, written by the tagged export. |
| `Creator: string` | `string` | `__property UnicodeString Creator;` | PDF document metadata. |
| `Producer: string` | `string` | `__property UnicodeString Producer;` | PDF document metadata. |
| `Warnings: TStrings (read-only)` | `TStrings` | `__property TStrings * Warnings /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnAfterRender: TsgcReportPDFDocumentEvent` | [TsgcReportPDFDocumentEvent](../types/TsgcReportPDFDocumentEvent.md) | `__property TsgcReportPDFDocumentEvent OnAfterRender;` | Fires once every page is rendered, before the document is saved. |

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

| Methods | Description |
| --- | --- |
| `SaveToStream` | Renders the prepared pages to a stream. |
| `SaveToFile` | Renders the prepared pages to a file. |

## Method details

### SaveToStream

Renders the prepared pages to a stream.

```pascal
procedure SaveToStream(aPages: TsgcReportPreparedPages; aStream: TStream);
```

```cpp
void __fastcall SaveToStream(TsgcReportPreparedPages * aPages, TStream * aStream);
```

### SaveToFile

Renders the prepared pages to a file.

```pascal
procedure SaveToFile(aPages: TsgcReportPreparedPages; const aFileName: string);
```

```cpp
void __fastcall SaveToFile(TsgcReportPreparedPages * aPages, const UnicodeString aFileName);
```

