---
name: sgcui-pdf
description: Use for the eSeGeCe sgcPDF components in Delphi or C++Builder: create, edit and view PDF documents, text and image extraction, export, optimization, digital signatures and verification, redaction, text outlines, HTML rendering, and the viewer, thumbnail, outline, comments and barcode controls.
compatibility: Requires Delphi 7 to Delphi 13 (FireMonkey from Delphi XE6), or C++Builder 2007 to 13. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI
---

# sgcPDF

sgcPDF creates, reads, edits, signs and displays PDF files in pure Pascal,
with no DLL. The same document class writes new files and loads existing
ones, and the viewer controls show them in VCL and FireMonkey forms.

## When to use this skill

- Create a PDF in code: text, TrueType fonts, graphics, images, tables
- Load a PDF and extract its text, with or without character positions
- Fill, create or flatten AcroForm fields
- Sign a PDF with a certificate and verify existing signatures
- Write PDF/A (1, 2, 3 and 4) and tagged, accessible PDF/UA files
- Redact text and areas so the content is removed, not only covered
- Show a PDF in a form with search, thumbnails, bookmarks, form filling and
  annotation editing
- Stamp, watermark, merge or number the pages of an existing file

For reports with bands and data, load `sgcui-reports`, which writes its PDF
through sgcPDF. For a rich text editor that exports to PDF, load
`sgcui-richedit`.

## Install and uses clause

sgcPDF is in the sgcUI Source folder. The document class and the drawing API
are in `sgcPDF_Document`; the standard font constants (`sfHelvetica`...) are
in `sgcPDF_Fonts`:

```pascal
uses
  sgcPDF_Fonts, sgcPDF_Document;
```

Other units by feature: `sgcPDF_Editor` (stamping, merging), `sgcPDF_PDFA`
(PDF/A levels and validator), `sgcPDF_Tagged` (structure types for tagging),
`sgcPDF_Signatures`, `sgcPDF_Redaction`, `sgcPDF_TextExtract`,
`sgcPDF_Export` (pages to images), `sgcPDF_ViewerVCL` and `sgcPDF_ViewerFMX`.

## Before you start, ask the developer

1. **Create, modify or only read?** `TsgcPDFDocument` creates and loads,
   `TsgcPDFEditor` applies changes to every page of a loaded file, the viewer
   controls display.
2. **Which characters?** The 14 standard fonts cover WinAnsi only and are not
   embedded. Accents beyond WinAnsi, CJK, Arabic or any PDF/A or PDF/UA output
   need a TrueType font (`AddTrueTypeFont` plus `DrawTextTT`).
3. **Archiving or accessibility rules?** PDF/A and PDF/UA are chosen before
   the content is drawn, because they decide fonts, tagging and transparency.
4. **Platform?** Rendering in the VCL viewer and signing with the Windows
   certificate store are Windows features. The core, the raster renderer and
   the FireMonkey viewer also run on Linux64, macOS, iOS and Android.
5. **Encrypted input?** Call `SetPassword` before `LoadFromFile`.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcPDFDocument` | Create, load, save, extract text, forms, PDF/A, PDF/UA |
| `TsgcPDFEditor` | Watermarks, headers, page numbers, form fill and flatten on a loaded file |
| `TsgcPDFTextExtractor` | Text fragments with coordinates, font and size |
| `TsgcPDFSignatureHandler` / `TsgcPDFSignatureVerifier` | Sign with PFX or the Windows store / check signatures |
| `TsgcPDFRedactor` | True redaction of text, areas, images and paths |
| `TsgcPDFExporter` | Render pages to PNG, JPEG, BMP and thumbnails |
| `TsgcPDFOptimizer` | Shrink files: duplicates, image downsampling |
| `TsgcPDFViewerControl` | VCL viewer control |
| `TsgcPDFThumbnailView`, `TsgcPDFOutlineView`, `TsgcPDFCommentsView` | VCL side panels linked to a viewer |
| `TsgcPDFViewerFMX`, `TsgcPDFCommentsViewFMX` | FireMonkey viewer and comments panel |
| `TsgcPDFBarcodeControl` / `TsgcPDFBarcodeFMX` | 1D and 2D barcode controls |

The document, editor, signer and redactor classes are created with `Create`
(no owner) and freed by you.

## Quickstart, create a PDF

```pascal
procedure TForm1.CreateInvoice(const aFileName: string);
var
  oPDF: TsgcPDFDocument;
  oPage: TsgcPDFPage;
  vFont: Integer;
