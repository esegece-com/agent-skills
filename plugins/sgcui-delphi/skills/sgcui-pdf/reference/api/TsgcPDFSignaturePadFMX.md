# TsgcPDFSignaturePadFMX

unit: sgcPDF_SignaturePad_FMX

Add `sgcPDF_SignaturePad_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFSignaturePadFMX** (unit sgcPDF_SignaturePad_FMX) is the FireMonkey version of TsgcPDFSignaturePad. It captures a handwritten signature with the mouse, a touch screen or a pen on Windows, macOS, iOS, Android and Linux, records the strokes in the same TsgcPDFSignaturePadModel, and paints every segment of the model as a filled outline with round caps, which the FireMonkey canvas anti-aliases. The screen shows the same geometry as the PNG, SVG and PDF output. The outlines of the finished strokes are cached, and while a stroke is drawn only the outlines of that stroke are built again.

The pad size of the model is the size of the control in logical units. FireMonkey delivers touch and pen input as mouse events and exposes no pen pressure, so every point has the full pressure and the width follows the speed of the pen only. A descendant can override the protected virtual method CurrentPressure to feed a pressure value of the platform.

It needs Delphi XE5 or newer (on older compilers the unit is empty) and is installed by the FMX packages, on the **sgcPDF** palette page.

### Keyboard

Ctrl+Z undoes, Ctrl+Y redoes, Esc cancels the stroke being drawn and Delete clears the pad. The keys do nothing when ReadOnly is True.

### Example

The pad is created in code, saved as PNG and SVG, and set as the appearance of a digital signature. TsgcPDFSignatureHandler signs with the Windows CryptoAPI on Windows. On macOS, iOS, Android and Linux it signs through OnExternalSign, see PAdES Signatures.

```pascal
procedure TMainForm.CreatePad;
begin
  FPad := TsgcPDFSignaturePadFMX.Create(Self);
  FPad.Parent := Self;
  FPad.SetBounds(16, 16, 400, 150);
  FPad.PenColor := TAlphaColorRec.Navy;
  FPad.PenWidth := 3;
  FPad.TextSettings.Font.Size := 14;
  FPad.OnStrokeEnd := OnPadStrokeEnd;
end;

procedure TMainForm.OnPadStrokeEnd(Sender: TObject);
begin
  btnSign.Enabled := not FPad.IsEmpty;
end;

procedure TMainForm.SaveSignature(const aFileName: string);
begin
  if not FPad.IsEmpty then
  begin
    // PNG cropped to the ink, 3 image pixels per logical unit, transparent
    FPad.SaveToPNG(ChangeFileExt(aFileName, '.png'), 3);
    FPad.SaveToSVG(ChangeFileExt(aFileName, '.svg'));
  end;
end;

procedure TMainForm.SignWithSignature(const aInput, aOutput: string);
var
  oSigner: TsgcPDFSignatureHandler;
begin
  oSigner := TsgcPDFSignatureHandler.Create;
  try
    oSigner.LoadCertificateFromPFX('signer.pfx', 'test123');
    oSigner.Reason := 'Delivery received';
    // visible signature field on page 1: Left, Bottom, Right, Top
    oSigner.SetField('Signature1', 0, 50, 50, 300, 120);
    FPad.ApplyToSignature(oSigner);
    oSigner.SignDocument(aInput, aOutput);
  finally
    oSigner.Free;
  end;
end;
```

```cpp
void __fastcall TMainForm::CreatePad()
{
  FPad = new TsgcPDFSignaturePadFMX(this);
  FPad->Parent = this;
  FPad->SetBounds(16, 16, 400, 150);
  FPad->PenColor = TAlphaColorRec::Navy;
  FPad->PenWidth = 3;
  FPad->TextSettings->Font->Size = 14;
  FPad->OnStrokeEnd = OnPadStrokeEnd;
}

void __fastcall TMainForm::OnPadStrokeEnd(TObject *Sender)
{
  btnSign->Enabled = !FPad->IsEmpty();
}

void __fastcall TMainForm::SaveSignature(const String aFileName)
{
  if (!FPad->IsEmpty())
  {
    // PNG cropped to the ink, 3 image pixels per logical unit, transparent
    FPad->SaveToPNG(ChangeFileExt(aFileName, ".png"), 3);
    FPad->SaveToSVG(ChangeFileExt(aFileName, ".svg"));
  }
}

