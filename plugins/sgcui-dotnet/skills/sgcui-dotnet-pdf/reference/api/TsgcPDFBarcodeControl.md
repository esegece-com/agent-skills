# TsgcPDFBarcodeControl

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.WinForms
host: WinForms
delphi: TsgcPDFBarcodeControl, TsgcPDFBarcodeFMX (unit sgcPDF_Barcode_VCL)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFBarcodeControl** (unit sgcPDF_Barcode_VCL) is a VCL control that shows a barcode or a 2D symbol on a form. It hosts a TsgcPDFBarcodeSymbol, which encodes the text with the encoders of TsgcPDFBarcodeGenerator, and paints one filled rectangle per run of dark modules, so every module starts and ends on a whole pixel and the symbol stays sharp for scanners. It supports the eleven symbologies of sgcPDF: Code 128, Code 39, EAN-13, EAN-8, UPC-A, ITF, Codabar, GS1-128, QR Code, DataMatrix and PDF417.

The control paints with the VCL canvas only, without GDI+, so it works from Delphi 7. It is installed by the VCL packages, on the **sgcPDF** palette page. The same symbol can be saved as PNG or SVG, or drawn on a PDF page with the same modules as on the screen.

In .NET, **TsgcPDFBarcodeControl** is a Windows Forms control of the **esegece.sgcPDF.WinForms** package. It derives from System.Windows.Forms.Control, is double buffered, takes no focus, and has the same properties, methods and OnError event. Color is BackColor (default White), the text line takes the face of Font and the colour of ForeColor, Align is Dock and OnClick is the Click event. Colours are System.Drawing.Color values, PaintTo takes a Graphics and a Rectangle, IsValid is a method, and ModuleSize follows the DPI scaling of the form. The PDFBarcodeControl demo shows every symbology. The WPF twin is TsgcWpfPDFBarcodeControl and the Avalonia one is TsgcAvaloniaPDFBarcodeControl, with the BarcodeControlWpf and BarcodeControlAvalonia demos.

### Example

```csharp
private TsgcPDFBarcodeControl FBarcode;

public void CreateBarcode()
{
  FBarcode = new TsgcPDFBarcodeControl();
  FBarcode.Parent = this;
  FBarcode.SetBounds(16, 16, 320, 140);
  FBarcode.Symbology = TsgcPDFBarcodeType.bcEAN13;
  FBarcode.Text = "5901234123457";
  FBarcode.BarHeight = 60;
  FBarcode.BarColor = Color.Navy;
  // the text line takes the face of Font and the colour of ForeColor
  FBarcode.Font = new Font("Arial", 9F);
  FBarcode.ForeColor = Color.Navy;
  FBarcode.OnError = OnBarcodeError;
}

void OnBarcodeError(object Sender, string AError)
{
  // the control draws a hatched frame, the event tells why
  Text = AError;
}

public void SaveBarcode(string AFileName)
{
  if (FBarcode.IsValid())
  {
    // 4 pixels per module, BarColor on BackColor
    FBarcode.SaveToPNG(Path.ChangeExtension(AFileName, ".png"), 4);
    FBarcode.SaveToSVG(Path.ChangeExtension(AFileName, ".svg"), 4);
  }
}
```

### Adding the Control to a PDF

TsgcPDFBarcodeSymbol.DrawToPDF draws the symbol of the control on a PDF page as vector rectangles, with the same modules, rotation, quiet zone and text line as on the screen. DrawToPDF takes colours as $RRGGBB, while a VCL TColor is $BBGGRR, so swap the red and the blue bytes first.

In .NET, `Color.ToArgb()` returns 0xAARRGGBB and DrawToPDF ignores the top byte, so BarColor and BackColor pass as `(uint)Color.ToArgb()`, with no byte swap.

