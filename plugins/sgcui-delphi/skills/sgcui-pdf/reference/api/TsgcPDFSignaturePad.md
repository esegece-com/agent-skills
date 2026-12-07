# TsgcPDFSignaturePad

unit: sgcPDF_SignaturePad_VCL

Add `sgcPDF_SignaturePad_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

```pascal
procedure TMainForm.CreatePad;
begin
  FPad := TsgcPDFSignaturePad.Create(Self);
  FPad.Parent := Self;
  FPad.SetBounds(16, 16, 400, 150);
  FPad.PenColor := clNavy;
  FPad.PenWidth := 3;
  FPad.GuideText := 'Sign here';
  FPad.OnChange := OnPadChange;
end;

procedure TMainForm.OnPadChange(Sender: TObject);
begin
  // OnChange fires for every stroke, undo, redo, clear and load
  btnSign.Enabled := not FPad.IsEmpty;
end;

procedure TMainForm.SaveSignature(const aFileName: string);
begin
  if not FPad.IsEmpty then
  begin
    // PNG cropped to the ink, 2 image pixels per pad pixel, transparent
    FPad.SaveToPNG(ChangeFileExt(aFileName, '.png'), 2);
    // SVG with the viewBox of the whole pad
    FPad.SaveToSVG(ChangeFileExt(aFileName, '.svg'));
    // the strokes, to load them again later with LoadFromJSON
    FPad.SaveToJSON(ChangeFileExt(aFileName, '.json'));
  end;
end;
```

```cpp
void __fastcall TMainForm::CreatePad()
{
  FPad = new TsgcPDFSignaturePad(this);
  FPad->Parent = this;
  FPad->SetBounds(16, 16, 400, 150);
  FPad->PenColor = clNavy;
  FPad->PenWidth = 3;
  FPad->GuideText = "Sign here";
  FPad->OnChange = OnPadChange;
}

void __fastcall TMainForm::OnPadChange(TObject *Sender)
{
  // OnChange fires for every stroke, undo, redo, clear and load
  btnSign->Enabled = !FPad->IsEmpty();
}

void __fastcall TMainForm::SaveSignature(const String aFileName)
{
  if (!FPad->IsEmpty())
  {
    // PNG cropped to the ink, 2 image pixels per pad pixel, transparent
    FPad->SaveToPNG(ChangeFileExt(aFileName, ".png"), 2);
    // SVG with the viewBox of the whole pad
    FPad->SaveToSVG(ChangeFileExt(aFileName, ".svg"));
    // the strokes, to load them again later with LoadFromJSON
    FPad->SaveToJSON(ChangeFileExt(aFileName, ".json"));
  }
}
```

### Signing a PDF with the Signature

Load the certificate, set a visible signature field, call ApplyToSignature and sign. The field shows the handwritten signature in its left half and the text lines of the appearance (by default the name of the signer and the date) in the right half. When the appearance has no text lines, the signature fills the whole field. The ink is written as vector paths (InkContent), so it stays sharp at any zoom, and ImageData holds a PNG of the same ink.

```pascal
procedure TMainForm.SignWithSignature(const aInput, aOutput: string);
var
  oSigner: TsgcPDFSignatureHandler;
begin
  oSigner := TsgcPDFSignatureHandler.Create;
  try
    oSigner.LoadCertificateFromPFX('signer.pfx', 'test123');
    oSigner.Reason := 'Contract approval';
    oSigner.Location := 'Barcelona';
    // visible signature field on page 1: Left, Bottom, Right, Top
    oSigner.SetField('Signature1', 0, 50, 50, 300, 120);
    // the ink in the left half of the field, the text lines in the right half
    FPad.ApplyToSignature(oSigner);
    oSigner.SignDocument(aInput, aOutput);
  finally
    oSigner.Free;
  end;
