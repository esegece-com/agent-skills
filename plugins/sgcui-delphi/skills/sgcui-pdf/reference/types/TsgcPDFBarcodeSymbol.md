# TsgcPDFBarcodeSymbol

kind: class
unit: sgcPDF_Barcode_Symbol

## Properties

| Delphi | Type |
| --- | --- |
| `LastError: string (read-only)` | `string` |
| `ModuleWidth: Integer (read-only)` | `Integer` |
| `ModuleHeight: Integer (read-only)` | `Integer` |
| `Symbology: TsgcPDFBarcodeType` | [TsgcPDFBarcodeType](./TsgcPDFBarcodeType.md) |
| `Text: string` | `string` |
| `QuietZone: Integer` | `Integer` |
| `BarHeight: Integer` | `Integer` |
| `ShowText: Boolean` | `Boolean` |
| `Rotation: TsgcPDFBarcodeRotation` | [TsgcPDFBarcodeRotation](./TsgcPDFBarcodeRotation.md) |
| `QRErrorLevel: TsgcPDFQRErrorLevel` | [TsgcPDFQRErrorLevel](./TsgcPDFQRErrorLevel.md) |
| `QRMode: TsgcPDFQRMode` | [TsgcPDFQRMode](./TsgcPDFQRMode.md) |
| `QRVersion: Integer` | `Integer` |
| `DataMatrixShape: TsgcPDFDataMatrixShape` | [TsgcPDFDataMatrixShape](./TsgcPDFDataMatrixShape.md) |
| `PDF417SecurityLevel: Integer` | `Integer` |
| `PDF417Columns: Integer` | `Integer` |
| `PDF417RowHeight: Integer` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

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

