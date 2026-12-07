# TsgcPDFBarcodeSymbol

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Overview

**TsgcPDFBarcodeSymbol** (unit sgcPDF_Barcode_Symbol) is the framework neutral barcode behind TsgcPDFBarcodeControl and TsgcPDFBarcodeFMX. It encodes one barcode with the encoders of TsgcPDFBarcodeGenerator, lays it out on a grid of modules and writes it as SVG text, as a PNG image or as vector rectangles on a PDF page. It uses no VCL, FMX or GDI, so it is part of the core package and also works in services, console applications and on Linux 64-bit.

In .NET, TsgcPDFBarcodeSymbol is a class of the **esegece.sgcPDF** package and uses no Windows Forms, so it also works in services and on Linux and macOS. Colours are `uint` values 0xRRGGBB, Runs() returns a TsgcPDFBarcodeRun array, OnChange is a TNotifyEvent property, TsgcPDFBarcodeErrorEvent is the delegate `void (object Sender, string AError)`, and sgcPDFBarcodeAxisPos and the CS_SGC_PDF_BARCODE constants are static members of the class `sgcPDF_Barcode_Symbol`.

### The Module Grid

- The grid holds the whole symbol after the rotation, including the quiet zone and, for a linear symbology with ShowText, the band of the human-readable line.
- The text band is 12 modules high and sits under the bars before the rotation. The text is 8 modules high, its baseline is 10 modules from the edge of the band next to the bars, and it is centred along the band. Control characters show as spaces.
- A linear symbol whose BarHeight is 0 counts 50 modules of bars in ModuleHeight and in the SVG and PNG output. The controls and DrawToPDF make its bars fill the available height instead.
- Rotation turns the symbol clockwise in quarter turns.
- Colours are $RRGGBB and the top byte is ignored, so a FireMonkey TAlphaColor passes as it is, while the red and blue bytes of a VCL TColor must be swapped.

### Drawing on a PDF Page

DrawToPDF draws the symbol as vector graphics, so a PDF page shows exactly what a barcode control shows. It replaces mapping the properties of a control to TsgcPDFBarcodeOptions by hand: the rotation, the quiet zone, the bar height and the text line come from the symbol. TsgcPDFBarcodeGenerator.DrawBarcode is still the shortest way to draw a barcode straight from data.

| Parameter | Description |
| --- | --- |
| aPage: TObject | A TsgcPDFPage or its content builder, `TsgcPDFPage.Content`, as for DrawBarcode. Any other object raises an exception. |
| aX, aY: Double | The bottom left corner of the box in points. The PDF y axis goes up. |
| aWidth, aHeight: Double | The size of the box in points. An empty box raises an exception. |
| aFore: Cardinal | The colour of the bars and the text line, $RRGGBB. |
| aBack: Cardinal | The colour painted under the whole symbol, quiet zone included, $RRGGBB. |
| aFont: TsgcPDFStandardFont | The standard PDF font of the text line. Default sfHelvetica. |

- Size: the symbol takes the largest module size that fits the box, not only whole points, and is centred in it. A linear symbol with BarHeight 0 fills the box across the bars, like FitModuleSize and LayoutAxes.
- Output: the aBack rectangle, then one filled rectangle per entry of Runs in aFore, so every module edge sits exactly on the module grid, then the text line, all inside a saved graphics state.
- Text: the text line is drawn in aFont with a size of 8 modules, its baseline 10 modules from the edge of the band next to the bars, centred on the band, and it turns clockwise with the symbol.
- Errors: an invalid text raises an exception with LastError and draws nothing.

### Example

A GS1-128 label drawn on a PDF page twice, the second time turned a quarter turn, and saved as SVG and PNG, with no form and no control:

