# TsgcPDFBarcodeSymbol

kind: class
unit: sgcPDF_Barcode_Symbol

## Overview

**TsgcPDFBarcodeSymbol** (unit sgcPDF_Barcode_Symbol) is the framework neutral barcode behind TsgcPDFBarcodeControl and TsgcPDFBarcodeFMX. It encodes one barcode with the encoders of TsgcPDFBarcodeGenerator, lays it out on a grid of modules and writes it as SVG text, as a PNG image or as vector rectangles on a PDF page. It uses no VCL, FMX or GDI, so it is part of the core package and also works in services, console applications and on Linux 64-bit.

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

```pascal
procedure CreateShippingLabel(const aFileName: string);
var
  oSymbol: TsgcPDFBarcodeSymbol;
  oPDF: TsgcPDFDocument;
  oPage: TsgcPDFPage;
begin
  oSymbol := TsgcPDFBarcodeSymbol.Create;
  try
    oSymbol.Symbology := bcGS1_128;
    oSymbol.Text := '(01)09501101530003(17)261231';
    oSymbol.BarHeight := 30;
    if not oSymbol.Encode then
      raise Exception.Create(oSymbol.LastError);
    oPDF := TsgcPDFDocument.Create;
    try
      oPage := oPDF.AddPage(595, 842);
      // black on white in a 300 x 90 points box, bottom left corner 50, 700
      oSymbol.DrawToPDF(oPage, 50, 700, 300, 90, $000000, $FFFFFF);
      // a quarter turn clockwise, navy, the text line in Courier
      oSymbol.Rotation := br90;
      oSymbol.DrawToPDF(oPage.Content, 450, 350, 90, 300, $000080, $FFFFFF,
        sfCourier);
      oPDF.SaveToFile(aFileName);
    finally
      oPDF.Free;
    end;
    // the same symbol as SVG (2 units per module) and PNG (3 pixels)
    oSymbol.Rotation := br0;
    oSymbol.SaveToSVG(ChangeFileExt(aFileName, '.svg'), 2, $000000, $FFFFFF,
      'Arial');
    oSymbol.SaveToPNG(ChangeFileExt(aFileName, '.png'), 3, $000000, $FFFFFF,
      'Arial');
  finally
    oSymbol.Free;
  end;
end;
```

```cpp
void CreateShippingLabel(const String aFileName)
{
  TsgcPDFBarcodeSymbol *oSymbol = new TsgcPDFBarcodeSymbol();
  try
  {
    oSymbol->Symbology = bcGS1_128;
    oSymbol->Text = "(01)09501101530003(17)261231";
    oSymbol->BarHeight = 30;
    if (!oSymbol->Encode())
      throw Exception(oSymbol->LastError);
    TsgcPDFDocument *oPDF = new TsgcPDFDocument();
    try
    {
      TsgcPDFPage *oPage = oPDF->AddPage(595, 842);
      // black on white in a 300 x 90 points box, bottom left corner 50, 700
      oSymbol->DrawToPDF(oPage, 50, 700, 300, 90, 0x000000, 0xFFFFFF);
      // a quarter turn clockwise, navy, the text line in Courier
      oSymbol->Rotation = br90;
      oSymbol->DrawToPDF(oPage->Content, 450, 350, 90, 300, 0x000080, 0xFFFFFF,
        sfCourier);
      oPDF->SaveToFile(aFileName);
    }
    __finally
    {
      delete oPDF;
    }
    // the same symbol as SVG (2 units per module) and PNG (3 pixels)
    oSymbol->Rotation = br0;
    oSymbol->SaveToSVG(ChangeFileExt(aFileName, ".svg"), 2, 0x000000, 0xFFFFFF,
      "Arial");
    oSymbol->SaveToPNG(ChangeFileExt(aFileName, ".png"), 3, 0x000000, 0xFFFFFF,
      "Arial");
  }
  __finally
  {
    delete oSymbol;
  }
}
```

### Custom Painting

LayoutAxes computes the whole pixel layout the controls paint with, for a box of aWidth by aHeight pixels whose top left corner is aLeft, aTop. aFit sets the module size (aModuleSize pixels with bfModuleSize), the symbol is centred, and a linear symbol with BarHeight 0 fills the box across the bars. It returns one TsgcPDFBarcodeAxis per axis, and `sgcPDFBarcodeAxisPos(aAxis, aIndex)` returns the pixel of grid line aIndex (0 to Count). Neighbouring runs share their edges, so no gaps appear between the modules.

