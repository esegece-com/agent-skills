# TsgcPDFBarcodeControl

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.WinForms
host: WinForms
delphi: TsgcPDFBarcodeControl, TsgcPDFBarcodeFMX (unit sgcPDF_Barcode_VCL)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `Color BackColor { get; set; }` | `Color` |
| `Color BarColor { get; set; }` | `Color` |
| `int BarHeight { get; set; }` | `int` |
| `TsgcPDFDataMatrixShape DataMatrixShape { get; set; }` | [TsgcPDFDataMatrixShape](../types/TsgcPDFDataMatrixShape.md) |
| `TsgcPDFBarcodeFit Fit { get; set; }` | [TsgcPDFBarcodeFit](../types/TsgcPDFBarcodeFit.md) |
| `int ModuleSize { get; set; }` | `int` |
| `TsgcPDFBarcodeErrorEvent OnError { get; set; }` | [TsgcPDFBarcodeErrorEvent](../types/TsgcPDFBarcodeErrorEvent.md) |
| `int PDF417Columns { get; set; }` | `int` |
| `int PDF417RowHeight { get; set; }` | `int` |
| `int PDF417SecurityLevel { get; set; }` | `int` |
| `TsgcPDFQRErrorLevel QRErrorLevel { get; set; }` | [TsgcPDFQRErrorLevel](../types/TsgcPDFQRErrorLevel.md) |
| `TsgcPDFQRMode QRMode { get; set; }` | [TsgcPDFQRMode](../types/TsgcPDFQRMode.md) |
| `int QRVersion { get; set; }` | `int` |
| `int QuietZone { get; set; }` | `int` |
| `TsgcPDFBarcodeRotation Rotation { get; set; }` | [TsgcPDFBarcodeRotation](../types/TsgcPDFBarcodeRotation.md) |
| `bool ShowText { get; set; }` | `bool` |
| `TsgcPDFBarcodeSymbol Symbol { get; }` | [TsgcPDFBarcodeSymbol](../types/TsgcPDFBarcodeSymbol.md) |
| `TsgcPDFBarcodeType Symbology { get; set; }` | [TsgcPDFBarcodeType](../types/TsgcPDFBarcodeType.md) |
| `string Text { get; set; }` | `string` |
| `bool Transparent { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `bool IsValid()` | `bool` |
| `void PaintTo(Graphics AGraphics, Rectangle ARect)` | `void` |
| `void SaveToPNG(Stream AStream, int AModuleSize)` | `void` |
| `void SaveToPNG(string AFileName, int AModuleSize)` | `void` |
| `void SaveToSVG(Stream AStream, int AModuleSize)` | `void` |
| `void SaveToSVG(string AFileName, int AModuleSize)` | `void` |

