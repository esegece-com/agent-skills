# TsgcAvaloniaPDFSignaturePad

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.Avalonia
host: Avalonia
delphi: TsgcPDFSignaturePadFMX (unit sgcPDF_SignaturePad_FMX)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFSignaturePadFMX** (unit sgcPDF_SignaturePad_FMX) is the FireMonkey version of TsgcPDFSignaturePad. It captures a handwritten signature with the mouse, a touch screen or a pen on Windows, macOS, iOS, Android and Linux, records the strokes in the same TsgcPDFSignaturePadModel, and paints every segment of the model as a filled outline with round caps, which the FireMonkey canvas anti-aliases. The screen shows the same geometry as the PNG, SVG and PDF output. The outlines of the finished strokes are cached, and while a stroke is drawn only the outlines of that stroke are built again.

The pad size of the model is the size of the control in logical units. FireMonkey delivers touch and pen input as mouse events and exposes no pen pressure, so every point has the full pressure and the width follows the speed of the pen only. A descendant can override the protected virtual method CurrentPressure to feed a pressure value of the platform.

It needs Delphi XE5 or newer (on older compilers the unit is empty) and is installed by the FMX packages, on the **sgcPDF** palette page.

sgcPDF .NET has no FireMonkey units, so TsgcPDFSignaturePadFMX has no .NET equivalent. Use **TsgcAvaloniaPDFSignaturePad** (package esegece.sgcPDF.Avalonia) on Windows, Linux and macOS, or the Windows Forms and WPF pads described in TsgcPDFSignaturePad.

### Keyboard

Ctrl+Z undoes, Ctrl+Y redoes, Esc cancels the stroke being drawn and Delete clears the pad. The keys do nothing when ReadOnly is True.

### Example

The pad is created in code, saved as PNG and SVG, and set as the appearance of a digital signature. TsgcPDFSignatureHandler signs with the Windows CryptoAPI on Windows. On macOS, iOS, Android and Linux it signs through OnExternalSign, see PAdES Signatures.

