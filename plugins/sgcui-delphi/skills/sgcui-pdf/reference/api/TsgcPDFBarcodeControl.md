# TsgcPDFBarcodeControl

unit: sgcPDF_Barcode_VCL

Add `sgcPDF_Barcode_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFBarcodeControl** (unit sgcPDF_Barcode_VCL) is a VCL control that shows a barcode or a 2D symbol on a form. It hosts a TsgcPDFBarcodeSymbol, which encodes the text with the encoders of TsgcPDFBarcodeGenerator, and paints one filled rectangle per run of dark modules, so every module starts and ends on a whole pixel and the symbol stays sharp for scanners. It supports the eleven symbologies of sgcPDF: Code 128, Code 39, EAN-13, EAN-8, UPC-A, ITF, Codabar, GS1-128, QR Code, DataMatrix and PDF417.

The control paints with the VCL canvas only, without GDI+, so it works from Delphi 7. It is installed by the VCL packages, on the **sgcPDF** palette page. The same symbol can be saved as PNG or SVG, or drawn on a PDF page with the same modules as on the screen.

### Example

```pascal
procedure TMainForm.CreateBarcode;
begin
  FBarcode := TsgcPDFBarcodeControl.Create(Self);
  FBarcode.Parent := Self;
  FBarcode.SetBounds(16, 16, 320, 140);
  FBarcode.Symbology := bcEAN13;
  FBarcode.Text := '5901234123457';
  FBarcode.BarHeight := 60;
  FBarcode.BarColor := clNavy;
  FBarcode.Font.Name := 'Arial';
  FBarcode.OnError := OnBarcodeError;
end;

procedure TMainForm.OnBarcodeError(Sender: TObject; const aError: string);
begin
  // the control draws a hatched frame, the event tells why
  Caption := aError;
end;

procedure TMainForm.SaveBarcode(const aFileName: string);
begin
  if FBarcode.IsValid then
  begin
    // 4 pixels per module, BarColor on Color
    FBarcode.SaveToPNG(ChangeFileExt(aFileName, '.png'), 4);
    FBarcode.SaveToSVG(ChangeFileExt(aFileName, '.svg'), 4);
  end;
end;
```

```cpp
void __fastcall TMainForm::CreateBarcode()
{
  FBarcode = new TsgcPDFBarcodeControl(this);
  FBarcode->Parent = this;
  FBarcode->SetBounds(16, 16, 320, 140);
  FBarcode->Symbology = bcEAN13;
  FBarcode->Text = "5901234123457";
  FBarcode->BarHeight = 60;
  FBarcode->BarColor = clNavy;
  FBarcode->Font->Name = "Arial";
  FBarcode->OnError = OnBarcodeError;
}

void __fastcall TMainForm::OnBarcodeError(TObject *Sender, const String aError)
{
  // the control draws a hatched frame, the event tells why
  Caption = aError;
}

void __fastcall TMainForm::SaveBarcode(const String aFileName)
{
  if (FBarcode->IsValid())
  {
    // 4 pixels per module, BarColor on Color
    FBarcode->SaveToPNG(ChangeFileExt(aFileName, ".png"), 4);
    FBarcode->SaveToSVG(ChangeFileExt(aFileName, ".svg"), 4);
  }
}
```

### Adding the Control to a PDF

TsgcPDFBarcodeSymbol.DrawToPDF draws the symbol of the control on a PDF page as vector rectangles, with the same modules, rotation, quiet zone and text line as on the screen. DrawToPDF takes colours as $RRGGBB, while a VCL TColor is $BBGGRR, so swap the red and the blue bytes first.

```pascal
procedure AddBarcodeToPDF(aControl: TsgcPDFBarcodeControl;
  const aFileName: string);
var
  oPDF: TsgcPDFDocument;
  oPage: TsgcPDFPage;
  vFore, vBack: Cardinal;
begin
  // TColor is $BBGGRR and DrawToPDF takes $RRGGBB: swap red and blue
  vFore := Cardinal(ColorToRGB(aControl.BarColor));
  vFore := ((vFore and $FF) shl 16) or (vFore and $FF00) or
    ((vFore shr 16) and $FF);
  vBack := Cardinal(ColorToRGB(aControl.Color));
  vBack := ((vBack and $FF) shl 16) or (vBack and $FF00) or
    ((vBack shr 16) and $FF);
  oPDF := TsgcPDFDocument.Create;
  try
    oPage := oPDF.AddPage(595, 842);
    // the modules, rotation, quiet zone and text line of the control,
    // fitted in a 250 x 100 points box whose bottom left corner is 50, 680
    aControl.Symbol.DrawToPDF(oPage, 50, 680, 250, 100, vFore, vBack,
      sfHelvetica);
    oPDF.SaveToFile(aFileName);
  finally
    oPDF.Free;
  end;
