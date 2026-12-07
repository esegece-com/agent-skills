# TsgcPDFBarcodeFMX

unit: sgcPDF_Barcode_FMX

Add `sgcPDF_Barcode_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFBarcodeFMX** (unit sgcPDF_Barcode_FMX) is the FireMonkey version of TsgcPDFBarcodeControl. It hosts the same TsgcPDFBarcodeSymbol and paints one rectangle per run of dark modules. The layout is computed in device pixels, with the scale of the canvas, so every module starts and ends on a whole device pixel and stays sharp on high DPI screens. The control clips its painting to its bounds.

It needs Delphi XE5 or newer (on older compilers the unit is empty) and is installed by the FMX packages, on the **sgcPDF** palette page.

### Colours

A TAlphaColor is $AARRGGBB, and the methods of TsgcPDFBarcodeSymbol take $RRGGBB and ignore the top byte. So Color and BarColor pass to DrawToPDF, SaveToSVG and SaveToPNG of the symbol as they are, with no byte swap.

### Example

```pascal
procedure TMainForm.CreateQRCode;
begin
  FQRCode := TsgcPDFBarcodeFMX.Create(Self);
  FQRCode.Parent := Self;
  FQRCode.Align := TAlignLayout.Client;
  FQRCode.Symbology := bcQRCode;
  FQRCode.QRErrorLevel := qrecH;
  FQRCode.Text := 'https://www.esegece.com';
  FQRCode.BarColor := TAlphaColors.Navy;
  FQRCode.OnError := OnBarcodeError;
end;

procedure TMainForm.OnBarcodeError(Sender: TObject; const aError: string);
begin
  Caption := aError;
end;

procedure TMainForm.SaveQRCode;
begin
  // on mobile, write to the documents folder of the application
  if FQRCode.IsValid then
    FQRCode.SaveToPNG(TPath.Combine(TPath.GetDocumentsPath, 'qrcode.png'), 8);
end;

procedure TMainForm.AddQRCodeToPDF(const aFileName: string);
var
  oPDF: TsgcPDFDocument;
begin
  oPDF := TsgcPDFDocument.Create;
  try
    // a TAlphaColor is $AARRGGBB and DrawToPDF ignores the top byte
    FQRCode.Symbol.DrawToPDF(oPDF.AddPage(595, 842), 50, 600, 200, 200,
      FQRCode.BarColor, FQRCode.Color);
    oPDF.SaveToFile(aFileName);
  finally
    oPDF.Free;
  end;
end;
```

```cpp
void __fastcall TMainForm::CreateQRCode()
{
  FQRCode = new TsgcPDFBarcodeFMX(this);
  FQRCode->Parent = this;
  FQRCode->Align = TAlignLayout::Client;
  FQRCode->Symbology = bcQRCode;
  FQRCode->QRErrorLevel = qrecH;
  FQRCode->Text = "https://www.esegece.com";
  FQRCode->BarColor = TAlphaColors::Navy;
  FQRCode->OnError = OnBarcodeError;
}

void __fastcall TMainForm::OnBarcodeError(TObject *Sender, const String aError)
{
  Caption = aError;
}

void __fastcall TMainForm::SaveQRCode()
{
  // on mobile, write to the documents folder of the application
  if (FQRCode->IsValid())
    FQRCode->SaveToPNG(System::Ioutils::TPath::Combine(
      System::Ioutils::TPath::GetDocumentsPath(), "qrcode.png"), 8);
}