void __fastcall TMainForm::SignWithSignature(const String aInput, const String aOutput)
{
  TsgcPDFSignatureHandler *oSigner = new TsgcPDFSignatureHandler();
  try
  {
    oSigner->LoadCertificateFromPFX("signer.pfx", "test123");
    oSigner->Reason = "Delivery received";
    // visible signature field on page 1: Left, Bottom, Right, Top
    oSigner->SetField("Signature1", 0, 50, 50, 300, 120);
    FPad->ApplyToSignature(oSigner);
    oSigner->SignDocument(aInput, aOutput);
  }
  __finally
  {
    delete oSigner;
  }
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcPDFSignaturePadModel (read-only)` | [TsgcPDFSignaturePadModel](../types/TsgcPDFSignaturePadModel.md) | `__property TsgcPDFSignaturePadModel * Model /* read-only */;` | The strokes and the export settings, read only. PenColor, PenWidth and the sensitivity properties of the control write to it. Model.BackgroundColor ($AARRGGBB) is the background of the exported images. |
| `PenColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor PenColor;` | The colour of the ink. Default TAlphaColorRec.Black. The ink is always opaque. |
| `PenWidth: Double` | `Double` | `__property double PenWidth;` | The full width of the pen in logical units. Default 2.5. |
| `MinWidthRatio: Double` | `Double` | `__property double MinWidthRatio;` | The thinnest line, for fast strokes, as a ratio of PenWidth. Default 0.5, the value is kept between 0.05 and 1. |
| `PressureSensitive: Boolean` | `Boolean` | `__property bool PressureSensitive;` | The width follows the pressure that CurrentPressure returns. Default True. |
| `VelocitySensitive: Boolean` | `Boolean` | `__property bool VelocitySensitive;` | Fast strokes draw thinner lines. Default True. |
| `Smoothing: Boolean` | `Boolean` | `__property bool Smoothing;` | Draws the strokes as quadratic Bezier curves through the midpoints of consecutive points. Default True. |
| `BackgroundColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor BackgroundColor;` | The colour of the pad on the screen. Default TAlphaColorRec.White. The exported images use Model.BackgroundColor, which is transparent by default. |
| `ShowGuide: Boolean` | `Boolean` | `__property bool ShowGuide;` | Draws a base line at 75% of the height with an X mark and GuideText. Default True. |
| `GuideText: string` | `string` | `__property UnicodeString GuideText;` | The text on the base line. Default 'Sign here', translated with the sgcPDF language strings. |
| `GuideColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor GuideColor;` | The colour of the base line, the X mark and GuideText. Default TAlphaColorRec.Gray. |
| `BorderStyle: TsgcPDFSignatureBorderStyleFMX` | [TsgcPDFSignatureBorderStyleFMX](../types/TsgcPDFSignatureBorderStyleFMX.md) | `__property TsgcPDFSignatureBorderStyleFMX BorderStyle;` | sbsSingle (default) draws a thin frame, sbsNone draws no frame. |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` | Ignores mouse, touch, pen and keyboard input. Default False. The methods keep working. |
| `UseUITheme: Boolean` | `Boolean` | `__property bool UseUITheme;` | True takes the background, guide and border colours from the application theme when the sgcUIPDF bridge (unit sgcUIPDF_Theme) is linked, and follows its changes. Default False. |
| `TextSettings: TsgcPDFSignatureTextSettingsFMX` | [TsgcPDFSignatureTextSettingsFMX](../types/TsgcPDFSignatureTextSettingsFMX.md) | `__property TsgcPDFSignatureTextSettingsFMX * TextSettings;` | The family, size and style of GuideText (TextSettings.Font). Its colour is GuideColor. |
| `Align` |  | `__property Align;` | Standard FireMonkey properties. |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` | Standard FireMonkey properties. |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` | Standard FireMonkey properties. |
| `Height` |  | `__property Height;` | Standard FireMonkey properties. |
| `Margins` |  | `__property Margins;` | Standard FireMonkey properties. |
| `Position` |  | `__property Position;` | Standard FireMonkey properties. |
| `Size` |  | `__property Size;` | Standard FireMonkey properties. |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` | Standard FireMonkey properties. |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` | Standard FireMonkey properties. |
| `Width` |  | `__property Width;` | Standard FireMonkey properties. |
| `Hint: string` | `string` | `__property UnicodeString Hint;` | Standard FireMonkey properties. |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` | Standard FireMonkey properties. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` | The signature changed: a stroke ended, or Undo, Redo, Clear, LoadFromJSON or a pen property changed it. |
| `OnStrokeBegin: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStrokeBegin;` | The user started or finished a stroke. |
| `OnStrokeEnd: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStrokeEnd;` | The user started or finished a stroke. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` | Standard FireMonkey events. |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` | Standard FireMonkey events. |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` | Standard FireMonkey events. |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` | Standard FireMonkey events. |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` | Standard FireMonkey events. |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` | Standard FireMonkey events. |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` | Standard FireMonkey events. |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` | Standard FireMonkey events. |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` | Standard FireMonkey events. |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` | Standard FireMonkey events. |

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
class procedure BuildSegmentPath(const aSegment: TsgcPDFSignatureSegment; aPath: TPathData);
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
static void __fastcall BuildSegmentPath(const TsgcPDFSignatureSegment &aSegment, TPathData * aPath);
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
| `BuildSegmentPath` | Builds the filled outline of a segment of the model (in pad units) into aPath: the two offset sides joined by round caps, or a circle for a dot. Use it to paint a signature on any FireMonkey canvas. |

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

### BuildSegmentPath

Builds the filled outline of a segment of the model (in pad units) into aPath: the two offset sides joined by round caps, or a circle for a dot. Use it to paint a signature on any FireMonkey canvas.

```pascal
class procedure BuildSegmentPath(const aSegment: TsgcPDFSignatureSegment; aPath: TPathData);
```

```cpp
static void __fastcall BuildSegmentPath(const TsgcPDFSignatureSegment &aSegment, TPathData * aPath);
```