```pascal
procedure PaintSymbol(aSymbol: TsgcPDFBarcodeSymbol; aCanvas: TCanvas;
  const aRect: TRect);
var
  vX, vY: TsgcPDFBarcodeAxis;
  vRuns: TsgcPDFBarcodeRuns;
  i: Integer;
begin
  if not aSymbol.Encode then
    Exit;
  // the largest whole module size that fits, centred in aRect
  aSymbol.LayoutAxes(bfFitInteger, 0, aRect.Left, aRect.Top,
    aRect.Right - aRect.Left, aRect.Bottom - aRect.Top, vX, vY);
  aCanvas.Brush.Style := bsSolid;
  aCanvas.Brush.Color := clBlack;
  vRuns := aSymbol.Runs;
  for i := 0 to Length(vRuns) - 1 do
    aCanvas.FillRect(Rect(sgcPDFBarcodeAxisPos(vX, vRuns[i].Col),
      sgcPDFBarcodeAxisPos(vY, vRuns[i].Row),
      sgcPDFBarcodeAxisPos(vX, vRuns[i].Col + vRuns[i].Cols),
      sgcPDFBarcodeAxisPos(vY, vRuns[i].Row + vRuns[i].Rows)));
end;
```

```cpp
void PaintSymbol(TsgcPDFBarcodeSymbol *aSymbol, TCanvas *aCanvas,
  const TRect &aRect)
{
  if (!aSymbol->Encode())
    return;
  // the largest whole module size that fits, centred in aRect
  TsgcPDFBarcodeAxis vX, vY;
  aSymbol->LayoutAxes(bfFitInteger, 0, aRect.Left, aRect.Top, aRect.Width(),
    aRect.Height(), vX, vY);
  aCanvas->Brush->Style = bsSolid;
  aCanvas->Brush->Color = clBlack;
  TsgcPDFBarcodeRuns vRuns = aSymbol->Runs();
  for (int i = 0; i < vRuns.Length; i++)
    aCanvas->FillRect(TRect(sgcPDFBarcodeAxisPos(vX, vRuns[i].Col),
      sgcPDFBarcodeAxisPos(vY, vRuns[i].Row),
      sgcPDFBarcodeAxisPos(vX, vRuns[i].Col + vRuns[i].Cols),
      sgcPDFBarcodeAxisPos(vY, vRuns[i].Row + vRuns[i].Rows)));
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

| Delphi | Type | Description |
| --- | --- | --- |
| `LastError: string (read-only)` | `string` | Why the text cannot be encoded. |
| `ModuleWidth: Integer (read-only)` | `Integer` | The size of the rotated grid in modules, quiet zone and text band included. 0 when the text is invalid. |
| `ModuleHeight: Integer (read-only)` | `Integer` | The size of the rotated grid in modules, quiet zone and text band included. 0 when the text is invalid. |
| `Symbology: TsgcPDFBarcodeType` | [TsgcPDFBarcodeType](./TsgcPDFBarcodeType.md) | The symbology: bcCode128 (default), bcCode39, bcEAN13, bcEAN8, bcUPCA, bcITF, bcCodabar, bcGS1_128, or the 2D symbologies bcQRCode, bcDataMatrix and bcPDF417. |
| `Text: string` | `string` | The data to encode. QR Code, DataMatrix and PDF417 encode the UTF-8 bytes of the text. A linear symbology accepts only its own character set, and GS1-128 takes the application identifiers in parentheses. |
| `QuietZone: Integer` | `Integer` | The light margin in modules. -1 (default) uses the standard of the symbology: 10 for linear symbols, on the left and the right, and 4 for QR Code, 1 for DataMatrix and 2 for PDF417, on the four sides. |
| `BarHeight: Integer` | `Integer` | The height of the bars of a linear symbol in modules. 0 (default) fills the available height. |
| `ShowText: Boolean` | `Boolean` | Draws the human-readable line under the bars of a linear symbol. Default True. 2D symbols have no text line. |
| `Rotation: TsgcPDFBarcodeRotation` | [TsgcPDFBarcodeRotation](./TsgcPDFBarcodeRotation.md) | br0 (default), br90, br180 or br270: quarter turns clockwise. The text line turns with the symbol. |
| `QRErrorLevel: TsgcPDFQRErrorLevel` | [TsgcPDFQRErrorLevel](./TsgcPDFQRErrorLevel.md) | QR Code error correction: qrecL, qrecM (default), qrecQ or qrecH. |
| `QRMode: TsgcPDFQRMode` | [TsgcPDFQRMode](./TsgcPDFQRMode.md) | QR Code encoding mode: qrmByte (default), qrmAuto, qrmNumeric or qrmAlphanumeric. |
| `QRVersion: Integer` | `Integer` | 0 (default) picks the smallest QR Code version that fits, 1 to 40 fixes the version. |
| `DataMatrixShape: TsgcPDFDataMatrixShape` | [TsgcPDFDataMatrixShape](./TsgcPDFDataMatrixShape.md) | dmsSquare (default), dmsRectangle or dmsAuto (the smallest symbol of any shape). |
| `PDF417SecurityLevel: Integer` | `Integer` | PDF417 security level 0 to 8, -1 (default) is automatic. |
| `PDF417Columns: Integer` | `Integer` | PDF417 data columns 1 to 30, 0 (default) is automatic. |
| `PDF417RowHeight: Integer` | `Integer` | The height of a PDF417 row in modules. Default 3. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | A property changed. The barcode controls use the OnChange of their Symbol to repaint, so do not replace it there. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function Encode: Boolean;
function ModuleAt(aCol, aRow: Integer): Boolean;
function Runs: TsgcPDFBarcodeRuns;
function TextBounds(out aCol, aRow, aCols, aRows: Integer): Boolean;
function FitModuleSize(aWidth, aHeight: Integer): Integer;
procedure LayoutAxes(aFit: TsgcPDFBarcodeFit; aModuleSize, aLeft, aTop, aWidth, aHeight: Integer; out aX, aY: TsgcPDFBarcodeAxis);
procedure SaveToSVG(aStream: TStream; aModuleSize: Integer; aFore, aBack: Cardinal; const aFontName: string);
procedure SaveToSVG(const aFileName: string; aModuleSize: Integer; aFore, aBack: Cardinal; const aFontName: string);
procedure SaveToPNG(aStream: TStream; aModuleSize: Integer; aFore, aBack: Cardinal; const aFontName: string);
procedure SaveToPNG(const aFileName: string; aModuleSize: Integer; aFore, aBack: Cardinal; const aFontName: string);
procedure DrawToPDF(aPage: TObject; aX, aY, aWidth, aHeight: Double; aFore, aBack: Cardinal; aFont: TsgcPDFStandardFont = sfHelvetica);
```