void __fastcall TMainForm::AddQRCodeToPDF(const String aFileName)
{
  TsgcPDFDocument *oPDF = new TsgcPDFDocument();
  try
  {
    // a TAlphaColor is $AARRGGBB and DrawToPDF ignores the top byte
    FQRCode->Symbol->DrawToPDF(oPDF->AddPage(595, 842), 50, 600, 200, 200,
      FQRCode->BarColor, FQRCode->Color);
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
| `Symbol: TsgcPDFBarcodeSymbol (read-only)` | [TsgcPDFBarcodeSymbol](../types/TsgcPDFBarcodeSymbol.md) | `__property TsgcPDFBarcodeSymbol * Symbol /* read-only */;` | The hosted symbol, read only. The control owns it and uses its OnChange. |
| `Symbology: TsgcPDFBarcodeType` | [TsgcPDFBarcodeType](../types/TsgcPDFBarcodeType.md) | `__property TsgcPDFBarcodeType Symbology;` | The symbology: bcCode128 (default), bcCode39, bcEAN13, bcEAN8, bcUPCA, bcITF, bcCodabar, bcGS1_128, or the 2D symbologies bcQRCode, bcDataMatrix and bcPDF417. |
| `Text: string` | `string` | `__property UnicodeString Text;` | The data to encode. QR Code, DataMatrix and PDF417 encode the UTF-8 bytes of the text. A linear symbology accepts only its own character set, and GS1-128 takes the application identifiers in parentheses. |
| `QuietZone: Integer` | `Integer` | `__property int QuietZone;` | The light margin in modules. -1 (default) uses the standard of the symbology: 10 for linear symbols, on the left and the right, and 4 for QR Code, 1 for DataMatrix and 2 for PDF417, on the four sides. |
| `BarHeight: Integer` | `Integer` | `__property int BarHeight;` | The height of the bars of a linear symbol in modules. 0 (default) fills the available height. |
| `ShowText: Boolean` | `Boolean` | `__property bool ShowText;` | Draws the human-readable line under the bars of a linear symbol. Default True. 2D symbols have no text line. |
| `Rotation: TsgcPDFBarcodeRotation` | [TsgcPDFBarcodeRotation](../types/TsgcPDFBarcodeRotation.md) | `__property TsgcPDFBarcodeRotation Rotation;` | br0 (default), br90, br180 or br270: quarter turns clockwise. The text line turns with the symbol. |
| `Fit: TsgcPDFBarcodeFit` | [TsgcPDFBarcodeFit](../types/TsgcPDFBarcodeFit.md) | `__property TsgcPDFBarcodeFit Fit;` | bfFitInteger (default): the largest whole number of device pixels per module that fits, centred. bfModuleSize: ModuleSize logical units per module, rounded to whole device pixels, centred. bfStretch: the symbol fills the control and modules may differ by one device pixel. |
| `ModuleSize: Integer` | `Integer` | `__property int ModuleSize;` | Logical units per module for bfModuleSize, like any other FireMonkey size. Default 2. |
| `Color: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor Color;` | The background and the light modules. Default white. |
| `BarColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor BarColor;` | The dark modules. Default black. |
| `TextSettings: TsgcPDFBarcodeTextSettingsFMX` | [TsgcPDFBarcodeTextSettingsFMX](../types/TsgcPDFBarcodeTextSettingsFMX.md) | `__property TsgcPDFBarcodeTextSettingsFMX * TextSettings;` | Font (family and style) and FontColor of the text line. Its height follows the module size, so Font.Size is ignored. |
| `Transparent: Boolean` | `Boolean` | `__property bool Transparent;` | Leaves the background unpainted. Default False. |
| `QRErrorLevel: TsgcPDFQRErrorLevel` | [TsgcPDFQRErrorLevel](../types/TsgcPDFQRErrorLevel.md) | `__property TsgcPDFQRErrorLevel QRErrorLevel;` | QR Code error correction: qrecL, qrecM (default), qrecQ or qrecH. |
| `QRMode: TsgcPDFQRMode` | [TsgcPDFQRMode](../types/TsgcPDFQRMode.md) | `__property TsgcPDFQRMode QRMode;` | QR Code encoding mode: qrmByte (default), qrmAuto, qrmNumeric or qrmAlphanumeric. |
| `QRVersion: Integer` | `Integer` | `__property int QRVersion;` | 0 (default) picks the smallest QR Code version that fits, 1 to 40 fixes the version. |
| `DataMatrixShape: TsgcPDFDataMatrixShape` | [TsgcPDFDataMatrixShape](../types/TsgcPDFDataMatrixShape.md) | `__property TsgcPDFDataMatrixShape DataMatrixShape;` | dmsSquare (default), dmsRectangle or dmsAuto (the smallest symbol of any shape). |
| `PDF417SecurityLevel: Integer` | `Integer` | `__property int PDF417SecurityLevel;` | PDF417 security level 0 to 8, -1 (default) is automatic. |
| `PDF417Columns: Integer` | `Integer` | `__property int PDF417Columns;` | PDF417 data columns 1 to 30, 0 (default) is automatic. |
| `PDF417RowHeight: Integer` | `Integer` | `__property int PDF417RowHeight;` | The height of a PDF417 row in modules. Default 3. |
| `Align` |  | `__property Align;` | Standard FireMonkey properties. Size is published from Delphi XE7, Hint and ShowHint from Delphi XE6. |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` | Standard FireMonkey properties. Size is published from Delphi XE7, Hint and ShowHint from Delphi XE6. |
| `Height` |  | `__property Height;` | Standard FireMonkey properties. Size is published from Delphi XE7, Hint and ShowHint from Delphi XE6. |
| `Margins` |  | `__property Margins;` | Standard FireMonkey properties. Size is published from Delphi XE7, Hint and ShowHint from Delphi XE6. |
| `Position` |  | `__property Position;` | Standard FireMonkey properties. Size is published from Delphi XE7, Hint and ShowHint from Delphi XE6. |
| `Size` |  | `__property Size;` | Standard FireMonkey properties. Size is published from Delphi XE7, Hint and ShowHint from Delphi XE6. |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` | Standard FireMonkey properties. Size is published from Delphi XE7, Hint and ShowHint from Delphi XE6. |
| `Width` |  | `__property Width;` | Standard FireMonkey properties. Size is published from Delphi XE7, Hint and ShowHint from Delphi XE6. |
| `Hint: string` | `string` | `__property UnicodeString Hint;` | Standard FireMonkey properties. Size is published from Delphi XE7, Hint and ShowHint from Delphi XE6. |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` | Standard FireMonkey properties. Size is published from Delphi XE7, Hint and ShowHint from Delphi XE6. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` | The control was clicked or tapped. |
| `OnError: TsgcPDFBarcodeErrorEvent` | [TsgcPDFBarcodeErrorEvent](../types/TsgcPDFBarcodeErrorEvent.md) | `__property TsgcPDFBarcodeErrorEvent OnError;` | Called with Sender and aError (Symbol.LastError) when the text cannot be encoded, once for every change of the symbol. The control then draws a thin hatched frame. Painting never raises. |

## Methods

Delphi

```pascal
function IsValid: Boolean;
procedure SaveToPNG(aStream: TStream; aModuleSize: Integer);
procedure SaveToPNG(const aFileName: string; aModuleSize: Integer);
procedure SaveToSVG(aStream: TStream; aModuleSize: Integer);
procedure SaveToSVG(const aFileName: string; aModuleSize: Integer);
```

C++Builder

```cpp
bool __fastcall IsValid();
void __fastcall SaveToPNG(TStream * aStream, int aModuleSize);
void __fastcall SaveToPNG(const UnicodeString aFileName, int aModuleSize);
void __fastcall SaveToSVG(TStream * aStream, int aModuleSize);
void __fastcall SaveToSVG(const UnicodeString aFileName, int aModuleSize);
```

| Methods | Description |
| --- | --- |
| `IsValid` | True when the text can be encoded. Symbol.LastError tells why not. |
| `SaveToPNG` | Saves the symbol as a PNG image with aModuleSize pixels per module, BarColor on Color. The text line uses the family of TextSettings.Font. |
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

### SaveToPNG

Saves the symbol as a PNG image with aModuleSize pixels per module, BarColor on Color. The text line uses the family of TextSettings.Font.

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