end;
```

```cpp
void __fastcall TMainForm::SignWithSignature(const String aInput, const String aOutput)
{
  TsgcPDFSignatureHandler *oSigner = new TsgcPDFSignatureHandler();
  try
  {
    oSigner->LoadCertificateFromPFX("signer.pfx", "test123");
    oSigner->Reason = "Contract approval";
    oSigner->Location = "Barcelona";
    // visible signature field on page 1: Left, Bottom, Right, Top
    oSigner->SetField("Signature1", 0, 50, 50, 300, 120);
    // the ink in the left half of the field, the text lines in the right half
    FPad->ApplyToSignature(oSigner);
    oSigner->SignDocument(aInput, aOutput);
  }
  __finally
  {
    delete oSigner;
  }
}
```

See Digital Signatures for the appearance fields and for a signature that is loaded from JSON without a form.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcPDFSignaturePadModel (read-only)` | [TsgcPDFSignaturePadModel](../types/TsgcPDFSignaturePadModel.md) | `__property TsgcPDFSignaturePadModel * Model /* read-only */;` | The strokes and the export settings, read only. PenColor, PenWidth and the sensitivity properties of the control write to it. Model.BackgroundColor ($AARRGGBB) is the background of the exported images. |
| `PenColor: TColor` | `TColor` | `__property TColor PenColor;` | The colour of the ink. Default clBlack. The ink is always opaque. |
| `PenWidth: Double` | `Double` | `__property double PenWidth;` | The full width of the pen in pixels. Default 2.5. |
| `MinWidthRatio: Double` | `Double` | `__property double MinWidthRatio;` | The thinnest line, for light pressure and fast strokes, as a ratio of PenWidth. Default 0.5, the value is kept between 0.05 and 1. |
| `PressureSensitive: Boolean` | `Boolean` | `__property bool PressureSensitive;` | The width follows the pen pressure. Default True. Mouse input has the full pressure. |
| `VelocitySensitive: Boolean` | `Boolean` | `__property bool VelocitySensitive;` | Fast strokes draw thinner lines, like a real pen. Default True. |
| `Smoothing: Boolean` | `Boolean` | `__property bool Smoothing;` | Draws the strokes as quadratic Bezier curves through the midpoints of consecutive points. Default True. False draws straight segments between the points. |
| `BackgroundColor: TColor` | `TColor` | `__property TColor BackgroundColor;` | The colour of the pad on the screen. Default clWhite. The exported images use Model.BackgroundColor, which is transparent by default. |
| `ShowGuide: Boolean` | `Boolean` | `__property bool ShowGuide;` | Draws a base line at 75% of the height with an X mark and GuideText. Default True. The guide is not part of the exported signature. |
| `GuideText: string` | `string` | `__property UnicodeString GuideText;` | The text on the base line. Default 'Sign here', translated with the sgcPDF language strings. |
| `GuideColor: TColor` | `TColor` | `__property TColor GuideColor;` | The colour of the base line, the X mark and GuideText. Default clGray. |
| `BorderStyle: TBorderStyle` | `TBorderStyle` | `__property TBorderStyle BorderStyle;` | bsSingle (default) draws a thin frame, bsNone draws no frame. |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` | Ignores mouse, pen and keyboard input. Default False. The methods keep working, so a signature loaded with LoadFromJSON can be shown without being changed. |
| `UseUITheme: Boolean` | `Boolean` | `__property bool UseUITheme;` | True takes the background, guide and border colours from the application theme when the sgcUIPDF bridge (unit sgcUIPDF_Theme) is linked, and follows its changes. Default False. The colour properties keep their values. |
| `Align` |  | `__property Align;` | Standard VCL properties. TabStop is True by default, so the keyboard shortcuts work after the pad gets the focus. |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` | Standard VCL properties. TabStop is True by default, so the keyboard shortcuts work after the pad gets the focus. |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` | Standard VCL properties. TabStop is True by default, so the keyboard shortcuts work after the pad gets the focus. |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` | Standard VCL properties. TabStop is True by default, so the keyboard shortcuts work after the pad gets the focus. |
| `Font: TFont` | `TFont` | `__property TFont * Font;` | The font of GuideText. Its colour is GuideColor. |
| `ParentFont: Boolean` | `Boolean` | `__property bool ParentFont;` | The font of GuideText. Its colour is GuideColor. |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` | Standard VCL properties. TabStop is True by default, so the keyboard shortcuts work after the pad gets the focus. |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` | Standard VCL properties. TabStop is True by default, so the keyboard shortcuts work after the pad gets the focus. |
| `Hint: string` | `string` | `__property UnicodeString Hint;` | Standard VCL properties. TabStop is True by default, so the keyboard shortcuts work after the pad gets the focus. |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` | Standard VCL properties. TabStop is True by default, so the keyboard shortcuts work after the pad gets the focus. |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` | Standard VCL properties. TabStop is True by default, so the keyboard shortcuts work after the pad gets the focus. |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` | Standard VCL properties. TabStop is True by default, so the keyboard shortcuts work after the pad gets the focus. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` | The signature changed: a stroke ended, or Undo, Redo, Clear, LoadFromJSON or a pen property changed it. It is not called for every point while a stroke is drawn. |
| `OnStrokeBegin: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStrokeBegin;` | The user started a stroke. |
| `OnStrokeEnd: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStrokeEnd;` | The user finished a stroke. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` | Standard VCL events. |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` | Standard VCL events. |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` | Standard VCL events. |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` | Standard VCL events. |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` | Standard VCL events. |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` | Standard VCL events. |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` | Standard VCL events. |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` | Standard VCL events. |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` | Standard VCL events. |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` | Standard VCL events. |