begin
  oPDF := TsgcPDFDocument.Create;
  try
    oPDF.Info.Title := 'Invoice 1024';
    // A4 portrait in points, origin at the bottom left corner
    oPage := oPDF.AddPage(595, 842);
    // standard font: WinAnsi only, not embedded
    oPage.DrawText('Invoice 1024', 50, 780, sfHelveticaBold, 20);
    // TrueType font: embedded, any Unicode text
    vFont := oPDF.AddTrueTypeFont('Arial', False, False);
    oPage.DrawTextTT('Cliente: Jose Nunez', 50, 750, vFont, 12);
    oPage.DrawLine(50, 740, 545, 740, 1.0);
    oPDF.SaveToFile(aFileName);
  finally
    oPDF.Free;
  end;
end;
```

## Quickstart, read, extract and fill

```pascal
oPDF := TsgcPDFDocument.Create;
try
  // oPDF.SetPassword('secret'); // before LoadFromFile for an encrypted file
  oPDF.LoadFromFile(aInput);
  for i := 0 to oPDF.PageCount - 1 do
    vText := vText + string(oPDF.ExtractTextW(i));
  if oPDF.AcroForm.FieldCount > 0 then
  begin
    oPDF.AcroForm.FillField('name', 'John Smith');
    oPDF.AcroForm.SetCheckBox('subscribe', True);
  end;
  oPDF.SaveToFile(aOutput);
finally
  oPDF.Free;
end;
```

New fields are added with `AcroForm.AddTextField`, `AddCheckBox`,
`AddComboBox` and the other `Add*` methods. `TsgcPDFEditor.FlattenForm` turns
the values into page content.

## An accessible, archivable file (PDF/UA plus PDF/A)

```pascal
oPDF := TsgcPDFDocument.Create;
try
  oPDF.Info.Title := 'Quarterly report'; // PDF/UA requires a title
  oPDF.Tagged := True;
  oPDF.StructureTree.Lang := 'en-US';
  vFont := oPDF.AddTrueTypeFont('Arial', False, False); // embedded
  oPage := oPDF.AddPage(595, 842);
  oTag := oPage.Tagging;
  oTag.BeginElement(stH1);
  oPage.DrawTextTT('Quarterly report', 50, 770, vFont, 20);
  oTag.EndElement;
  oTag.BeginElement(stP);
  oPage.DrawTextTT('Sales grew in every region.', 50, 740, vFont, 11);
  oTag.EndElement;
  oPDF.SetPDFALevel(paA2a); // PDF/A-2a
  oPDF.PDFUA := True; // PDF/UA-1
  oPDF.SaveToFile(aFileName); // raises if a PDF/UA rule is not met
finally
  oPDF.Free;
end;
```

For PDF/A without tagging use a `b` level (`paA1b`, `paA2b`, `paA3b`).
PDF/UA-2 is `PDFUAPart := puaPart2` and combines with `paA4` or `paA4f` only.
`TsgcPDFAValidator` checks a loaded file against a level.

## Signing and redaction

```pascal
oSigner := TsgcPDFSignatureHandler.Create;
try
  oSigner.LoadCertificateFromPFX('signer.pfx', 'password');
  oSigner.Reason := 'Approved';
  oSigner.Location := 'Barcelona';
  oSigner.HashAlgorithm := shaSHA256;
  // visible field on page 0: left, bottom, right, top
  oSigner.SetField('Signature1', 0, 50, 50, 250, 100);
  oSigner.SignDocument(aInput, aOutput);
