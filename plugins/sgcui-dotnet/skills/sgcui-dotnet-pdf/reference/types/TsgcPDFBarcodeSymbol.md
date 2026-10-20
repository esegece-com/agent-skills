# TsgcPDFBarcodeSymbol

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `int BarHeight { get; set; }` | `int` |
| `TsgcPDFDataMatrixShape DataMatrixShape { get; set; }` | [TsgcPDFDataMatrixShape](TsgcPDFDataMatrixShape.md) |
| `string LastError { get; }` | `string` |
| `int ModuleHeight { get; }` | `int` |
| `int ModuleWidth { get; }` | `int` |
| `TNotifyEvent OnChange { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `int PDF417Columns { get; set; }` | `int` |
| `int PDF417RowHeight { get; set; }` | `int` |
| `int PDF417SecurityLevel { get; set; }` | `int` |
| `TsgcPDFQRErrorLevel QRErrorLevel { get; set; }` | [TsgcPDFQRErrorLevel](TsgcPDFQRErrorLevel.md) |
| `TsgcPDFQRMode QRMode { get; set; }` | [TsgcPDFQRMode](TsgcPDFQRMode.md) |
| `int QRVersion { get; set; }` | `int` |
| `int QuietZone { get; set; }` | `int` |
| `TsgcPDFBarcodeRotation Rotation { get; set; }` | [TsgcPDFBarcodeRotation](TsgcPDFBarcodeRotation.md) |
| `bool ShowText { get; set; }` | `bool` |
| `TsgcPDFBarcodeType Symbology { get; set; }` | [TsgcPDFBarcodeType](TsgcPDFBarcodeType.md) |
| `string Text { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void DrawToPDF(object APage, double AX, double AY, double AWidth, double AHeight, uint AFore, uint ABack)` | `void` |
| `void DrawToPDF(object APage, double AX, double AY, double AWidth, double AHeight, uint AFore, uint ABack, TsgcPDFStandardFont AFont)` | `void` |
| `bool Encode()` | `bool` |
| `int FitModuleSize(int AWidth, int AHeight)` | `int` |
| `void LayoutAxes(TsgcPDFBarcodeFit AFit, int AModuleSize, int ALeft, int ATop, int AWidth, int AHeight, out TsgcPDFBarcodeAxis AX, out TsgcPDFBarcodeAxis AY)` | `void` |
| `bool ModuleAt(int ACol, int ARow)` | `bool` |
| `TsgcPDFBarcodeRun[] Runs()` | [TsgcPDFBarcodeRun[]](TsgcPDFBarcodeRun.md) |
| `void SaveToPNG(Stream AStream, int AModuleSize, uint AFore, uint ABack, string AFontName)` | `void` |
| `void SaveToPNG(string AFileName, int AModuleSize, uint AFore, uint ABack, string AFontName)` | `void` |
| `void SaveToSVG(Stream AStream, int AModuleSize, uint AFore, uint ABack, string AFontName)` | `void` |
| `void SaveToSVG(string AFileName, int AModuleSize, uint AFore, uint ABack, string AFontName)` | `void` |
| `bool TextBounds(out int ACol, out int ARow, out int ACols, out int ARows)` | `bool` |

