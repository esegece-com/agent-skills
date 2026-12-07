# TsgcPDFCanvas

kind: class
unit: sgcPDF_Canvas

## Overview

**TsgcPDFCanvas** (unit sgcPDF_Canvas) draws on a PDF page with an API modelled on the VCL TCanvas: Pen, Brush and Font objects, MoveTo and LineTo, Rectangle, Ellipse, Arc, Pie, TextOut, TextRect and so on. Everything is written as vector graphics and real text into the page content. It is the easiest way to port existing TCanvas printing code to PDF, and it is cross-platform (no VCL, no GDI).

### Coordinates

The canvas origin is the **top left** corner of the page and Y grows downwards, like a TCanvas. Choose the unit in the constructor: `Create(APage: TsgcPDFPage; AUnit: TsgcPDFCanvasUnit = pcuPoints; ADPI: Double = 96)`, with pcuPoints, pcuPixels (at ADPI), pcuMillimeters or pcuInches. Translate, Rotate, Scale, MultiplyTransform, SetTransform and ResetTransform change the transformation.

### Example

```pascal
procedure DrawWithCanvas(const AFileName: string);
var
  oPDF: TsgcPDFDocument;
  oCanvas: TsgcPDFCanvas;
begin
  oPDF := TsgcPDFDocument.Create;
  try
    // millimeters, origin at the top left corner, Y grows downwards
    oCanvas := TsgcPDFCanvas.Create(oPDF.AddPage(595, 842), pcuMillimeters);
    try
      oCanvas.Pen.Color := sgcPDFCanvasRGB(0, 64, 128);
      oCanvas.Pen.Width := 0.5;
      oCanvas.Brush.Color := sgcPDFCanvasRGB(220, 235, 250);
      oCanvas.RoundRect(20, 20, 190, 60, 6, 6);
      oCanvas.Font.Name := 'Arial';
      oCanvas.Font.Size := 18;
      oCanvas.Font.Style := [pfsBold];
      oCanvas.TextRect(20, 20, 190, 60, 'Drawn with TsgcPDFCanvas', ptaCenter,
        ptvCenter);
      oCanvas.Brush.Color := sgcPDFCanvasRGB(255, 200, 0);
      oCanvas.Pie(20, 80, 80, 140, 80, 110, 50, 80);
      oCanvas.Pen.Style := ppsDash;
      oCanvas.MoveTo(100, 80);
      oCanvas.LineTo(190, 140);
      // semi transparent overlay
      oCanvas.Opacity := 0.4;
      oCanvas.Brush.Color := sgcPDFCanvasRGB(255, 0, 0);
      oCanvas.Ellipse(120, 90, 170, 130);
      oCanvas.EndDraw;
    finally
      oCanvas.Free;
    end;
    oPDF.SaveToFile(AFileName);
  finally
    oPDF.Free;
  end;
end;
```

