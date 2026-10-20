# TsgcPDFBarcodeFMX

unit: sgcPDF_Barcode_FMX

Add `sgcPDF_Barcode_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
| `Color: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor Color;` |
| `BarColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor BarColor;` |
| `TextSettings: TsgcPDFBarcodeTextSettingsFMX` | [TsgcPDFBarcodeTextSettingsFMX](../types/TsgcPDFBarcodeTextSettingsFMX.md) | `__property TsgcPDFBarcodeTextSettingsFMX * TextSettings;` |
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
| `Height` |  | `__property Height;` |
| `Margins` |  | `__property Margins;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnError: TsgcPDFBarcodeErrorEvent` | [TsgcPDFBarcodeErrorEvent](../types/TsgcPDFBarcodeErrorEvent.md) | `__property TsgcPDFBarcodeErrorEvent OnError;` |

## Methods

Delphi

```pascal
function IsValid: Boolean;
procedure SaveToPNG(aStream: TStream; aModuleSize: Integer);
procedure SaveToSVG(aStream: TStream; aModuleSize: Integer);
```

C++Builder

```cpp
bool __fastcall IsValid();
void __fastcall SaveToPNG(TStream * aStream, int aModuleSize);
void __fastcall SaveToSVG(TStream * aStream, int aModuleSize);
```