```csharp
// .NET has no FireMonkey units: the Avalonia TsgcAvaloniaPDFSignaturePad
// runs on Windows, Linux and macOS
private TsgcAvaloniaPDFSignaturePad FPad;

public void CreatePad(Panel AParent)
{
  FPad = new TsgcAvaloniaPDFSignaturePad();
  FPad.Width = 400;
  FPad.Height = 150;
  FPad.PenColor = Colors.Navy;
  FPad.PenWidth = 3;
  FPad.OnStrokeEnd += OnPadStrokeEnd;
  AParent.Children.Add(FPad);
}

void OnPadStrokeEnd(object Sender)
{
  btnSign.IsEnabled = !FPad.IsEmpty();
}

public void SaveSignature(string AFileName)
{
  if (!FPad.IsEmpty())
  {
    // PNG cropped to the ink, 3 image pixels per logical unit, transparent
    FPad.SaveToPNG(Path.ChangeExtension(AFileName, ".png"), 3);
    FPad.SaveToSVG(Path.ChangeExtension(AFileName, ".svg"));
  }
}

public void SignWithSignature(string AInput, string AOutput)
{
  using (TsgcPDFSignatureHandler oSigner = new TsgcPDFSignatureHandler())
  {
    oSigner.LoadCertificateFromPFX("signer.pfx", "test123");
    oSigner.Reason = "Delivery received";
    // visible signature field on page 1: Left, Bottom, Right, Top
    oSigner.SetField("Signature1", 0, 50, 50, 300, 120);
    FPad.ApplyToSignature(oSigner);
    oSigner.SignDocument(AInput, AOutput);
  }
}
```

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaPDFSignaturePad x:Name="AvaloniaPDFSignaturePad1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `BackgroundColorProperty` | `Color` | `TsgcAvaloniaPDFSignaturePad` |
| `GuideColorProperty` | `Color` | `TsgcAvaloniaPDFSignaturePad` |
| `GuideTextProperty` | `string` | `TsgcAvaloniaPDFSignaturePad` |
| `MinWidthRatioProperty` | `double` | `TsgcAvaloniaPDFSignaturePad` |
| `PenColorProperty` | `Color` | `TsgcAvaloniaPDFSignaturePad` |
| `PenWidthProperty` | `double` | `TsgcAvaloniaPDFSignaturePad` |
| `PressureSensitiveProperty` | `bool` | `TsgcAvaloniaPDFSignaturePad` |
| `ReadOnlyProperty` | `bool` | `TsgcAvaloniaPDFSignaturePad` |
| `ShowGuideProperty` | `bool` | `TsgcAvaloniaPDFSignaturePad` |
| `SmoothingProperty` | `bool` | `TsgcAvaloniaPDFSignaturePad` |
| `UseUIThemeProperty` | `bool` | `TsgcAvaloniaPDFSignaturePad` |
| `VelocitySensitiveProperty` | `bool` | `TsgcAvaloniaPDFSignaturePad` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `Color BackgroundColor { get; set; }` | `Color` | The colour of the pad on the screen. Default TAlphaColorRec.White. The exported images use Model.BackgroundColor, which is transparent by default. |
| `Color GuideColor { get; set; }` | `Color` | The colour of the base line, the X mark and GuideText. Default TAlphaColorRec.Gray. |
| `string GuideText { get; set; }` | `string` | The text on the base line. Default 'Sign here', translated with the sgcPDF language strings. |
| `double MinWidthRatio { get; set; }` | `double` | The thinnest line, for fast strokes, as a ratio of PenWidth. Default 0.5, the value is kept between 0.05 and 1. |
| `TsgcPDFSignaturePadModel Model { get; }` | [TsgcPDFSignaturePadModel](../types/TsgcPDFSignaturePadModel.md) | The strokes and the export settings, read only. PenColor, PenWidth and the sensitivity properties of the control write to it. Model.BackgroundColor ($AARRGGBB) is the background of the exported images. |
| `Color PenColor { get; set; }` | `Color` | The colour of the ink. Default TAlphaColorRec.Black. The ink is always opaque. |
| `double PenWidth { get; set; }` | `double` | The full width of the pen in logical units. Default 2.5. |
| `bool PressureSensitive { get; set; }` | `bool` | The width follows the pressure that CurrentPressure returns. Default True. |
| `bool ReadOnly { get; set; }` | `bool` | Ignores mouse, touch, pen and keyboard input. Default False. The methods keep working. |
| `bool ShowGuide { get; set; }` | `bool` | Draws a base line at 75% of the height with an X mark and GuideText. Default True. |
| `bool Smoothing { get; set; }` | `bool` | Draws the strokes as quadratic Bezier curves through the midpoints of consecutive points. Default True. |
| `bool UseUITheme { get; set; }` | `bool` | True takes the background, guide and border colours from the application theme when the sgcUIPDF bridge (unit sgcUIPDF_Theme) is linked, and follows its changes. Default False. |
| `bool VelocitySensitive { get; set; }` | `bool` | Fast strokes draw thinner lines. Default True. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnChange` | [TNotifyEvent](../types/TNotifyEvent.md) | The signature changed: a stroke ended, or Undo, Redo, Clear, LoadFromJSON or a pen property changed it. |
| `OnStrokeBegin` | [TNotifyEvent](../types/TNotifyEvent.md) | The user started or finished a stroke. |
| `OnStrokeEnd` | [TNotifyEvent](../types/TNotifyEvent.md) | The user started or finished a stroke. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ApplyToSignature(TsgcPDFSignatureHandler AHandler)` | `void` | Sets the signature image and the vector ink of aHandler.Appearance, the ImageData and InkContent fields, and keeps the other fields. An empty pad clears both fields. See Signing a PDF with the Signature. |
| `bool CanRedo()` | `bool` | True when Undo or Redo has something to do, to enable the buttons of a form. |
| `bool CanUndo()` | `bool` | True when Undo or Redo has something to do, to enable the buttons of a form. |
| `void Clear()` | `void` | Removes every stroke. Clear cannot be undone. |
| `void DrawToPDF(TsgcPDFCanvas ACanvas, double AX, double AY, double AWidth, double AHeight, bool AKeepAspect)` | `void` | Draws the ink as filled vector paths, cropped to the ink and fitted into the rectangle of the canvas (canvas units, top left origin). aKeepAspect keeps the proportions of the signature. |
| `bool IsEmpty()` | `bool` | True when the pad has no stroke. |
| `void LoadFromJSON(Stream AStream)` | `void` | Loads a signature saved with SaveToJSON. |
| `void LoadFromJSON(string AFileName)` | `void` | Loads a signature saved with SaveToJSON. |
| `void Redo()` | `void` | Removes the last stroke, or draws again the last stroke removed. A new stroke drops the strokes that can be redone. |
| `void Render(DrawingContext context)` | `void` | |
| `void SaveToFile(string AFileName)` | `void` | Saves by the extension of the file name: .png (scale 1, cropped to the ink), .svg or .json. Any other extension raises an exception. |
| `void SaveToJSON(Stream AStream)` | `void` | Saves the pad size, the pen settings and every point of every stroke, with its pressure and time. |
| `void SaveToJSON(string AFileName)` | `void` | Saves the pad size, the pen settings and every point of every stroke, with its pressure and time. |
| `void SaveToPNG(Stream AStream, double AScale, bool ACropToInk)` | `void` | Saves an 8 bit RGBA PNG with aScale image pixels per pad pixel. By default the image is cropped to the ink, and it is transparent unless Model.BackgroundColor has an alpha. |
| `void SaveToPNG(string AFileName, double AScale, bool ACropToInk)` | `void` | Saves an 8 bit RGBA PNG with aScale image pixels per pad pixel. By default the image is cropped to the ink, and it is transparent unless Model.BackgroundColor has an alpha. |
| `void SaveToSVG(Stream AStream, bool ACropToInk)` | `void` | Saves an SVG with one stroked path per segment and round caps. The viewBox is the whole pad, or the ink rectangle when aCropToInk is True. |
| `void SaveToSVG(string AFileName, bool ACropToInk)` | `void` | Saves an SVG with one stroked path per segment and round caps. The viewBox is the whole pad, or the ink rectangle when aCropToInk is True. |
| `void Undo()` | `void` | Removes the last stroke, or draws again the last stroke removed. A new stroke drops the strokes that can be redone. |