```cpp
void DrawWithCanvas(const String AFileName)
{
  TsgcPDFDocument *oPDF = new TsgcPDFDocument();
  try
  {
    // millimeters, origin at the top left corner, Y grows downwards
    TsgcPDFCanvas *oCanvas = new TsgcPDFCanvas(oPDF->AddPage(595, 842), pcuMillimeters, 96);
    try
    {
      oCanvas->Pen->Color = sgcPDFCanvasRGB(0, 64, 128);
      oCanvas->Pen->Width = 0.5;
      oCanvas->Brush->Color = sgcPDFCanvasRGB(220, 235, 250);
      oCanvas->RoundRect(20, 20, 190, 60, 6, 6);
      oCanvas->Font->Name = "Arial";
      oCanvas->Font->Size = 18;
      oCanvas->Font->Style = TsgcPDFFontStyles() << pfsBold;
      oCanvas->TextRect(20, 20, 190, 60, "Drawn with TsgcPDFCanvas", ptaCenter,
        ptvCenter);
      oCanvas->Brush->Color = sgcPDFCanvasRGB(255, 200, 0);
      oCanvas->Pie(20, 80, 80, 140, 80, 110, 50, 80);
      oCanvas->Pen->Style = ppsDash;
      oCanvas->MoveTo(100, 80);
      oCanvas->LineTo(190, 140);
      // semi transparent overlay
      oCanvas->Opacity = 0.4;
      oCanvas->Brush->Color = sgcPDFCanvasRGB(255, 0, 0);
      oCanvas->Ellipse(120, 90, 170, 130);
      oCanvas->EndDraw();
    }
    __finally
    {
      delete oCanvas;
    }
    oPDF->SaveToFile(AFileName);
  }
  __finally
  {
    delete oPDF;
  }
}
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Page: TsgcPDFPage` | [TsgcPDFPage](./TsgcPDFPage.md) |  |
| `Pen: TsgcPDFCanvasPen (read-only)` | [TsgcPDFCanvasPen](./TsgcPDFCanvasPen.md) | Color, Width (0 draws the thinnest visible line), Style (ppsSolid, ppsDash, ppsDot, ppsDashDot, ppsDashDotDot, ppsClear), Cap, Join, MiterLimit, GapFill and GapColor. |
| `Brush: TsgcPDFCanvasBrush (read-only)` | [TsgcPDFCanvasBrush](./TsgcPDFCanvasBrush.md) | Color and Style (pbsSolid, pbsClear). |
| `Font: TsgcPDFCanvasFont (read-only)` | [TsgcPDFCanvasFont](./TsgcPDFCanvasFont.md) | Name, Size (points), Style (pfsBold, pfsItalic, pfsUnderline, pfsStrikeOut) and Color. |
| `Opacity: Double` | `Double` | Fill and stroke alpha, 0 to 1. |
| `PenPos: TsgcPDFCanvasPoint (read-only)` | [TsgcPDFCanvasPoint](./TsgcPDFCanvasPoint.md) |  |
| `ArcDirection: TsgcPDFArcDirection` | [TsgcPDFArcDirection](./TsgcPDFArcDirection.md) |  |
| `FillMode: TsgcPDFFillMode` | [TsgcPDFFillMode](./TsgcPDFFillMode.md) |  |
| `TextDirection: TsgcPDFTextDirection` | [TsgcPDFTextDirection](./TsgcPDFTextDirection.md) |  |
| `TrueTypeFonts: Boolean` | `Boolean` | Fonts other than Arial/Helvetica, Times and Courier are embedded as TrueType when installed. False maps every font to the standard 14 fonts. |
| `CanvasUnit: TsgcPDFCanvasUnit (read-only)` | [TsgcPDFCanvasUnit](./TsgcPDFCanvasUnit.md) |  |
| `DPI: Double (read-only)` | `Double` |  |
| `PointsPerUnit: Double (read-only)` | `Double` |  |
| `InPath: Boolean (read-only)` | `Boolean` |  |

## Methods

```pascal
procedure EndDraw;
procedure SaveState;
procedure RestoreState;
procedure Translate(DX, DY: Double);
procedure Rotate(AAngle: Double);
procedure Scale(SX, SY: Double);
procedure MultiplyTransform(A, B, C, D, E, F: Double);
procedure SetTransform(A, B, C, D, E, F: Double);
procedure ResetTransform;
function GetTransform: TsgcPDFMatrix;
procedure IntersectClipRect(X1, Y1, X2, Y2: Double);
procedure ExcludeClipRect(X1, Y1, X2, Y2: Double);
procedure ResetClip;
procedure MoveTo(X, Y: Double);
procedure LineTo(X, Y: Double);
procedure Rectangle(X1, Y1, X2, Y2: Double);
procedure FillRect(X1, Y1, X2, Y2: Double);
procedure FrameRect(X1, Y1, X2, Y2: Double);
procedure RoundRect(X1, Y1, X2, Y2, X3, Y3: Double);
procedure Ellipse(X1, Y1, X2, Y2: Double);
procedure Arc(X1, Y1, X2, Y2, X3, Y3, X4, Y4: Double);
procedure ArcTo(X1, Y1, X2, Y2, X3, Y3, X4, Y4: Double);
procedure Pie(X1, Y1, X2, Y2, X3, Y3, X4, Y4: Double);
procedure Chord(X1, Y1, X2, Y2, X3, Y3, X4, Y4: Double);
procedure Polygon(const APoints: array of TsgcPDFCanvasPoint);
procedure Polyline(const APoints: array of TsgcPDFCanvasPoint);
procedure PolylineTo(const APoints: array of TsgcPDFCanvasPoint);
procedure PolyBezier(const APoints: array of TsgcPDFCanvasPoint);
procedure PolyBezierTo(const APoints: array of TsgcPDFCanvasPoint);
procedure BeginPath;
procedure EndPath;
procedure CloseFigure;
procedure FillPath;
procedure StrokePath;
procedure StrokeAndFillPath;
procedure ClipPath(AEvenOdd: Boolean = False);
procedure TextOut(X, Y: Double; const AText: TsgcPDFWideString);
procedure TextOutEx(X, Y: Double; const AText: TsgcPDFWideString; AAlign: TsgcPDFTextAlign; AVAlign: TsgcPDFTextVAlign; const ADx: array of Double; AAngle: Double = 0);
procedure TextRect(X1, Y1, X2, Y2: Double; const AText: TsgcPDFWideString; AAlign: TsgcPDFTextAlign = ptaLeft; AVAlign: TsgcPDFTextVAlign = ptvTop; AWordWrap: Boolean = False);
function TextWidth(const AText: TsgcPDFWideString): Double;
function TextHeight(const AText: TsgcPDFWideString): Double;
function TextAscent: Double;
function TextDescent: Double;
procedure DrawImage(X, Y, W, H: Double; AImageIndex: Integer);
procedure DrawImage(X, Y, W, H: Double; const AData: TBytes);
procedure DrawImage(X, Y, W, H: Double; AStream: TStream);
procedure DrawImage(X, Y, W, H: Double; AImage: TsgcPDFImage);
```

