# TsgcPDFSignaturePad

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.WinForms
host: WinForms
delphi: TsgcPDFSignaturePad (unit sgcPDF_SignaturePad_VCL)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFSignaturePad** (unit sgcPDF_SignaturePad_VCL) is a VCL control that captures a handwritten signature with the mouse, a touch screen or a pen. It records the strokes in a **TsgcPDFSignaturePadModel** (unit sgcPDF_SignaturePad) and paints them with the anti-aliased rasterizer of the model, so the ink on the screen has the same geometry as the PNG, SVG and PDF output. The width of the line follows the pen pressure and the speed of the pen, and the strokes are smoothed into quadratic Bezier curves.

The signature can be saved as PNG, SVG or JSON, drawn on a PDF page as vector paths, or set as the appearance of a digital signature with **ApplyToSignature**, so the visible signature field of the signed PDF shows the handwritten signature next to the name and the date. On Windows 8 and later the pen pressure is read from the pointer messages of Windows. That API is loaded at run time, so the control works from Delphi 7. It is installed by the VCL packages, on the **sgcPDF** palette page.

### Platforms

| Platform | Class | Unit or package |
| --- | --- | --- |
| VCL (Delphi 7 and newer, C++Builder) | TsgcPDFSignaturePad | sgcPDF_SignaturePad_VCL |
| FireMonkey (Delphi XE5 and newer, C++Builder) | TsgcPDFSignaturePadFMX | sgcPDF_SignaturePad_FMX |
| Windows Forms | TsgcPDFSignaturePad | esegece.sgcPDF.WinForms |
| WPF | TsgcWpfPDFSignaturePad | esegece.sgcPDF.Wpf |
| Avalonia (Windows, Linux, macOS) | TsgcAvaloniaPDFSignaturePad | esegece.sgcPDF.Avalonia |

Every control writes its strokes into the same framework neutral TsgcPDFSignaturePadModel, which also needs no user interface: it can load a signature from JSON and write the PNG, SVG, PDF and signature appearance output on a server.

In .NET the model is in the **esegece.sgcPDF** package, and the controls have the same properties, methods and events, with these differences. The Windows Forms **TsgcPDFSignaturePad** derives from System.Windows.Forms.Control, its colours are System.Drawing.Color values, BorderStyle is a System.Windows.Forms.BorderStyle (FixedSingle by default), OnChange, OnStrokeBegin and OnStrokeEnd are TNotifyEvent properties that you assign, and CanUndo, CanRedo and IsEmpty are methods. The WPF **TsgcWpfPDFSignaturePad** has dependency properties with System.Windows.Media.Color values, reads the pen pressure from the stylus points, draws its border with BorderBrush and BorderThickness (1 by default) and GuideText with the font properties of the control, raises OnChange, OnStrokeBegin and OnStrokeEnd as C# events, and has CanUndo, CanRedo and IsEmpty as read only properties. The Avalonia **TsgcAvaloniaPDFSignaturePad** has styled properties with Avalonia.Media.Color values, reads the pressure from the pointer properties, raises C# events, has no border property, and also redoes with Ctrl+Shift+Z. In the model CanUndo, CanRedo and IsEmpty are properties, and ApplyToAppearance takes the appearance by ref.

### Keyboard

| Key | Action |
| --- | --- |
| Ctrl+Z | Undo. |
| Ctrl+Y | Redo. |
| Esc | Cancels the stroke being drawn. |
| Delete | Clears the pad. |

The keys do nothing when ReadOnly is True.

### TsgcPDFSignaturePadModel

The model holds the strokes, as lists of points in pad pixels (Y grows downwards) with a pressure from 0 to 1 and a time in milliseconds. Besides the methods of the control, it has BeginStroke, AddPoint, EndStroke and CancelStroke to feed points from any source, Bounds (the ink rectangle), StrokeCount and Strokes[], GetSegments (the Bezier segments that every renderer draws), RenderToRGBA, AsSVG, AsJSON, LoadFromJSONText, AsPDFContent (the content stream operators of the vector ink) and ApplyToAppearance, which fills a TsgcPDFSignatureAppearance record. Width and Height are the pad size in pixels (400 x 150 by default), and the control sets them to its own size.

### Example

```csharp
private TsgcPDFSignaturePad FPad;

public void CreatePad()
{
  FPad = new TsgcPDFSignaturePad();
  FPad.Parent = this;
  FPad.SetBounds(16, 16, 400, 150);
  FPad.PenColor = Color.Navy;
  FPad.PenWidth = 3;
  FPad.GuideText = "Sign here";
  FPad.OnChange = OnPadChange;
}

void OnPadChange(object Sender)
{
  // OnChange fires for every stroke, undo, redo, clear and load
  btnSign.Enabled = !FPad.IsEmpty();
}

public void SaveSignature(string AFileName)
{
  if (!FPad.IsEmpty())
  {
    // PNG cropped to the ink, 2 image pixels per pad pixel, transparent
    FPad.SaveToPNG(Path.ChangeExtension(AFileName, ".png"), 2);
    // SVG with the viewBox of the whole pad
    FPad.SaveToSVG(Path.ChangeExtension(AFileName, ".svg"));
    // the strokes, to load them again later with LoadFromJSON
    FPad.SaveToJSON(Path.ChangeExtension(AFileName, ".json"));
  }
}
```

### Signing a PDF with the Signature

