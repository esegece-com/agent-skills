# TsgcAvaloniaPDFBarcodeControl

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.Avalonia
host: Avalonia

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**TsgcAvaloniaPDFBarcodeControl** is an Avalonia barcode and QR Code control (namespace esegece.sgcPDF) in the **esegece.sgcPDF.Avalonia** NuGet package, for Windows, Linux and macOS. It is the counterpart of the Windows Forms TsgcPDFBarcodeControl and hosts the same TsgcPDFBarcodeSymbol, so the eleven symbologies, the quiet zone, the rotation, the fit modes, the QR Code, DataMatrix and PDF417 options, the PNG and SVG export and DrawToPDF are the ones described in TsgcPDFBarcodeControl. It is included in every edition of sgcPDF .NET, Community too.

The control draws the symbol as vector geometry, one rectangle per run of dark modules, laid out in device pixels, so every module starts and ends on a whole pixel at any render scaling. An invalid text never raises while rendering: the control draws a thin hatched frame and calls OnError once per change of the symbol. Avalonia does not allow a visual to be invalidated during the render pass, so OnError is posted to the UI thread and runs right after it, and the handler can update other controls.

### Differences from the WinForms Control

- Symbology, Text, QuietZone, BarHeight, ShowText, Rotation, Fit, ModuleSize, BackColor, BarColor, ForeColor, Transparent, QRErrorLevel, QRMode, QRVersion, DataMatrixShape, PDF417SecurityLevel, PDF417Columns and PDF417RowHeight are styled properties (field `XxxProperty`), so they can be bound and styled. A change made through Symbol shows in the properties too.
- Colours are Avalonia.Media.Color values. BackColor (default White) is the background, BarColor (default Black) the dark modules and ForeColor (default Black) the human-readable line.
- The text line takes FontFamily, FontStyle, FontWeight and FontStretch, inherited from the parent like a TextBlock. Its height follows the module size, as in the PDF, SVG and PNG output.
- ModuleSize is in device independent pixels and follows the render scaling. PaintTo takes an Avalonia DrawingContext and a Rect.
- TextChanged is a .NET event raised when Text changes. OnError is a TsgcPDFBarcodeErrorEvent property, as in the WinForms control. Clicks are the Avalonia pointer events, for example PointerReleased.
- The control takes no focus and clips to its bounds. A new control is 200 x 80. Set Width and Height to double.NaN to let a layout panel size it.

The methods IsValid, PaintTo, SaveToPNG and SaveToSVG (file name or stream, with the module size in pixels) and the read only Symbol are the ones of the WinForms control. SaveToPNG and SaveToSVG raise an exception with Symbol.LastError when the text is invalid, before any file is created.

### XAML

Declare `xmlns:sgc="https://www.esegece.com/sgcui"` to use the control in XAML. Enum values set as attributes need no prefix. In this window the QR Code is bound to a text box and follows it while typing:

### Example

```csharp
private TsgcAvaloniaPDFBarcodeControl FBarcode;

public void CreateBarcode()
{
  FBarcode = new TsgcAvaloniaPDFBarcodeControl();
  FBarcode.Width = 320;
  FBarcode.Height = 140;
  FBarcode.Symbology = TsgcPDFBarcodeType.bcEAN13;
  FBarcode.Text = "5901234123457";
  FBarcode.BarHeight = 60;
  FBarcode.BarColor = Colors.Navy;
  // the text line takes the face of FontFamily and the colour of ForeColor
  FBarcode.FontFamily = new FontFamily("Arial");
  FBarcode.ForeColor = Colors.Navy;
  FBarcode.OnError = OnBarcodeError;
  Content = FBarcode;
}

void OnBarcodeError(object Sender, string AError)
{
  // the control draws a hatched frame, the event tells why
  Title = AError;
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

static uint ColorToRGB(Color AColor)
{
  // DrawToPDF takes the colours as 0xRRGGBB
  return ((uint)AColor.R << 16) | ((uint)AColor.G << 8) | AColor.B;
}

public void AddBarcodeToPDF(string AFileName)
{
  using (TsgcPDFDocument oPDF = new TsgcPDFDocument())
  {
    TsgcPDFPage oPage = oPDF.AddPage(595, 842);
    // the modules, rotation, quiet zone and text line of the control,
    // fitted in a 250 x 100 points box whose bottom left corner is 50, 680
    FBarcode.Symbol.DrawToPDF(oPage, 50, 680, 250, 100, ColorToRGB(FBarcode.BarColor),
      ColorToRGB(FBarcode.BackColor), TsgcPDFStandardFont.sfHelvetica);
    oPDF.SaveToFile(AFileName);
  }
}
```