```csharp
static void CreateShippingLabel(string AFileName)
{
  TsgcPDFBarcodeSymbol oSymbol = new TsgcPDFBarcodeSymbol();
  oSymbol.Symbology = TsgcPDFBarcodeType.bcGS1_128;
  oSymbol.Text = "(01)09501101530003(17)261231";
  oSymbol.BarHeight = 30;
  if (!oSymbol.Encode())
    throw new Exception(oSymbol.LastError);
  using (TsgcPDFDocument oPDF = new TsgcPDFDocument())
  {
    TsgcPDFPage oPage = oPDF.AddPage(595, 842);
    // black on white in a 300 x 90 points box, bottom left corner 50, 700
    oSymbol.DrawToPDF(oPage, 50, 700, 300, 90, 0x000000, 0xFFFFFF);
    // a quarter turn clockwise, navy, the text line in Courier
    oSymbol.Rotation = TsgcPDFBarcodeRotation.br90;
    oSymbol.DrawToPDF(oPage.Content, 450, 350, 90, 300, 0x000080, 0xFFFFFF,
      TsgcPDFStandardFont.sfCourier);
    oPDF.SaveToFile(AFileName);
  }
  // the same symbol as SVG (2 units per module) and PNG (3 pixels)
  oSymbol.Rotation = TsgcPDFBarcodeRotation.br0;
  oSymbol.SaveToSVG(Path.ChangeExtension(AFileName, ".svg"), 2, 0x000000, 0xFFFFFF,
    "Arial");
  oSymbol.SaveToPNG(Path.ChangeExtension(AFileName, ".png"), 3, 0x000000, 0xFFFFFF,
    "Arial");
}
```

### Custom Painting

LayoutAxes computes the whole pixel layout the controls paint with, for a box of aWidth by aHeight pixels whose top left corner is aLeft, aTop. aFit sets the module size (aModuleSize pixels with bfModuleSize), the symbol is centred, and a linear symbol with BarHeight 0 fills the box across the bars. It returns one TsgcPDFBarcodeAxis per axis, and `sgcPDFBarcodeAxisPos(aAxis, aIndex)` returns the pixel of grid line aIndex (0 to Count). Neighbouring runs share their edges, so no gaps appear between the modules.

```csharp
static void PaintSymbol(TsgcPDFBarcodeSymbol ASymbol, Graphics AGraphics, Rectangle ARect)
{
  if (!ASymbol.Encode())
    return;
  // the largest whole module size that fits, centred in ARect
  TsgcPDFBarcodeAxis vX, vY;
  ASymbol.LayoutAxes(TsgcPDFBarcodeFit.bfFitInteger, 0, ARect.Left, ARect.Top,
    ARect.Width, ARect.Height, out vX, out vY);
  // pixel i covers [i, i + 1), so whole pixel rectangles fill exactly their pixels
  AGraphics.PixelOffsetMode = PixelOffsetMode.Half;
  TsgcPDFBarcodeRun[] vRuns = ASymbol.Runs();
  for (int i = 0; i < vRuns.Length; i++)
  {
    int vLeft = sgcPDF_Barcode_Symbol.sgcPDFBarcodeAxisPos(vX, vRuns[i].Col);
    int vTop = sgcPDF_Barcode_Symbol.sgcPDFBarcodeAxisPos(vY, vRuns[i].Row);
    int vRight = sgcPDF_Barcode_Symbol.sgcPDFBarcodeAxisPos(vX, vRuns[i].Col + vRuns[i].Cols);
    int vBottom = sgcPDF_Barcode_Symbol.sgcPDFBarcodeAxisPos(vY, vRuns[i].Row + vRuns[i].Rows);
    AGraphics.FillRectangle(Brushes.Black, vLeft, vTop, vRight - vLeft, vBottom - vTop);
  }
}
```

### Types and Constants