| Methods | Description |
| --- | --- |
| `Assign` | Copies the published properties of another symbol. |
| `Encode` | Encodes the symbol when a property changed since the last call and returns True when the text is valid. The other methods call it when needed. |
| `ModuleAt` | True when the module at aCol, aRow of the rotated grid is dark. |
| `Runs` | The dark modules as TsgcPDFBarcodeRun rectangles (Col, Row, Cols, Rows), merged per row and then across rows, ordered by row and column. Empty when the text is invalid. |
| `TextBounds` | The band of the text line on the rotated grid. False when the symbol draws no text: 2D symbologies, ShowText off or an invalid text. |
| `FitModuleSize` | The largest whole module size at which the symbol fits aWidth by aHeight pixels, 0 when one pixel per module does not fit. For a linear symbol with BarHeight 0 only the text band and one module of bars count across the bars, because the bars fill the height. |
| `LayoutAxes` | The whole pixel layout of the grid in a box, the one the controls paint with. See Custom Painting. |
| `SaveToSVG` | Writes the symbol as SVG with aModuleSize units per module, aFore on aBack. The text line uses the font family aFontName. |
| `SaveToPNG` | Writes the symbol as a PNG image with aModuleSize pixels per module, through the pure Pascal raster canvas. The text line uses the operating system TrueType font aFontName, or a sans serif face when it is not installed. Without any usable font the PNG has no text line. |
| `DrawToPDF` | Draws the symbol on a PDF page. See Drawing on a PDF Page. |

## Method details

### Assign

Copies the published properties of another symbol.

```pascal
procedure Assign(Source: TPersistent);
```

```cpp
void __fastcall Assign(TPersistent * Source);
```

