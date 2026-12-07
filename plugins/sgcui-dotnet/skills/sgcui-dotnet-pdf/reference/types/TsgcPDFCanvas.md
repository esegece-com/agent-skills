# TsgcPDFCanvas

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Overview

**TsgcPDFCanvas** (unit sgcPDF_Canvas) draws on a PDF page with an API modelled on the VCL TCanvas: Pen, Brush and Font objects, MoveTo and LineTo, Rectangle, Ellipse, Arc, Pie, TextOut, TextRect and so on. Everything is written as vector graphics and real text into the page content. It is the easiest way to port existing TCanvas printing code to PDF, and it is cross-platform (no VCL, no GDI).

### Coordinates

The canvas origin is the **top left** corner of the page and Y grows downwards, like a TCanvas. Choose the unit in the constructor: `Create(APage: TsgcPDFPage; AUnit: TsgcPDFCanvasUnit = pcuPoints; ADPI: Double = 96)`, with pcuPoints, pcuPixels (at ADPI), pcuMillimeters or pcuInches. Translate, Rotate, Scale, MultiplyTransform, SetTransform and ResetTransform change the transformation.

### Main Members

| Member | Description |
| --- | --- |
| Pen | Color, Width (0 draws the thinnest visible line), Style (ppsSolid, ppsDash, ppsDot, ppsDashDot, ppsDashDotDot, ppsClear), Cap, Join, MiterLimit, GapFill and GapColor. |
| Brush | Color and Style (pbsSolid, pbsClear). |
| Font | Name, Size (points), Style (pfsBold, pfsItalic, pfsUnderline, pfsStrikeOut) and Color. |
| Opacity: Double | Fill and stroke alpha, 0 to 1. |
| TrueTypeFonts: Boolean | Fonts other than Arial/Helvetica, Times and Courier are embedded as TrueType when installed. False maps every font to the standard 14 fonts. |
| MoveTo, LineTo, Rectangle, FillRect, FrameRect, RoundRect, Ellipse, Arc, ArcTo, Pie, Chord, Polygon, Polyline, PolylineTo, PolyBezier, PolyBezierTo | Lines and shapes, with the TCanvas parameter conventions. |
| BeginPath, EndPath, CloseFigure, FillPath, StrokePath, StrokeAndFillPath, ClipPath | Paths. |
| IntersectClipRect, ExcludeClipRect, ResetClip, SaveState, RestoreState | Clipping and state. |
| TextOut, TextOutEx, TextRect, TextWidth, TextHeight, TextAscent, TextDescent | Text, with alignment, word wrap, character advances and rotation (TextOutEx). |
| DrawImage(X, Y, W, H; AImageIndex \| AData: TBytes \| AStream \| AImage: TsgcPDFImage) | Images. |
| EndDraw | Closes the open clip group. Call it when you finish drawing a page. |

Colours are TsgcPDFCanvasColor values in TColor layout ($00BBGGRR). Build them with `sgcPDFCanvasRGB(R, G, B)`.

### Example

