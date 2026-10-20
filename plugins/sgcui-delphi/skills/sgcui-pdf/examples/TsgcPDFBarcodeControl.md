# TsgcPDFBarcodeControl - Example

Extracted from `frmMain.pas` in the **PDF/Delphi/PDFBarcodeControls** demo: the interface `uses` clause, the `TsgcPDFBarcodeControl` instance declarations and the routines that use them.

API reference: [TsgcPDFBarcodeControl](../reference/api/TsgcPDFBarcodeControl.md)
Source demo: `PDF/Delphi/PDFBarcodeControls` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcPDF_Document, sgcPDF_Fonts, sgcPDF_Barcodes, sgcPDF_Barcode_Symbol,
  sgcPDF_Barcode_VCL;

  oBarcode: TsgcPDFBarcodeControl;

{ ... truncated, see the full demo at PDF/Delphi/PDFBarcodeControls/frmMain.pas }
```