```csharp
static void AddBarcodeToPDF(TsgcPDFBarcodeControl AControl, string AFileName)
{
  // Color.ToArgb() is 0xAARRGGBB and DrawToPDF ignores the top byte
  uint vFore = (uint)AControl.BarColor.ToArgb();
  uint vBack = (uint)AControl.BackColor.ToArgb();
  using (TsgcPDFDocument oPDF = new TsgcPDFDocument())
  {
    TsgcPDFPage oPage = oPDF.AddPage(595, 842);
    // the modules, rotation, quiet zone and text line of the control,
    // fitted in a 250 x 100 points box whose bottom left corner is 50, 680
    AControl.Symbol.DrawToPDF(oPage, 50, 680, 250, 100, vFore, vBack,
      TsgcPDFStandardFont.sfHelvetica);
    oPDF.SaveToFile(AFileName);
  }
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `Color BackColor { get; set; }` | `Color` | |
| `Color BarColor { get; set; }` | `Color` | The dark modules. Default clBlack. |
| `int BarHeight { get; set; }` | `int` | The height of the bars of a linear symbol in modules. 0 (default) fills the available height. |
| `TsgcPDFDataMatrixShape DataMatrixShape { get; set; }` | [TsgcPDFDataMatrixShape](../types/TsgcPDFDataMatrixShape.md) | dmsSquare (default), dmsRectangle or dmsAuto (the smallest symbol of any shape). |
| `TsgcPDFBarcodeFit Fit { get; set; }` | [TsgcPDFBarcodeFit](../types/TsgcPDFBarcodeFit.md) | bfFitInteger (default): the largest whole number of pixels per module that fits, centred. bfModuleSize: exactly ModuleSize pixels per module, centred. bfStretch: the symbol fills the control and modules may differ by one pixel. |
| `int ModuleSize { get; set; }` | `int` | Pixels per module for bfModuleSize. Default 2. It is scaled with the form on high DPI screens. |
| `TsgcPDFBarcodeErrorEvent OnError { get; set; }` | [TsgcPDFBarcodeErrorEvent](../types/TsgcPDFBarcodeErrorEvent.md) | Called with Sender and aError (Symbol.LastError) when the text cannot be encoded, once for every change of the symbol. The control then draws a thin hatched frame. Painting never raises. |
| `int PDF417Columns { get; set; }` | `int` | PDF417 data columns 1 to 30, 0 (default) is automatic. |
| `int PDF417RowHeight { get; set; }` | `int` | The height of a PDF417 row in modules. Default 3. |
| `int PDF417SecurityLevel { get; set; }` | `int` | PDF417 security level 0 to 8, -1 (default) is automatic. |
| `TsgcPDFQRErrorLevel QRErrorLevel { get; set; }` | [TsgcPDFQRErrorLevel](../types/TsgcPDFQRErrorLevel.md) | QR Code error correction: qrecL, qrecM (default), qrecQ or qrecH. |
| `TsgcPDFQRMode QRMode { get; set; }` | [TsgcPDFQRMode](../types/TsgcPDFQRMode.md) | QR Code encoding mode: qrmByte (default), qrmAuto, qrmNumeric or qrmAlphanumeric. |
| `int QRVersion { get; set; }` | `int` | 0 (default) picks the smallest QR Code version that fits, 1 to 40 fixes the version. |
| `int QuietZone { get; set; }` | `int` | The light margin in modules. -1 (default) uses the standard of the symbology: 10 for linear symbols, on the left and the right, and 4 for QR Code, 1 for DataMatrix and 2 for PDF417, on the four sides. |
| `TsgcPDFBarcodeRotation Rotation { get; set; }` | [TsgcPDFBarcodeRotation](../types/TsgcPDFBarcodeRotation.md) | br0 (default), br90, br180 or br270: quarter turns clockwise. The text line turns with the symbol. |
| `bool ShowText { get; set; }` | `bool` | Draws the human-readable line under the bars of a linear symbol. Default True. 2D symbols have no text line. |
| `TsgcPDFBarcodeSymbol Symbol { get; }` | [TsgcPDFBarcodeSymbol](../types/TsgcPDFBarcodeSymbol.md) | The hosted symbol, read only. The control owns it and uses its OnChange. Use it to draw the symbol on a PDF page (DrawToPDF) or to read Runs, ModuleWidth and ModuleHeight. |
| `TsgcPDFBarcodeType Symbology { get; set; }` | [TsgcPDFBarcodeType](../types/TsgcPDFBarcodeType.md) | The symbology: bcCode128 (default), bcCode39, bcEAN13, bcEAN8, bcUPCA, bcITF, bcCodabar, bcGS1_128, or the 2D symbologies bcQRCode, bcDataMatrix and bcPDF417. |
| `string Text { get; set; }` | `string` | The data to encode. QR Code, DataMatrix and PDF417 encode the UTF-8 bytes of the text. A linear symbology accepts only its own character set, and GS1-128 takes the application identifiers in parentheses. |
| `bool Transparent { get; set; }` | `bool` | Leaves the background unpainted, so the parent shows between the bars. Default False. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool IsValid()` | `bool` | True when the text can be encoded. Symbol.LastError tells why not. |
| `void PaintTo(Graphics AGraphics, Rectangle ARect)` | `void` | Paints the symbol into aRect of any canvas, for example a bitmap or a printer canvas, the way the control paints itself: the background (unless Transparent), the modules and the text line, or the hatched frame when the text is invalid. |
| `void SaveToPNG(Stream AStream, int AModuleSize)` | `void` | Saves the symbol as a PNG image with aModuleSize pixels per module, BarColor on Color. The text line uses the face of Font and BarColor. |
| `void SaveToPNG(string AFileName, int AModuleSize)` | `void` | Saves the symbol as a PNG image with aModuleSize pixels per module, BarColor on Color. The text line uses the face of Font and BarColor. |
| `void SaveToSVG(Stream AStream, int AModuleSize)` | `void` | Saves the symbol as SVG with aModuleSize units per module, with the same colours and font as SaveToPNG. |
| `void SaveToSVG(string AFileName, int AModuleSize)` | `void` | Saves the symbol as SVG with aModuleSize units per module, with the same colours and font as SaveToPNG. |