Load the certificate, set a visible signature field, call ApplyToSignature and sign. The field shows the handwritten signature in its left half and the text lines of the appearance (by default the name of the signer and the date) in the right half. When the appearance has no text lines, the signature fills the whole field. The ink is written as vector paths (InkContent), so it stays sharp at any zoom, and ImageData holds a PNG of the same ink.

```csharp
public void SignWithSignature(string AInput, string AOutput)
{
  using (TsgcPDFSignatureHandler oSigner = new TsgcPDFSignatureHandler())
  {
    oSigner.LoadCertificateFromPFX("signer.pfx", "test123");
    oSigner.Reason = "Contract approval";
    oSigner.Location = "Barcelona";
    // visible signature field on page 1: Left, Bottom, Right, Top
    oSigner.SetField("Signature1", 0, 50, 50, 300, 120);
    // the ink in the left half of the field, the text lines in the right half
    FPad.ApplyToSignature(oSigner);
    oSigner.SignDocument(AInput, AOutput);
  }
}
```

See Digital Signatures for the appearance fields and for a signature that is loaded from JSON without a form.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `Color BackgroundColor { get; set; }` | `Color` | The colour of the pad on the screen. Default clWhite. The exported images use Model.BackgroundColor, which is transparent by default. |
| `BorderStyle BorderStyle { get; set; }` | `BorderStyle` | bsSingle (default) draws a thin frame, bsNone draws no frame. |
| `Color GuideColor { get; set; }` | `Color` | The colour of the base line, the X mark and GuideText. Default clGray. |
| `string GuideText { get; set; }` | `string` | The text on the base line. Default 'Sign here', translated with the sgcPDF language strings. |
| `double MinWidthRatio { get; set; }` | `double` | The thinnest line, for light pressure and fast strokes, as a ratio of PenWidth. Default 0.5, the value is kept between 0.05 and 1. |
| `TsgcPDFSignaturePadModel Model { get; }` | [TsgcPDFSignaturePadModel](../types/TsgcPDFSignaturePadModel.md) | The strokes and the export settings, read only. PenColor, PenWidth and the sensitivity properties of the control write to it. Model.BackgroundColor ($AARRGGBB) is the background of the exported images. |
| `TNotifyEvent OnChange { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) | The signature changed: a stroke ended, or Undo, Redo, Clear, LoadFromJSON or a pen property changed it. It is not called for every point while a stroke is drawn. |
| `TNotifyEvent OnStrokeBegin { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) | The user started a stroke. |
| `TNotifyEvent OnStrokeEnd { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) | The user finished a stroke. |
| `Color PenColor { get; set; }` | `Color` | The colour of the ink. Default clBlack. The ink is always opaque. |
| `double PenWidth { get; set; }` | `double` | The full width of the pen in pixels. Default 2.5. |
| `bool PressureSensitive { get; set; }` | `bool` | The width follows the pen pressure. Default True. Mouse input has the full pressure. |
| `bool ReadOnly { get; set; }` | `bool` | Ignores mouse, pen and keyboard input. Default False. The methods keep working, so a signature loaded with LoadFromJSON can be shown without being changed. |
| `bool ShowGuide { get; set; }` | `bool` | Draws a base line at 75% of the height with an X mark and GuideText. Default True. The guide is not part of the exported signature. |
| `bool Smoothing { get; set; }` | `bool` | Draws the strokes as quadratic Bezier curves through the midpoints of consecutive points. Default True. False draws straight segments between the points. |
| `bool UseUITheme { get; set; }` | `bool` | True takes the background, guide and border colours from the application theme when the sgcUIPDF bridge (unit sgcUIPDF_Theme) is linked, and follows its changes. Default False. The colour properties keep their values. |
| `bool VelocitySensitive { get; set; }` | `bool` | Fast strokes draw thinner lines, like a real pen. Default True. |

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
| `void SaveToFile(string AFileName)` | `void` | Saves by the extension of the file name: .png (scale 1, cropped to the ink), .svg or .json. Any other extension raises an exception. |
| `void SaveToJSON(Stream AStream)` | `void` | Saves the pad size, the pen settings and every point of every stroke, with its pressure and time. |
| `void SaveToJSON(string AFileName)` | `void` | Saves the pad size, the pen settings and every point of every stroke, with its pressure and time. |
| `void SaveToPNG(Stream AStream, double AScale, bool ACropToInk)` | `void` | Saves an 8 bit RGBA PNG with aScale image pixels per pad pixel. By default the image is cropped to the ink, and it is transparent unless Model.BackgroundColor has an alpha. |
| `void SaveToPNG(string AFileName, double AScale, bool ACropToInk)` | `void` | Saves an 8 bit RGBA PNG with aScale image pixels per pad pixel. By default the image is cropped to the ink, and it is transparent unless Model.BackgroundColor has an alpha. |
| `void SaveToSVG(Stream AStream, bool ACropToInk)` | `void` | Saves an SVG with one stroked path per segment and round caps. The viewBox is the whole pad, or the ink rectangle when aCropToInk is True. |
| `void SaveToSVG(string AFileName, bool ACropToInk)` | `void` | Saves an SVG with one stroked path per segment and round caps. The viewBox is the whole pad, or the ink rectangle when aCropToInk is True. |
| `void Undo()` | `void` | Removes the last stroke, or draws again the last stroke removed. A new stroke drops the strokes that can be redone. |