DrawToPDF takes the colours as 0xRRGGBB. An Avalonia Color has separate R, G and B bytes, so ColorToRGB packs them, and the alpha is dropped.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaPDFBarcodeControl x:Name="AvaloniaPDFBarcodeControl1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `BackColorProperty` | `Color` | `TsgcAvaloniaPDFBarcodeControl` |
| `BarColorProperty` | `Color` | `TsgcAvaloniaPDFBarcodeControl` |
| `BarHeightProperty` | `int` | `TsgcAvaloniaPDFBarcodeControl` |
| `DataMatrixShapeProperty` | `TsgcPDFDataMatrixShape` | `TsgcAvaloniaPDFBarcodeControl` |
| `FitProperty` | `TsgcPDFBarcodeFit` | `TsgcAvaloniaPDFBarcodeControl` |
| `FontFamilyProperty` | `FontFamily` | `TsgcAvaloniaPDFBarcodeControl` |
| `FontStretchProperty` | `FontStretch` | `TsgcAvaloniaPDFBarcodeControl` |
| `FontStyleProperty` | `FontStyle` | `TsgcAvaloniaPDFBarcodeControl` |
| `FontWeightProperty` | `FontWeight` | `TsgcAvaloniaPDFBarcodeControl` |
| `ForeColorProperty` | `Color` | `TsgcAvaloniaPDFBarcodeControl` |
| `ModuleSizeProperty` | `int` | `TsgcAvaloniaPDFBarcodeControl` |
| `PDF417ColumnsProperty` | `int` | `TsgcAvaloniaPDFBarcodeControl` |
| `PDF417RowHeightProperty` | `int` | `TsgcAvaloniaPDFBarcodeControl` |
| `PDF417SecurityLevelProperty` | `int` | `TsgcAvaloniaPDFBarcodeControl` |
| `QRErrorLevelProperty` | `TsgcPDFQRErrorLevel` | `TsgcAvaloniaPDFBarcodeControl` |
| `QRModeProperty` | `TsgcPDFQRMode` | `TsgcAvaloniaPDFBarcodeControl` |
| `QRVersionProperty` | `int` | `TsgcAvaloniaPDFBarcodeControl` |
| `QuietZoneProperty` | `int` | `TsgcAvaloniaPDFBarcodeControl` |
| `RotationProperty` | `TsgcPDFBarcodeRotation` | `TsgcAvaloniaPDFBarcodeControl` |
| `ShowTextProperty` | `bool` | `TsgcAvaloniaPDFBarcodeControl` |
| `SymbologyProperty` | `TsgcPDFBarcodeType` | `TsgcAvaloniaPDFBarcodeControl` |
| `TextProperty` | `string` | `TsgcAvaloniaPDFBarcodeControl` |
| `TransparentProperty` | `bool` | `TsgcAvaloniaPDFBarcodeControl` |

## Properties

| Property | Type |
| --- | --- |
| `Color BackColor { get; set; }` | `Color` |
| `Color BarColor { get; set; }` | `Color` |
| `int BarHeight { get; set; }` | `int` |
| `TsgcPDFDataMatrixShape DataMatrixShape { get; set; }` | [TsgcPDFDataMatrixShape](../types/TsgcPDFDataMatrixShape.md) |
| `TsgcPDFBarcodeFit Fit { get; set; }` | [TsgcPDFBarcodeFit](../types/TsgcPDFBarcodeFit.md) |
| `FontFamily FontFamily { get; set; }` | `FontFamily` |
| `FontStretch FontStretch { get; set; }` | `FontStretch` |
| `FontStyle FontStyle { get; set; }` | `FontStyle` |
| `FontWeight FontWeight { get; set; }` | `FontWeight` |
| `Color ForeColor { get; set; }` | `Color` |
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

## Events

| Event | Handler |
| --- | --- |
| `TextChanged` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `bool IsValid()` | `bool` |
| `void PaintTo(DrawingContext ADC, Rect ARect)` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `void SaveToPNG(Stream AStream, int AModuleSize)` | `void` |
| `void SaveToPNG(string AFileName, int AModuleSize)` | `void` |
| `void SaveToSVG(Stream AStream, int AModuleSize)` | `void` |
| `void SaveToSVG(string AFileName, int AModuleSize)` | `void` |