| Name | Description |
| --- | --- |
| TsgcPDFBarcodeRotation | br0, br90, br180, br270: quarter turns clockwise. |
| TsgcPDFBarcodeFit | bfFitInteger, bfModuleSize, bfStretch: how the controls and LayoutAxes size the modules. |
| TsgcPDFBarcodeRun, TsgcPDFBarcodeRuns | A rectangle of dark modules on the rotated grid (Col, Row, Cols, Rows) and the array that Runs returns. |
| TsgcPDFBarcodeAxis | How the grid lines of one axis map to whole pixels: Origin, Module (pixels per module) and Count (modules); with Module 0 (bfStretch), Span pixels are spread over Count modules. FillStart, FillCount and FillPixels describe the band that fills the box, the bars of a linear symbol with BarHeight 0. |
| sgcPDFBarcodeAxisPos(const aAxis: TsgcPDFBarcodeAxis; aIndex: Integer): Integer | The pixel of grid line aIndex on an axis of LayoutAxes. |
| TsgcPDFBarcodeErrorEvent | `procedure(Sender: TObject; const aError: string) of object`, the OnError event of both barcode controls. |
| CS_SGC_PDF_BARCODE_TEXT_BAND, CS_SGC_PDF_BARCODE_TEXT_SIZE, CS_SGC_PDF_BARCODE_TEXT_BASELINE | The text line in modules: band height 12, font size 8, baseline 10. |
| CS_SGC_PDF_BARCODE_BAR_HEIGHT | 50, the bar height in modules of a linear symbol with BarHeight 0 in ModuleHeight, SVG and PNG. |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int BarHeight { get; set; }` | `int` | The height of the bars of a linear symbol in modules. 0 (default) fills the available height. |
| `TsgcPDFDataMatrixShape DataMatrixShape { get; set; }` | [TsgcPDFDataMatrixShape](TsgcPDFDataMatrixShape.md) | dmsSquare (default), dmsRectangle or dmsAuto (the smallest symbol of any shape). |
| `string LastError { get; }` | `string` | Why the text cannot be encoded. |
| `int ModuleHeight { get; }` | `int` | The size of the rotated grid in modules, quiet zone and text band included. 0 when the text is invalid. |
| `int ModuleWidth { get; }` | `int` | The size of the rotated grid in modules, quiet zone and text band included. 0 when the text is invalid. |
| `TNotifyEvent OnChange { get; set; }` | [TNotifyEvent](TNotifyEvent.md) | A property changed. The barcode controls use the OnChange of their Symbol to repaint, so do not replace it there. |
| `int PDF417Columns { get; set; }` | `int` | PDF417 data columns 1 to 30, 0 (default) is automatic. |
| `int PDF417RowHeight { get; set; }` | `int` | The height of a PDF417 row in modules. Default 3. |
| `int PDF417SecurityLevel { get; set; }` | `int` | PDF417 security level 0 to 8, -1 (default) is automatic. |
| `TsgcPDFQRErrorLevel QRErrorLevel { get; set; }` | [TsgcPDFQRErrorLevel](TsgcPDFQRErrorLevel.md) | QR Code error correction: qrecL, qrecM (default), qrecQ or qrecH. |
| `TsgcPDFQRMode QRMode { get; set; }` | [TsgcPDFQRMode](TsgcPDFQRMode.md) | QR Code encoding mode: qrmByte (default), qrmAuto, qrmNumeric or qrmAlphanumeric. |
| `int QRVersion { get; set; }` | `int` | 0 (default) picks the smallest QR Code version that fits, 1 to 40 fixes the version. |
| `int QuietZone { get; set; }` | `int` | The light margin in modules. -1 (default) uses the standard of the symbology: 10 for linear symbols, on the left and the right, and 4 for QR Code, 1 for DataMatrix and 2 for PDF417, on the four sides. |
| `TsgcPDFBarcodeRotation Rotation { get; set; }` | [TsgcPDFBarcodeRotation](TsgcPDFBarcodeRotation.md) | br0 (default), br90, br180 or br270: quarter turns clockwise. The text line turns with the symbol. |
| `bool ShowText { get; set; }` | `bool` | Draws the human-readable line under the bars of a linear symbol. Default True. 2D symbols have no text line. |
| `TsgcPDFBarcodeType Symbology { get; set; }` | [TsgcPDFBarcodeType](TsgcPDFBarcodeType.md) | The symbology: bcCode128 (default), bcCode39, bcEAN13, bcEAN8, bcUPCA, bcITF, bcCodabar, bcGS1_128, or the 2D symbologies bcQRCode, bcDataMatrix and bcPDF417. |
| `string Text { get; set; }` | `string` | The data to encode. QR Code, DataMatrix and PDF417 encode the UTF-8 bytes of the text. A linear symbology accepts only its own character set, and GS1-128 takes the application identifiers in parentheses. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object Source)` | `void` | Copies the published properties of another symbol. |
| `void DrawToPDF(object APage, double AX, double AY, double AWidth, double AHeight, uint AFore, uint ABack)` | `void` | Draws the symbol on a PDF page. See Drawing on a PDF Page. |
| `void DrawToPDF(object APage, double AX, double AY, double AWidth, double AHeight, uint AFore, uint ABack, TsgcPDFStandardFont AFont)` | `void` | Draws the symbol on a PDF page. See Drawing on a PDF Page. |
| `bool Encode()` | `bool` | Encodes the symbol when a property changed since the last call and returns True when the text is valid. The other methods call it when needed. |
| `int FitModuleSize(int AWidth, int AHeight)` | `int` | The largest whole module size at which the symbol fits aWidth by aHeight pixels, 0 when one pixel per module does not fit. For a linear symbol with BarHeight 0 only the text band and one module of bars count across the bars, because the bars fill the height. |
| `void LayoutAxes(TsgcPDFBarcodeFit AFit, int AModuleSize, int ALeft, int ATop, int AWidth, int AHeight, out TsgcPDFBarcodeAxis AX, out TsgcPDFBarcodeAxis AY)` | `void` | The whole pixel layout of the grid in a box, the one the controls paint with. See Custom Painting. |
| `bool ModuleAt(int ACol, int ARow)` | `bool` | True when the module at aCol, aRow of the rotated grid is dark. |
| `TsgcPDFBarcodeRun[] Runs()` | [TsgcPDFBarcodeRun[]](TsgcPDFBarcodeRun.md) | The dark modules as TsgcPDFBarcodeRun rectangles (Col, Row, Cols, Rows), merged per row and then across rows, ordered by row and column. Empty when the text is invalid. |
| `void SaveToPNG(Stream AStream, int AModuleSize, uint AFore, uint ABack, string AFontName)` | `void` | Writes the symbol as a PNG image with aModuleSize pixels per module, through the pure Pascal raster canvas. The text line uses the operating system TrueType font aFontName, or a sans serif face when it is not installed. Without any usable font the PNG has no text line. |
| `void SaveToPNG(string AFileName, int AModuleSize, uint AFore, uint ABack, string AFontName)` | `void` | Writes the symbol as a PNG image with aModuleSize pixels per module, through the pure Pascal raster canvas. The text line uses the operating system TrueType font aFontName, or a sans serif face when it is not installed. Without any usable font the PNG has no text line. |
| `void SaveToSVG(Stream AStream, int AModuleSize, uint AFore, uint ABack, string AFontName)` | `void` | Writes the symbol as SVG with aModuleSize units per module, aFore on aBack. The text line uses the font family aFontName. |
| `void SaveToSVG(string AFileName, int AModuleSize, uint AFore, uint ABack, string AFontName)` | `void` | Writes the symbol as SVG with aModuleSize units per module, aFore on aBack. The text line uses the font family aFontName. |
| `bool TextBounds(out int ACol, out int ARow, out int ACols, out int ARows)` | `bool` | The band of the text line on the rotated grid. False when the symbol draws no text: 2D symbologies, ShowText off or an invalid text. |

