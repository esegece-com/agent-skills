# TsgcReportPDFExport

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReportPDFExport (unit sgcReports_Export_PDF)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

```csharp
pdfExport.PDFA = TsgcReportPDFAMode.rpaA3a;
pdfExport.PDFUA = true;
pdfExport.Language = "en-US";
pdfExport.Title = sgcReport.Title;
TsgcReportPreparedPages oPages = sgcEngine.Prepare();
pdfExport.SaveToFile(oPages, "invoice_pdfa3a_ua1.pdf");
```

### Example: PDF/A-4 with PDF/UA-2

rpaA4 writes PDF/A-4, which has no level A or B. Accessibility comes from PDF/UA, so set PDFUA to True and choose rpuPart2 to claim PDF/UA-2 in the same file. See PDF/A-4 and PDF/UA-2.

```csharp
public static void SavePDFA4(TsgcReportPDFExport pdfExport, TsgcReportPreparedPages oPages)
{
    pdfExport.PDFA = TsgcReportPDFAMode.rpaA4;
    pdfExport.PDFUA = true;
    pdfExport.PDFUAPart = TsgcReportPDFUAPart.rpuPart2;
    pdfExport.Language = "en-US";
    pdfExport.SaveToFile(oPages, "invoice_pdfa4_ua2.pdf");
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string Author { get; set; }` | `string` | PDF document metadata. |
| `bool Compress { get; set; }` | `bool` | Object streams and a compressed cross-reference; content streams are always compressed. |
| `string Creator { get; set; }` | `string` | PDF document metadata. |
| `TsgcReportPDFEInvoice EInvoice { get; set; }` | [TsgcReportPDFEInvoice](../types/TsgcReportPDFEInvoice.md) | E-invoice XML (Factur-X, ZUGFeRD, XRechnung) supplied by the application and embedded as a PDF/A-3 associated file when EInvoice.Profile is not reiNone. Assigning the property copies the settings. See EInvoice below and E-invoice PDF/A-3. |
| `DateTime FixedCreationDate { get; set; }` | `DateTime` | Not published (public). Pins PDF/A creation and modification dates for byte-identical output. |
| `string FixedDocumentID { get; set; }` | `string` | Not published (public). Pins the /ID to the MD5 of this value. |
| `TsgcReportFontManager FontManager { get; set; }` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) | Not published (public). See Fonts. |
| `string Keywords { get; set; }` | `string` | PDF document metadata. |
| `string Language { get; set; }` | `string` | BCP 47 natural language, written by the tagged export. |
| `TsgcReportPDFDocumentEvent OnAfterRender { get; set; }` | [TsgcReportPDFDocumentEvent](../types/TsgcReportPDFDocumentEvent.md) | Fires once every page is rendered, before the document is saved. |
| `TsgcReportPDFAMode PDFA { get; set; }` | [TsgcReportPDFAMode](../types/TsgcReportPDFAMode.md) | rpaNone, rpaA3b, rpaA3a or rpaA4 (PDF/A-4, written as PDF 2.0). See PDF/A. |
| `bool PDFUA { get; set; }` | `bool` | Writes the PDF/UA structure tree (part 1 unless PDFUAPart says otherwise); combinable with PDFA. rpaA4 is tagged only when PDFUA is True. See Accessibility. |
| `TsgcReportPDFUAPart PDFUAPart { get; set; }` | [TsgcReportPDFUAPart](../types/TsgcReportPDFUAPart.md) | rpuPart1 writes PDF/UA-1, rpuPart2 writes PDF/UA-2 (PDF 2.0). Used only when PDFUA is True; with PDFUA False it is ignored. rpuPart2 needs PDFA set to rpaNone or rpaA4, combined with rpaA3b or rpaA3a it raises when the document is saved. See PDF/UA-2. |
| `string Producer { get; set; }` | `string` | PDF document metadata. |
| `string Subject { get; set; }` | `string` | PDF document metadata. |
| `string Title { get; set; }` | `string` | PDF document metadata. |
| `TsgcStringList Warnings { get; }` | [TsgcStringList](../types/TsgcStringList.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void SaveToFile(TsgcReportPreparedPages aPages, string aFileName)` | `void` | Renders the prepared pages to a file. |
| `void SaveToStream(TsgcReportPreparedPages aPages, Stream aStream)` | `void` | Renders the prepared pages to a stream. |