end;
```

```cpp
void AddBarcodeToPDF(TsgcPDFBarcodeControl *aControl, const String aFileName)
{
  // TColor is $BBGGRR and DrawToPDF takes $RRGGBB: swap red and blue
  unsigned vFore = (unsigned)ColorToRGB(aControl->BarColor);
  vFore = ((vFore & 0xFF) << 16) | (vFore & 0xFF00) | ((vFore >> 16) & 0xFF);
  unsigned vBack = (unsigned)ColorToRGB(aControl->Color);
  vBack = ((vBack & 0xFF) << 16) | (vBack & 0xFF00) | ((vBack >> 16) & 0xFF);
  TsgcPDFDocument *oPDF = new TsgcPDFDocument();
  try
  {
    TsgcPDFPage *oPage = oPDF->AddPage(595, 842);
    // the modules, rotation, quiet zone and text line of the control,
    // fitted in a 250 x 100 points box whose bottom left corner is 50, 680
    aControl->Symbol->DrawToPDF(oPage, 50, 680, 250, 100, vFore, vBack,
      sfHelvetica);
    oPDF->SaveToFile(aFileName);
  }
  __finally
  {
    delete oPDF;
  }
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Symbol: TsgcPDFBarcodeSymbol (read-only)` | [TsgcPDFBarcodeSymbol](../types/TsgcPDFBarcodeSymbol.md) | `__property TsgcPDFBarcodeSymbol * Symbol /* read-only */;` | The hosted symbol, read only. The control owns it and uses its OnChange. Use it to draw the symbol on a PDF page (DrawToPDF) or to read Runs, ModuleWidth and ModuleHeight. |
| `Symbology: TsgcPDFBarcodeType` | [TsgcPDFBarcodeType](../types/TsgcPDFBarcodeType.md) | `__property TsgcPDFBarcodeType Symbology;` | The symbology: bcCode128 (default), bcCode39, bcEAN13, bcEAN8, bcUPCA, bcITF, bcCodabar, bcGS1_128, or the 2D symbologies bcQRCode, bcDataMatrix and bcPDF417. |
| `Text: string` | `string` | `__property UnicodeString Text;` | The data to encode. QR Code, DataMatrix and PDF417 encode the UTF-8 bytes of the text. A linear symbology accepts only its own character set, and GS1-128 takes the application identifiers in parentheses. |
| `QuietZone: Integer` | `Integer` | `__property int QuietZone;` | The light margin in modules. -1 (default) uses the standard of the symbology: 10 for linear symbols, on the left and the right, and 4 for QR Code, 1 for DataMatrix and 2 for PDF417, on the four sides. |
| `BarHeight: Integer` | `Integer` | `__property int BarHeight;` | The height of the bars of a linear symbol in modules. 0 (default) fills the available height. |
| `ShowText: Boolean` | `Boolean` | `__property bool ShowText;` | Draws the human-readable line under the bars of a linear symbol. Default True. 2D symbols have no text line. |
| `Rotation: TsgcPDFBarcodeRotation` | [TsgcPDFBarcodeRotation](../types/TsgcPDFBarcodeRotation.md) | `__property TsgcPDFBarcodeRotation Rotation;` | br0 (default), br90, br180 or br270: quarter turns clockwise. The text line turns with the symbol. |
| `Fit: TsgcPDFBarcodeFit` | [TsgcPDFBarcodeFit](../types/TsgcPDFBarcodeFit.md) | `__property TsgcPDFBarcodeFit Fit;` | bfFitInteger (default): the largest whole number of pixels per module that fits, centred. bfModuleSize: exactly ModuleSize pixels per module, centred. bfStretch: the symbol fills the control and modules may differ by one pixel. |
| `ModuleSize: Integer` | `Integer` | `__property int ModuleSize;` | Pixels per module for bfModuleSize. Default 2. It is scaled with the form on high DPI screens. |
| `Color` |  | `__property Color;` | The background and the light modules. Default clWhite. |
| `BarColor: TColor` | `TColor` | `__property TColor BarColor;` | The dark modules. Default clBlack. |
| `Font: TFont` | `TFont` | `__property TFont * Font;` | The face, style and colour of the text line. Its height follows the module size (8 modules in a band of 12 modules under the bars), so Font.Size is ignored. A TrueType font is always used. |
| `ParentFont: Boolean` | `Boolean` | `__property bool ParentFont;` | The face, style and colour of the text line. Its height follows the module size (8 modules in a band of 12 modules under the bars), so Font.Size is ignored. A TrueType font is always used. |
| `Transparent: Boolean` | `Boolean` | `__property bool Transparent;` | Leaves the background unpainted, so the parent shows between the bars. Default False. |
| `QRErrorLevel: TsgcPDFQRErrorLevel` | [TsgcPDFQRErrorLevel](../types/TsgcPDFQRErrorLevel.md) | `__property TsgcPDFQRErrorLevel QRErrorLevel;` | QR Code error correction: qrecL, qrecM (default), qrecQ or qrecH. |
| `QRMode: TsgcPDFQRMode` | [TsgcPDFQRMode](../types/TsgcPDFQRMode.md) | `__property TsgcPDFQRMode QRMode;` | QR Code encoding mode: qrmByte (default), qrmAuto, qrmNumeric or qrmAlphanumeric. |
| `QRVersion: Integer` | `Integer` | `__property int QRVersion;` | 0 (default) picks the smallest QR Code version that fits, 1 to 40 fixes the version. |
| `DataMatrixShape: TsgcPDFDataMatrixShape` | [TsgcPDFDataMatrixShape](../types/TsgcPDFDataMatrixShape.md) | `__property TsgcPDFDataMatrixShape DataMatrixShape;` | dmsSquare (default), dmsRectangle or dmsAuto (the smallest symbol of any shape). |
| `PDF417SecurityLevel: Integer` | `Integer` | `__property int PDF417SecurityLevel;` | PDF417 security level 0 to 8, -1 (default) is automatic. |
| `PDF417Columns: Integer` | `Integer` | `__property int PDF417Columns;` | PDF417 data columns 1 to 30, 0 (default) is automatic. |
| `PDF417RowHeight: Integer` | `Integer` | `__property int PDF417RowHeight;` | The height of a PDF417 row in modules. Default 3. |
| `Align` |  | `__property Align;` | Standard VCL properties. |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` | Standard VCL properties. |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` | Standard VCL properties. |
| `Hint: string` | `string` | `__property UnicodeString Hint;` | Standard VCL properties. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` | The control was clicked. |
| `OnError: TsgcPDFBarcodeErrorEvent` | [TsgcPDFBarcodeErrorEvent](../types/TsgcPDFBarcodeErrorEvent.md) | `__property TsgcPDFBarcodeErrorEvent OnError;` | Called with Sender and aError (Symbol.LastError) when the text cannot be encoded, once for every change of the symbol. The control then draws a thin hatched frame. Painting never raises. |

## Methods

Delphi

```pascal
function IsValid: Boolean;
procedure PaintTo(aCanvas: TCanvas; const aRect: TRect);
procedure SaveToPNG(aStream: TStream; aModuleSize: Integer);
procedure SaveToPNG(const aFileName: string; aModuleSize: Integer);
procedure SaveToSVG(aStream: TStream; aModuleSize: Integer);
procedure SaveToSVG(const aFileName: string; aModuleSize: Integer);
```

C++Builder

```cpp
bool __fastcall IsValid();
void __fastcall PaintTo(TCanvas * aCanvas, const TRect &aRect);
void __fastcall SaveToPNG(TStream * aStream, int aModuleSize);
void __fastcall SaveToPNG(const UnicodeString aFileName, int aModuleSize);
void __fastcall SaveToSVG(TStream * aStream, int aModuleSize);
void __fastcall SaveToSVG(const UnicodeString aFileName, int aModuleSize);
```

| Methods | Description |
| --- | --- |
| `IsValid` | True when the text can be encoded. Symbol.LastError tells why not. |
| `PaintTo` | Paints the symbol into aRect of any canvas, for example a bitmap or a printer canvas, the way the control paints itself: the background (unless Transparent), the modules and the text line, or the hatched frame when the text is invalid. |
| `SaveToPNG` | Saves the symbol as a PNG image with aModuleSize pixels per module, BarColor on Color. The text line uses the face of Font and BarColor. |
| `SaveToSVG` | Saves the symbol as SVG with aModuleSize units per module, with the same colours and font as SaveToPNG. |

## Method details

### IsValid

True when the text can be encoded. Symbol.LastError tells why not.

```pascal
function IsValid: Boolean;
```

```cpp
bool __fastcall IsValid();
```

### PaintTo

Paints the symbol into aRect of any canvas, for example a bitmap or a printer canvas, the way the control paints itself: the background (unless Transparent), the modules and the text line, or the hatched frame when the text is invalid.

```pascal
procedure PaintTo(aCanvas: TCanvas; const aRect: TRect);
```

```cpp
void __fastcall PaintTo(TCanvas * aCanvas, const TRect &aRect);
```

### SaveToPNG

Saves the symbol as a PNG image with aModuleSize pixels per module, BarColor on Color. The text line uses the face of Font and BarColor.

```pascal
procedure SaveToPNG(aStream: TStream; aModuleSize: Integer);
procedure SaveToPNG(const aFileName: string; aModuleSize: Integer);
```

```cpp
void __fastcall SaveToPNG(TStream * aStream, int aModuleSize);
void __fastcall SaveToPNG(const UnicodeString aFileName, int aModuleSize);
```

### SaveToSVG

Saves the symbol as SVG with aModuleSize units per module, with the same colours and font as SaveToPNG.

```pascal
procedure SaveToSVG(aStream: TStream; aModuleSize: Integer);
procedure SaveToSVG(const aFileName: string; aModuleSize: Integer);
```

```cpp
void __fastcall SaveToSVG(TStream * aStream, int aModuleSize);
void __fastcall SaveToSVG(const UnicodeString aFileName, int aModuleSize);
```

