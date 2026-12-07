# TsgcPDFThumbnailViewFMX - Example

Extracted from `uPDFOpenView.pas` in the **PDF/FMX/00.QuickStart/04.PDFOpenView** demo: the interface `uses` clause, the `TsgcPDFThumbnailViewFMX` instance declarations and the routines that use them.

API reference: [TsgcPDFThumbnailViewFMX](../reference/api/TsgcPDFThumbnailViewFMX.md)
Source demo: `PDF/FMX/00.QuickStart/04.PDFOpenView` (file `uPDFOpenView.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Graphics,
  FMX.Controls.Presentation, FMX.Layouts, System.SysUtils, System.Classes,
  FMX.Controls, FMX.Forms, FMX.StdCtrls, FMX.Dialogs,
  // sgc
  sgcPDF_Document, sgcPDF_Fonts, sgcPDF_ViewerFMX;

    Thumbs: TsgcPDFThumbnailViewFMX;

```