## Methods

Delphi

```pascal
procedure Clear;
procedure Undo;
procedure Redo;
function CanUndo: Boolean;
function CanRedo: Boolean;
function IsEmpty: Boolean;
procedure SaveToPNG(aStream: TStream; aScale: Double = 1; aCropToInk: Boolean = True);
procedure SaveToPNG(const aFileName: string; aScale: Double = 1; aCropToInk: Boolean = True);
procedure SaveToSVG(aStream: TStream; aCropToInk: Boolean = False);
procedure SaveToSVG(const aFileName: string; aCropToInk: Boolean = False);
procedure SaveToJSON(aStream: TStream);
procedure SaveToJSON(const aFileName: string);
procedure LoadFromJSON(aStream: TStream);
procedure LoadFromJSON(const aFileName: string);
procedure SaveToFile(const aFileName: string);
procedure ApplyToSignature(aHandler: TsgcPDFSignatureHandler);
procedure DrawToPDF(aCanvas: TsgcPDFCanvas; aX, aY, aWidth, aHeight: Double; aKeepAspect: Boolean = True);
```

C++Builder

```cpp
void __fastcall Clear();
void __fastcall Undo();
void __fastcall Redo();
bool __fastcall CanUndo();
bool __fastcall CanRedo();
bool __fastcall IsEmpty();
void __fastcall SaveToPNG(TStream * aStream, double aScale = 1, bool aCropToInk = True);
void __fastcall SaveToPNG(const UnicodeString aFileName, double aScale = 1, bool aCropToInk = True);
void __fastcall SaveToSVG(TStream * aStream, bool aCropToInk = False);
void __fastcall SaveToSVG(const UnicodeString aFileName, bool aCropToInk = False);
void __fastcall SaveToJSON(TStream * aStream);
void __fastcall SaveToJSON(const UnicodeString aFileName);
void __fastcall LoadFromJSON(TStream * aStream);
void __fastcall LoadFromJSON(const UnicodeString aFileName);
void __fastcall SaveToFile(const UnicodeString aFileName);
void __fastcall ApplyToSignature(TsgcPDFSignatureHandler * aHandler);
void __fastcall DrawToPDF(TsgcPDFCanvas * aCanvas, double aX, double aY, double aWidth, double aHeight, bool aKeepAspect = True);
```

| Methods | Description |
| --- | --- |
| `Clear` | Removes every stroke. Clear cannot be undone. |
| `Undo` | Removes the last stroke, or draws again the last stroke removed. A new stroke drops the strokes that can be redone. |
| `Redo` | Removes the last stroke, or draws again the last stroke removed. A new stroke drops the strokes that can be redone. |
| `CanUndo` | True when Undo or Redo has something to do, to enable the buttons of a form. |
| `CanRedo` | True when Undo or Redo has something to do, to enable the buttons of a form. |
| `IsEmpty` | True when the pad has no stroke. |
| `SaveToPNG` | Saves an 8 bit RGBA PNG with aScale image pixels per pad pixel. By default the image is cropped to the ink, and it is transparent unless Model.BackgroundColor has an alpha. |
| `SaveToSVG` | Saves an SVG with one stroked path per segment and round caps. The viewBox is the whole pad, or the ink rectangle when aCropToInk is True. |
| `SaveToJSON` | Saves the pad size, the pen settings and every point of every stroke, with its pressure and time. |
| `LoadFromJSON` | Loads a signature saved with SaveToJSON. |
| `SaveToFile` | Saves by the extension of the file name: .png (scale 1, cropped to the ink), .svg or .json. Any other extension raises an exception. |
| `ApplyToSignature` | Sets the signature image and the vector ink of aHandler.Appearance, the ImageData and InkContent fields, and keeps the other fields. An empty pad clears both fields. See Signing a PDF with the Signature. |
| `DrawToPDF` | Draws the ink as filled vector paths, cropped to the ink and fitted into the rectangle of the canvas (canvas units, top left origin). aKeepAspect keeps the proportions of the signature. |