| Methods | Description |
| --- | --- |
| `EndDraw` | Closes the open clip group. Call it when you finish drawing a page. |
| `SaveState` | Clipping and state. |
| `RestoreState` | Clipping and state. |
| `IntersectClipRect` | Clipping and state. |
| `ExcludeClipRect` | Clipping and state. |
| `ResetClip` | Clipping and state. |
| `MoveTo` | Lines and shapes, with the TCanvas parameter conventions. |
| `LineTo` | Lines and shapes, with the TCanvas parameter conventions. |
| `Rectangle` | Lines and shapes, with the TCanvas parameter conventions. |
| `FillRect` | Lines and shapes, with the TCanvas parameter conventions. |
| `FrameRect` | Lines and shapes, with the TCanvas parameter conventions. |
| `RoundRect` | Lines and shapes, with the TCanvas parameter conventions. |
| `Ellipse` | Lines and shapes, with the TCanvas parameter conventions. |
| `Arc` | Lines and shapes, with the TCanvas parameter conventions. |
| `ArcTo` | Lines and shapes, with the TCanvas parameter conventions. |
| `Pie` | Lines and shapes, with the TCanvas parameter conventions. |
| `Chord` | Lines and shapes, with the TCanvas parameter conventions. |
| `Polygon` | Lines and shapes, with the TCanvas parameter conventions. |
| `Polyline` | Lines and shapes, with the TCanvas parameter conventions. |
| `PolylineTo` | Lines and shapes, with the TCanvas parameter conventions. |
| `PolyBezier` | Lines and shapes, with the TCanvas parameter conventions. |
| `PolyBezierTo` | Lines and shapes, with the TCanvas parameter conventions. |
| `BeginPath` | Paths. |
| `EndPath` | Paths. |
| `CloseFigure` | Paths. |
| `FillPath` | Paths. |
| `StrokePath` | Paths. |
| `StrokeAndFillPath` | Paths. |
| `ClipPath` | Paths. |
| `TextOut` | Text, with alignment, word wrap, character advances and rotation (TextOutEx). |
| `TextOutEx` | Text, with alignment, word wrap, character advances and rotation (TextOutEx). |
| `TextRect` | Text, with alignment, word wrap, character advances and rotation (TextOutEx). |
| `TextWidth` | Text, with alignment, word wrap, character advances and rotation (TextOutEx). |
| `TextHeight` | Text, with alignment, word wrap, character advances and rotation (TextOutEx). |
| `TextAscent` | Text, with alignment, word wrap, character advances and rotation (TextOutEx). |
| `TextDescent` | Text, with alignment, word wrap, character advances and rotation (TextOutEx). |
| `DrawImage` | Images. |

## Method details

### EndDraw

Closes the open clip group. Call it when you finish drawing a page.

```pascal
procedure EndDraw;
```

```cpp
void __fastcall EndDraw();
```

### SaveState

Clipping and state.

```pascal
procedure SaveState;
```

```cpp
void __fastcall SaveState();
```

### RestoreState

Clipping and state.

```pascal
procedure RestoreState;
```

```cpp
void __fastcall RestoreState();
```

### IntersectClipRect

Clipping and state.

```pascal
procedure IntersectClipRect(X1, Y1, X2, Y2: Double);
```

```cpp
void __fastcall IntersectClipRect(double X1, double Y1, double X2, double Y2);
```

### ExcludeClipRect

Clipping and state.

```pascal
procedure ExcludeClipRect(X1, Y1, X2, Y2: Double);
```