### Encode

Encodes the symbol when a property changed since the last call and returns True when the text is valid. The other methods call it when needed.

```pascal
function Encode: Boolean;
```

```cpp
bool __fastcall Encode();
```

### ModuleAt

True when the module at aCol, aRow of the rotated grid is dark.

```pascal
function ModuleAt(aCol, aRow: Integer): Boolean;
```

```cpp
bool __fastcall ModuleAt(int aCol, int aRow);
```

### Runs

The dark modules as TsgcPDFBarcodeRun rectangles (Col, Row, Cols, Rows), merged per row and then across rows, ordered by row and column. Empty when the text is invalid.

```pascal
function Runs: TsgcPDFBarcodeRuns;
```

```cpp
TsgcPDFBarcodeRuns __fastcall Runs();
```

### TextBounds

The band of the text line on the rotated grid. False when the symbol draws no text: 2D symbologies, ShowText off or an invalid text.

```pascal
function TextBounds(out aCol, aRow, aCols, aRows: Integer): Boolean;
```

```cpp
bool __fastcall TextBounds(int &aCol, int &aRow, int &aCols, int &aRows);
```

### FitModuleSize

The largest whole module size at which the symbol fits aWidth by aHeight pixels, 0 when one pixel per module does not fit. For a linear symbol with BarHeight 0 only the text band and one module of bars count across the bars, because the bars fill the height.

```pascal
function FitModuleSize(aWidth, aHeight: Integer): Integer;
```

```cpp
int __fastcall FitModuleSize(int aWidth, int aHeight);
```

### LayoutAxes

The whole pixel layout of the grid in a box, the one the controls paint with. See Custom Painting.

```pascal
procedure LayoutAxes(aFit: TsgcPDFBarcodeFit; aModuleSize, aLeft, aTop, aWidth, aHeight: Integer; out aX, aY: TsgcPDFBarcodeAxis);
```

```cpp
void __fastcall LayoutAxes(TsgcPDFBarcodeFit aFit, int aModuleSize, int aLeft, int aTop, int aWidth, int aHeight, TsgcPDFBarcodeAxis &aX, TsgcPDFBarcodeAxis &aY);
```

### SaveToSVG

Writes the symbol as SVG with aModuleSize units per module, aFore on aBack. The text line uses the font family aFontName.

```pascal
procedure SaveToSVG(aStream: TStream; aModuleSize: Integer; aFore, aBack: Cardinal; const aFontName: string);
procedure SaveToSVG(const aFileName: string; aModuleSize: Integer; aFore, aBack: Cardinal; const aFontName: string);
```

```cpp
void __fastcall SaveToSVG(TStream * aStream, int aModuleSize, unsigned int aFore, unsigned int aBack, const UnicodeString aFontName);
void __fastcall SaveToSVG(const UnicodeString aFileName, int aModuleSize, unsigned int aFore, unsigned int aBack, const UnicodeString aFontName);
```

### SaveToPNG

Writes the symbol as a PNG image with aModuleSize pixels per module, through the pure Pascal raster canvas. The text line uses the operating system TrueType font aFontName, or a sans serif face when it is not installed. Without any usable font the PNG has no text line.

```pascal
procedure SaveToPNG(aStream: TStream; aModuleSize: Integer; aFore, aBack: Cardinal; const aFontName: string);
procedure SaveToPNG(const aFileName: string; aModuleSize: Integer; aFore, aBack: Cardinal; const aFontName: string);
```

```cpp
void __fastcall SaveToPNG(TStream * aStream, int aModuleSize, unsigned int aFore, unsigned int aBack, const UnicodeString aFontName);
void __fastcall SaveToPNG(const UnicodeString aFileName, int aModuleSize, unsigned int aFore, unsigned int aBack, const UnicodeString aFontName);
```

### DrawToPDF

Draws the symbol on a PDF page. See Drawing on a PDF Page.

```pascal
procedure DrawToPDF(aPage: TObject; aX, aY, aWidth, aHeight: Double; aFore, aBack: Cardinal; aFont: TsgcPDFStandardFont = sfHelvetica);
```

```cpp
void __fastcall DrawToPDF(TObject * aPage, double aX, double aY, double aWidth, double aHeight, unsigned int aFore, unsigned int aBack, TsgcPDFStandardFont aFont = sfHelvetica);
```