## Method details

### Clear

Removes every stroke. Clear cannot be undone.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### Undo

Removes the last stroke, or draws again the last stroke removed. A new stroke drops the strokes that can be redone.

```pascal
procedure Undo;
```

```cpp
void __fastcall Undo();
```

### Redo

Removes the last stroke, or draws again the last stroke removed. A new stroke drops the strokes that can be redone.

```pascal
procedure Redo;
```

```cpp
void __fastcall Redo();
```

### CanUndo

True when Undo or Redo has something to do, to enable the buttons of a form.

```pascal
function CanUndo: Boolean;
```

```cpp
bool __fastcall CanUndo();
```

### CanRedo

True when Undo or Redo has something to do, to enable the buttons of a form.

```pascal
function CanRedo: Boolean;
```

```cpp
bool __fastcall CanRedo();
```

### IsEmpty

True when the pad has no stroke.

```pascal
function IsEmpty: Boolean;
```

```cpp
bool __fastcall IsEmpty();
```

### SaveToPNG

Saves an 8 bit RGBA PNG with aScale image pixels per pad pixel. By default the image is cropped to the ink, and it is transparent unless Model.BackgroundColor has an alpha.

```pascal
procedure SaveToPNG(aStream: TStream; aScale: Double = 1; aCropToInk: Boolean = True);
procedure SaveToPNG(const aFileName: string; aScale: Double = 1; aCropToInk: Boolean = True);
```

```cpp
void __fastcall SaveToPNG(TStream * aStream, double aScale = 1, bool aCropToInk = True);
void __fastcall SaveToPNG(const UnicodeString aFileName, double aScale = 1, bool aCropToInk = True);
```

### SaveToSVG

Saves an SVG with one stroked path per segment and round caps. The viewBox is the whole pad, or the ink rectangle when aCropToInk is True.

```pascal
procedure SaveToSVG(aStream: TStream; aCropToInk: Boolean = False);
procedure SaveToSVG(const aFileName: string; aCropToInk: Boolean = False);
```

```cpp
void __fastcall SaveToSVG(TStream * aStream, bool aCropToInk = False);
void __fastcall SaveToSVG(const UnicodeString aFileName, bool aCropToInk = False);
```

### SaveToJSON

Saves the pad size, the pen settings and every point of every stroke, with its pressure and time.

```pascal
procedure SaveToJSON(aStream: TStream);
procedure SaveToJSON(const aFileName: string);
```

```cpp
void __fastcall SaveToJSON(TStream * aStream);
void __fastcall SaveToJSON(const UnicodeString aFileName);
```

### LoadFromJSON

Loads a signature saved with SaveToJSON.

```pascal
procedure LoadFromJSON(aStream: TStream);
procedure LoadFromJSON(const aFileName: string);
```

```cpp
void __fastcall LoadFromJSON(TStream * aStream);
void __fastcall LoadFromJSON(const UnicodeString aFileName);
```

### SaveToFile

Saves by the extension of the file name: .png (scale 1, cropped to the ink), .svg or .json. Any other extension raises an exception.

```pascal
procedure SaveToFile(const aFileName: string);
```

```cpp
void __fastcall SaveToFile(const UnicodeString aFileName);
```

### ApplyToSignature

Sets the signature image and the vector ink of aHandler.Appearance, the ImageData and InkContent fields, and keeps the other fields. An empty pad clears both fields. See Signing a PDF with the Signature.

```pascal
procedure ApplyToSignature(aHandler: TsgcPDFSignatureHandler);
```

```cpp
void __fastcall ApplyToSignature(TsgcPDFSignatureHandler * aHandler);
```

### DrawToPDF

Draws the ink as filled vector paths, cropped to the ink and fitted into the rectangle of the canvas (canvas units, top left origin). aKeepAspect keeps the proportions of the signature.

```pascal
procedure DrawToPDF(aCanvas: TsgcPDFCanvas; aX, aY, aWidth, aHeight: Double; aKeepAspect: Boolean = True);
```

```cpp
void __fastcall DrawToPDF(TsgcPDFCanvas * aCanvas, double aX, double aY, double aWidth, double aHeight, bool aKeepAspect = True);
```