```cpp
void __fastcall ExcludeClipRect(double X1, double Y1, double X2, double Y2);
```

### ResetClip

Clipping and state.

```pascal
procedure ResetClip;
```

```cpp
void __fastcall ResetClip();
```

### MoveTo

Lines and shapes, with the TCanvas parameter conventions.

```pascal
procedure MoveTo(X, Y: Double);
```

```cpp
void __fastcall MoveTo(double X, double Y);
```

### LineTo

Lines and shapes, with the TCanvas parameter conventions.

```pascal
procedure LineTo(X, Y: Double);
```

```cpp
void __fastcall LineTo(double X, double Y);
```

### Rectangle

Lines and shapes, with the TCanvas parameter conventions.

```pascal
procedure Rectangle(X1, Y1, X2, Y2: Double);
```

```cpp
void __fastcall Rectangle(double X1, double Y1, double X2, double Y2);
```

### FillRect

Lines and shapes, with the TCanvas parameter conventions.

```pascal
procedure FillRect(X1, Y1, X2, Y2: Double);
```

```cpp
void __fastcall FillRect(double X1, double Y1, double X2, double Y2);
```

### FrameRect

Lines and shapes, with the TCanvas parameter conventions.

```pascal
procedure FrameRect(X1, Y1, X2, Y2: Double);
```

```cpp
void __fastcall FrameRect(double X1, double Y1, double X2, double Y2);
```

### RoundRect

Lines and shapes, with the TCanvas parameter conventions.

```pascal
procedure RoundRect(X1, Y1, X2, Y2, X3, Y3: Double);
```

```cpp
void __fastcall RoundRect(double X1, double Y1, double X2, double Y2, double X3, double Y3);
```

### Ellipse

Lines and shapes, with the TCanvas parameter conventions.

```pascal
procedure Ellipse(X1, Y1, X2, Y2: Double);
```

```cpp
void __fastcall Ellipse(double X1, double Y1, double X2, double Y2);
```

### Arc

Lines and shapes, with the TCanvas parameter conventions.

```pascal
procedure Arc(X1, Y1, X2, Y2, X3, Y3, X4, Y4: Double);
```

```cpp
void __fastcall Arc(double X1, double Y1, double X2, double Y2, double X3, double Y3, double X4, double Y4);
```

### ArcTo

Lines and shapes, with the TCanvas parameter conventions.

```pascal
procedure ArcTo(X1, Y1, X2, Y2, X3, Y3, X4, Y4: Double);
```

```cpp
void __fastcall ArcTo(double X1, double Y1, double X2, double Y2, double X3, double Y3, double X4, double Y4);
```

### Pie

Lines and shapes, with the TCanvas parameter conventions.

```pascal
procedure Pie(X1, Y1, X2, Y2, X3, Y3, X4, Y4: Double);
```

```cpp
void __fastcall Pie(double X1, double Y1, double X2, double Y2, double X3, double Y3, double X4, double Y4);
```

### Chord

Lines and shapes, with the TCanvas parameter conventions.

```pascal
procedure Chord(X1, Y1, X2, Y2, X3, Y3, X4, Y4: Double);
```

```cpp
void __fastcall Chord(double X1, double Y1, double X2, double Y2, double X3, double Y3, double X4, double Y4);
```

### Polygon

Lines and shapes, with the TCanvas parameter conventions.

```pascal
procedure Polygon(const APoints: array of TsgcPDFCanvasPoint);
```

```cpp
void __fastcall Polygon(const TsgcPDFCanvasPoint *APoints, const NativeInt APoints_High);
```

### Polyline

Lines and shapes, with the TCanvas parameter conventions.

```pascal
procedure Polyline(const APoints: array of TsgcPDFCanvasPoint);
```

```cpp
void __fastcall Polyline(const TsgcPDFCanvasPoint *APoints, const NativeInt APoints_High);
```

### PolylineTo

Lines and shapes, with the TCanvas parameter conventions.

```pascal
procedure PolylineTo(const APoints: array of TsgcPDFCanvasPoint);
```

```cpp
void __fastcall PolylineTo(const TsgcPDFCanvasPoint *APoints, const NativeInt APoints_High);
```

### PolyBezier

Lines and shapes, with the TCanvas parameter conventions.

```pascal
procedure PolyBezier(const APoints: array of TsgcPDFCanvasPoint);
```

```cpp
void __fastcall PolyBezier(const TsgcPDFCanvasPoint *APoints, const NativeInt APoints_High);
```

