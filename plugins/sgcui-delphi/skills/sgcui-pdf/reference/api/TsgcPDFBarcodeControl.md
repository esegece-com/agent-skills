# TsgcPDFBarcodeControl

unit: sgcPDF_Barcode_VCL

Add `sgcPDF_Barcode_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Symbol: TsgcPDFBarcodeSymbol (read-only)` | [TsgcPDFBarcodeSymbol](../types/TsgcPDFBarcodeSymbol.md) | `__property TsgcPDFBarcodeSymbol * Symbol /* read-only */;` |
| `Symbology: TsgcPDFBarcodeType` | [TsgcPDFBarcodeType](../types/TsgcPDFBarcodeType.md) | `__property TsgcPDFBarcodeType Symbology;` |
| `Text: string` | `string` | `__property UnicodeString Text;` |
| `QuietZone: Integer` | `Integer` | `__property int QuietZone;` |
| `BarHeight: Integer` | `Integer` | `__property int BarHeight;` |
| `ShowText: Boolean` | `Boolean` | `__property bool ShowText;` |
| `Rotation: TsgcPDFBarcodeRotation` | [TsgcPDFBarcodeRotation](../types/TsgcPDFBarcodeRotation.md) | `__property TsgcPDFBarcodeRotation Rotation;` |
| `Fit: TsgcPDFBarcodeFit` | [TsgcPDFBarcodeFit](../types/TsgcPDFBarcodeFit.md) | `__property TsgcPDFBarcodeFit Fit;` |
| `ModuleSize: Integer` | `Integer` | `__property int ModuleSize;` |
| `Color` |  | `__property Color;` |
| `BarColor: TColor` | `TColor` | `__property TColor BarColor;` |
| `Font: TFont` | `TFont` | `__property TFont * Font;` |
| `ParentFont: Boolean` | `Boolean` | `__property bool ParentFont;` |
| `Transparent: Boolean` | `Boolean` | `__property bool Transparent;` |
| `QRErrorLevel: TsgcPDFQRErrorLevel` | [TsgcPDFQRErrorLevel](../types/TsgcPDFQRErrorLevel.md) | `__property TsgcPDFQRErrorLevel QRErrorLevel;` |
| `QRMode: TsgcPDFQRMode` | [TsgcPDFQRMode](../types/TsgcPDFQRMode.md) | `__property TsgcPDFQRMode QRMode;` |
| `QRVersion: Integer` | `Integer` | `__property int QRVersion;` |
| `DataMatrixShape: TsgcPDFDataMatrixShape` | [TsgcPDFDataMatrixShape](../types/TsgcPDFDataMatrixShape.md) | `__property TsgcPDFDataMatrixShape DataMatrixShape;` |
| `PDF417SecurityLevel: Integer` | `Integer` | `__property int PDF417SecurityLevel;` |
| `PDF417Columns: Integer` | `Integer` | `__property int PDF417Columns;` |
| `PDF417RowHeight: Integer` | `Integer` | `__property int PDF417RowHeight;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnError: TsgcPDFBarcodeErrorEvent` | [TsgcPDFBarcodeErrorEvent](../types/TsgcPDFBarcodeErrorEvent.md) | `__property TsgcPDFBarcodeErrorEvent OnError;` |

## Methods

Delphi

```pascal
function IsValid: Boolean;
procedure PaintTo(aCanvas: TCanvas; const aRect: TRect);
procedure SaveToPNG(aStream: TStream; aModuleSize: Integer);
procedure SaveToSVG(aStream: TStream; aModuleSize: Integer);
```

C++Builder

```cpp
bool __fastcall IsValid();
void __fastcall PaintTo(TCanvas * aCanvas, const TRect &aRect);
void __fastcall SaveToPNG(TStream * aStream, int aModuleSize);
void __fastcall SaveToSVG(TStream * aStream, int aModuleSize);
```