finally
  oSigner.Free;
end;

oRedactor := TsgcPDFRedactor.Create;
try
  oRedactor.AddText('John Smith'); // every match on every page
  oRedactor.AddArea(0, 45, 735, 300, 752); // page 0, points
  vOptions := oRedactor.Options;
  vOptions.OverlayText := 'REDACTED';
  vOptions.RemoveMetadata := True;
  oRedactor.Options := vOptions;
  oRedactor.Apply(aInput, aOutput); // always a full new file
finally
  oRedactor.Free;
end;
```

## The viewer controls

```pascal
FThumbnails := TsgcPDFThumbnailView.Create(Self);
FThumbnails.Parent := Self;
FThumbnails.Align := alLeft;
FThumbnails.Width := 160;

FOutline := TsgcPDFOutlineView.Create(Self);
FOutline.Parent := Self;
FOutline.Align := alRight;
FOutline.Width := 220;

FViewer := TsgcPDFViewerControl.Create(Self);
FViewer.Parent := Self;
FViewer.Align := alClient;
FViewer.ZoomMode := zmFitWidth;
FViewer.ViewMode := pvmContinuous;
FViewer.FormFilling := True;
FViewer.OnPageChange := ViewerPageChange;

FThumbnails.Viewer := FViewer;
FOutline.Viewer := FViewer;
FViewer.LoadFromFile(aFileName);
```

The FireMonkey viewer `TsgcPDFViewerFMX` (unit `sgcPDF_ViewerFMX`) has its
own zoom enumeration: `ZoomMode := fzmFitWidth`, not `zmFitWidth`. Set
`Document` instead of calling `LoadFromFile` to show a `TsgcPDFDocument` you
own. `AnnotationEditing` and `AnnotationTool` turn the viewer into an
annotation editor.

## Things that catch people out

- Coordinates are points from the bottom left corner, and Y grows upwards.
  Rectangles are given as left, bottom, right, top.
- Text drawn with a standard font is not embedded, so PDF/A and PDF/UA saves
  fail or raise. Use `AddTrueTypeFont` and `DrawTextTT`.
- A black rectangle drawn over text does not hide it: the text stays in the
  file. Use `TsgcPDFRedactor`.
- A signature that verifies but is not trusted is signed with a certificate
  that does not chain to a root trusted by Windows, normal for test
  certificates.
- `TsgcPDFRedactionOptions` is a record: read `Options`, change the copy,
  assign it back.
- The viewer renders in the background into a page cache (`CacheSize`).
  After changing page boxes or rotation of a loaded document in code, call
  `RefreshLayout`.
- sgcPDF has no Delphi Community edition.

## Routing

- **Find a component**: `reference/components-index.md` lists every component and its `unit`, grouped by module.
- **Uses clause**: add the component's `unit:` value (shown on its API page) to your `uses` clause. Nothing compiles without it.
- **API detail**: `reference/api/<Component>.md` has the Properties, Events and Methods, each in both Delphi and C++Builder form. Where the help documents a component, the page also opens with an `Overview` section (what it is and how to set it up) and ends with `Method details` (parameters, return value, remarks and examples for each documented method).
- **Option / enum / event types**: property and event types link to `reference/types/<TypeName>.md`, which documents the sub-properties of option classes, the values of enums, and the parameter list of event handlers.
- **Examples**: `examples/index.md` is the full demo catalog; `examples/<Component>.md` is a focused, real usage snippet.
- **Concepts**: `concepts/overview.md` (getting started + uses-clause rule).
- **Version history**: `reference/history.md` lists what changed in each sgcUI release.

Only public and published members are documented. Method bodies, private fields and protected members are intentionally not included.