### PolyBezierTo

Lines and shapes, with the TCanvas parameter conventions.

```pascal
procedure PolyBezierTo(const APoints: array of TsgcPDFCanvasPoint);
```

```cpp
void __fastcall PolyBezierTo(const TsgcPDFCanvasPoint *APoints, const NativeInt APoints_High);
```

### BeginPath

Paths.

```pascal
procedure BeginPath;
```

```cpp
void __fastcall BeginPath();
```

### EndPath

Paths.

```pascal
procedure EndPath;
```

```cpp
void __fastcall EndPath();
```

### CloseFigure

Paths.

```pascal
procedure CloseFigure;
```

```cpp
void __fastcall CloseFigure();
```

### FillPath

Paths.

```pascal
procedure FillPath;
```

```cpp
void __fastcall FillPath();
```

### StrokePath

Paths.

```pascal
procedure StrokePath;
```

```cpp
void __fastcall StrokePath();
```

### StrokeAndFillPath

Paths.

```pascal
procedure StrokeAndFillPath;
```

```cpp
void __fastcall StrokeAndFillPath();
```

### ClipPath

Paths.

```pascal
procedure ClipPath(AEvenOdd: Boolean = False);
```

```cpp
void __fastcall ClipPath(bool AEvenOdd = False);
```

### TextOut

Text, with alignment, word wrap, character advances and rotation (TextOutEx).

```pascal
procedure TextOut(X, Y: Double; const AText: TsgcPDFWideString);
```

```cpp
void __fastcall TextOut(double X, double Y, const TsgcPDFWideString AText);
```

### TextOutEx

Text, with alignment, word wrap, character advances and rotation (TextOutEx).

```pascal
procedure TextOutEx(X, Y: Double; const AText: TsgcPDFWideString; AAlign: TsgcPDFTextAlign; AVAlign: TsgcPDFTextVAlign; const ADx: array of Double; AAngle: Double = 0);
```

```cpp
void __fastcall TextOutEx(double X, double Y, const TsgcPDFWideString AText, TsgcPDFTextAlign AAlign, TsgcPDFTextVAlign AVAlign, const double *ADx, const NativeInt ADx_High, double AAngle = 0);
```

### TextRect

Text, with alignment, word wrap, character advances and rotation (TextOutEx).

```pascal
procedure TextRect(X1, Y1, X2, Y2: Double; const AText: TsgcPDFWideString; AAlign: TsgcPDFTextAlign = ptaLeft; AVAlign: TsgcPDFTextVAlign = ptvTop; AWordWrap: Boolean = False);
```

```cpp
void __fastcall TextRect(double X1, double Y1, double X2, double Y2, const TsgcPDFWideString AText, TsgcPDFTextAlign AAlign = ptaLeft, TsgcPDFTextVAlign AVAlign = ptvTop, bool AWordWrap = False);
```

### TextWidth

Text, with alignment, word wrap, character advances and rotation (TextOutEx).

```pascal
function TextWidth(const AText: TsgcPDFWideString): Double;
```

```cpp
double __fastcall TextWidth(const TsgcPDFWideString AText);
```

### TextHeight

Text, with alignment, word wrap, character advances and rotation (TextOutEx).

```pascal
function TextHeight(const AText: TsgcPDFWideString): Double;
```

```cpp
double __fastcall TextHeight(const TsgcPDFWideString AText);
```

### TextAscent

Text, with alignment, word wrap, character advances and rotation (TextOutEx).

```pascal
function TextAscent: Double;
```

```cpp
double __fastcall TextAscent();
```

### TextDescent

Text, with alignment, word wrap, character advances and rotation (TextOutEx).

```pascal
function TextDescent: Double;
```

```cpp
double __fastcall TextDescent();
```

### DrawImage

Images.

```pascal
procedure DrawImage(X, Y, W, H: Double; AImageIndex: Integer);
procedure DrawImage(X, Y, W, H: Double; const AData: TBytes);
procedure DrawImage(X, Y, W, H: Double; AStream: TStream);
procedure DrawImage(X, Y, W, H: Double; AImage: TsgcPDFImage);
```

```cpp
void __fastcall DrawImage(double X, double Y, double W, double H, int AImageIndex);
void __fastcall DrawImage(double X, double Y, double W, double H, const System::DynamicArray<System::Byte> AData);
void __fastcall DrawImage(double X, double Y, double W, double H, TStream * AStream);
void __fastcall DrawImage(double X, double Y, double W, double H, TsgcPDFImage * AImage);
```