```csharp
static void DrawWithCanvas(string AFileName)
{
  using (TsgcPDFDocument oPDF = new TsgcPDFDocument())
  {
    // millimeters, origin at the top left corner, Y grows downwards
    using (TsgcPDFCanvas oCanvas = new TsgcPDFCanvas(oPDF.AddPage(595, 842),
      TsgcPDFCanvasUnit.pcuMillimeters))
    {
      oCanvas.Pen.Color = sgcPDF_Canvas.sgcPDFCanvasRGB(0, 64, 128);
      oCanvas.Pen.Width = 0.5;
      oCanvas.Brush.Color = sgcPDF_Canvas.sgcPDFCanvasRGB(220, 235, 250);
      oCanvas.RoundRect(20, 20, 190, 60, 6, 6);
      oCanvas.Font.Name = "Arial";
      oCanvas.Font.Size = 18;
      oCanvas.Font.Style = TsgcPDFFontStyles.pfsBold;
      oCanvas.TextRect(20, 20, 190, 60, "Drawn with TsgcPDFCanvas", TsgcPDFTextAlign.ptaCenter,
        TsgcPDFTextVAlign.ptvCenter);
      oCanvas.Brush.Color = sgcPDF_Canvas.sgcPDFCanvasRGB(255, 200, 0);
      oCanvas.Pie(20, 80, 80, 140, 80, 110, 50, 80);
      oCanvas.Pen.Style = TsgcPDFPenStyle.ppsDash;
      oCanvas.MoveTo(100, 80);
      oCanvas.LineTo(190, 140);
      // semi transparent overlay
      oCanvas.Opacity = 0.4;
      oCanvas.Brush.Color = sgcPDF_Canvas.sgcPDFCanvasRGB(255, 0, 0);
      oCanvas.Ellipse(120, 90, 170, 130);
      oCanvas.EndDraw();
    }
    oPDF.SaveToFile(AFileName);
  }
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcPDFArcDirection ArcDirection { get; set; }` | [TsgcPDFArcDirection](TsgcPDFArcDirection.md) | |
| `TsgcPDFCanvasBrush Brush { get; }` | [TsgcPDFCanvasBrush](TsgcPDFCanvasBrush.md) | Color and Style (pbsSolid, pbsClear). |
| `TsgcPDFCanvasUnit CanvasUnit { get; }` | [TsgcPDFCanvasUnit](TsgcPDFCanvasUnit.md) | |
| `double DPI { get; }` | `double` | |
| `TsgcPDFFillMode FillMode { get; set; }` | [TsgcPDFFillMode](TsgcPDFFillMode.md) | |
| `TsgcPDFCanvasFont Font { get; }` | [TsgcPDFCanvasFont](TsgcPDFCanvasFont.md) | Name, Size (points), Style (pfsBold, pfsItalic, pfsUnderline, pfsStrikeOut) and Color. |
| `bool InPath { get; }` | `bool` | |
| `double Opacity { get; set; }` | `double` | Fill and stroke alpha, 0 to 1. |
| `TsgcPDFPage Page { get; set; }` | [TsgcPDFPage](TsgcPDFPage.md) | |
| `TsgcPDFCanvasPen Pen { get; }` | [TsgcPDFCanvasPen](TsgcPDFCanvasPen.md) | Color, Width (0 draws the thinnest visible line), Style (ppsSolid, ppsDash, ppsDot, ppsDashDot, ppsDashDotDot, ppsClear), Cap, Join, MiterLimit, GapFill and GapColor. |
| `TsgcPDFCanvasPoint PenPos { get; }` | [TsgcPDFCanvasPoint](TsgcPDFCanvasPoint.md) | |
| `double PointsPerUnit { get; }` | `double` | |
| `TsgcPDFTextDirection TextDirection { get; set; }` | [TsgcPDFTextDirection](TsgcPDFTextDirection.md) | |
| `bool TrueTypeFonts { get; set; }` | `bool` | Fonts other than Arial/Helvetica, Times and Courier are embedded as TrueType when installed. False maps every font to the standard 14 fonts. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Arc(double X1, double Y1, double X2, double Y2, double X3, double Y3, double X4, double Y4)` | `void` | Lines and shapes, with the TCanvas parameter conventions. |
| `void ArcTo(double X1, double Y1, double X2, double Y2, double X3, double Y3, double X4, double Y4)` | `void` | Lines and shapes, with the TCanvas parameter conventions. |
| `void BeginPath()` | `void` | Paths. |
| `void Chord(double X1, double Y1, double X2, double Y2, double X3, double Y3, double X4, double Y4)` | `void` | Lines and shapes, with the TCanvas parameter conventions. |
| `void ClipPath(bool AEvenOdd)` | `void` | Paths. |
| `void CloseFigure()` | `void` | Paths. |
| `void Dispose()` | `void` | |
| `void DrawImage(double X, double Y, double W, double H, int AImageIndex)` | `void` | Images. |
| `void DrawImage(double X, double Y, double W, double H, byte[] AData)` | `void` | Images. |
| `void DrawImage(double X, double Y, double W, double H, Stream AStream)` | `void` | Images. |
| `void DrawImage(double X, double Y, double W, double H, TsgcPDFImage AImage)` | `void` | Images. |
| `void Ellipse(double X1, double Y1, double X2, double Y2)` | `void` | Lines and shapes, with the TCanvas parameter conventions. |
| `void EndDraw()` | `void` | Closes the open clip group. Call it when you finish drawing a page. |
| `void EndPath()` | `void` | Paths. |
| `void ExcludeClipRect(double X1, double Y1, double X2, double Y2)` | `void` | Clipping and state. |
| `void FillPath()` | `void` | Paths. |
| `void FillRect(double X1, double Y1, double X2, double Y2)` | `void` | Lines and shapes, with the TCanvas parameter conventions. |
| `void FrameRect(double X1, double Y1, double X2, double Y2)` | `void` | Lines and shapes, with the TCanvas parameter conventions. |
| `TsgcPDFMatrix GetTransform()` | [TsgcPDFMatrix](TsgcPDFMatrix.md) | |
| `void IntersectClipRect(double X1, double Y1, double X2, double Y2)` | `void` | Clipping and state. |
| `void LineTo(double X, double Y)` | `void` | Lines and shapes, with the TCanvas parameter conventions. |
| `void MoveTo(double X, double Y)` | `void` | Lines and shapes, with the TCanvas parameter conventions. |
| `void MultiplyTransform(double A, double B, double C, double D, double E, double F)` | `void` | |
| `void Pie(double X1, double Y1, double X2, double Y2, double X3, double Y3, double X4, double Y4)` | `void` | Lines and shapes, with the TCanvas parameter conventions. |
| `void PolyBezier(TsgcPDFCanvasPoint[] APoints)` | `void` | Lines and shapes, with the TCanvas parameter conventions. |
| `void PolyBezierTo(TsgcPDFCanvasPoint[] APoints)` | `void` | Lines and shapes, with the TCanvas parameter conventions. |
| `void Polygon(TsgcPDFCanvasPoint[] APoints)` | `void` | Lines and shapes, with the TCanvas parameter conventions. |
| `void Polyline(TsgcPDFCanvasPoint[] APoints)` | `void` | Lines and shapes, with the TCanvas parameter conventions. |
| `void PolylineTo(TsgcPDFCanvasPoint[] APoints)` | `void` | Lines and shapes, with the TCanvas parameter conventions. |
| `void Rectangle(double X1, double Y1, double X2, double Y2)` | `void` | Lines and shapes, with the TCanvas parameter conventions. |
| `void ResetClip()` | `void` | Clipping and state. |
| `void ResetTransform()` | `void` | |
| `void RestoreState()` | `void` | Clipping and state. |
| `void Rotate(double AAngle)` | `void` | |
| `void RoundRect(double X1, double Y1, double X2, double Y2, double X3, double Y3)` | `void` | Lines and shapes, with the TCanvas parameter conventions. |
| `void SaveState()` | `void` | Clipping and state. |
| `void Scale(double SX, double SY)` | `void` | |
| `void SetTransform(double A, double B, double C, double D, double E, double F)` | `void` | |
| `void StrokeAndFillPath()` | `void` | Paths. |
| `void StrokePath()` | `void` | Paths. |
| `double TextAscent()` | `double` | Text, with alignment, word wrap, character advances and rotation (TextOutEx). |
| `double TextDescent()` | `double` | Text, with alignment, word wrap, character advances and rotation (TextOutEx). |
| `double TextHeight(string AText)` | `double` | Text, with alignment, word wrap, character advances and rotation (TextOutEx). |
| `void TextOut(double X, double Y, string AText)` | `void` | Text, with alignment, word wrap, character advances and rotation (TextOutEx). |
| `void TextOutEx(double X, double Y, string AText, TsgcPDFTextAlign AAlign, TsgcPDFTextVAlign AVAlign, double[] ADx, double AAngle)` | `void` | Text, with alignment, word wrap, character advances and rotation (TextOutEx). |
| `void TextRect(double X1, double Y1, double X2, double Y2, string AText, TsgcPDFTextAlign AAlign, TsgcPDFTextVAlign AVAlign, bool AWordWrap)` | `void` | Text, with alignment, word wrap, character advances and rotation (TextOutEx). |
| `double TextWidth(string AText)` | `double` | Text, with alignment, word wrap, character advances and rotation (TextOutEx). |
| `void Translate(double DX, double DY)` | `void` | |

