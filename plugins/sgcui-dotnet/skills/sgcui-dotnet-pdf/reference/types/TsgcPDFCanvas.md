# TsgcPDFCanvas

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `TsgcPDFArcDirection ArcDirection { get; set; }` | [TsgcPDFArcDirection](TsgcPDFArcDirection.md) |
| `TsgcPDFCanvasBrush Brush { get; }` | [TsgcPDFCanvasBrush](TsgcPDFCanvasBrush.md) |
| `TsgcPDFCanvasUnit CanvasUnit { get; }` | [TsgcPDFCanvasUnit](TsgcPDFCanvasUnit.md) |
| `double DPI { get; }` | `double` |
| `TsgcPDFFillMode FillMode { get; set; }` | [TsgcPDFFillMode](TsgcPDFFillMode.md) |
| `TsgcPDFCanvasFont Font { get; }` | [TsgcPDFCanvasFont](TsgcPDFCanvasFont.md) |
| `bool InPath { get; }` | `bool` |
| `double Opacity { get; set; }` | `double` |
| `TsgcPDFPage Page { get; set; }` | [TsgcPDFPage](TsgcPDFPage.md) |
| `TsgcPDFCanvasPen Pen { get; }` | [TsgcPDFCanvasPen](TsgcPDFCanvasPen.md) |
| `TsgcPDFCanvasPoint PenPos { get; }` | [TsgcPDFCanvasPoint](TsgcPDFCanvasPoint.md) |
| `double PointsPerUnit { get; }` | `double` |
| `TsgcPDFTextDirection TextDirection { get; set; }` | [TsgcPDFTextDirection](TsgcPDFTextDirection.md) |
| `bool TrueTypeFonts { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void Arc(double X1, double Y1, double X2, double Y2, double X3, double Y3, double X4, double Y4)` | `void` |
| `void ArcTo(double X1, double Y1, double X2, double Y2, double X3, double Y3, double X4, double Y4)` | `void` |
| `void BeginPath()` | `void` |
| `void Chord(double X1, double Y1, double X2, double Y2, double X3, double Y3, double X4, double Y4)` | `void` |
| `void ClipPath(bool AEvenOdd)` | `void` |
| `void CloseFigure()` | `void` |
| `void Dispose()` | `void` |
| `void DrawImage(double X, double Y, double W, double H, int AImageIndex)` | `void` |
| `void DrawImage(double X, double Y, double W, double H, byte[] AData)` | `void` |
| `void DrawImage(double X, double Y, double W, double H, Stream AStream)` | `void` |
| `void DrawImage(double X, double Y, double W, double H, TsgcPDFImage AImage)` | `void` |
| `void Ellipse(double X1, double Y1, double X2, double Y2)` | `void` |
| `void EndDraw()` | `void` |
| `void EndPath()` | `void` |
| `void ExcludeClipRect(double X1, double Y1, double X2, double Y2)` | `void` |
| `void FillPath()` | `void` |
| `void FillRect(double X1, double Y1, double X2, double Y2)` | `void` |
| `void FrameRect(double X1, double Y1, double X2, double Y2)` | `void` |
| `TsgcPDFMatrix GetTransform()` | [TsgcPDFMatrix](TsgcPDFMatrix.md) |
| `void IntersectClipRect(double X1, double Y1, double X2, double Y2)` | `void` |
| `void LineTo(double X, double Y)` | `void` |
| `void MoveTo(double X, double Y)` | `void` |
| `void MultiplyTransform(double A, double B, double C, double D, double E, double F)` | `void` |
| `void Pie(double X1, double Y1, double X2, double Y2, double X3, double Y3, double X4, double Y4)` | `void` |
| `void PolyBezier(TsgcPDFCanvasPoint[] APoints)` | `void` |
| `void PolyBezierTo(TsgcPDFCanvasPoint[] APoints)` | `void` |
| `void Polygon(TsgcPDFCanvasPoint[] APoints)` | `void` |
| `void Polyline(TsgcPDFCanvasPoint[] APoints)` | `void` |
| `void PolylineTo(TsgcPDFCanvasPoint[] APoints)` | `void` |
| `void Rectangle(double X1, double Y1, double X2, double Y2)` | `void` |
| `void ResetClip()` | `void` |
| `void ResetTransform()` | `void` |
| `void RestoreState()` | `void` |
| `void Rotate(double AAngle)` | `void` |
| `void RoundRect(double X1, double Y1, double X2, double Y2, double X3, double Y3)` | `void` |
| `void SaveState()` | `void` |
| `void Scale(double SX, double SY)` | `void` |
| `void SetTransform(double A, double B, double C, double D, double E, double F)` | `void` |
| `void StrokeAndFillPath()` | `void` |
| `void StrokePath()` | `void` |
| `double TextAscent()` | `double` |
| `double TextDescent()` | `double` |
| `double TextHeight(string AText)` | `double` |
| `void TextOut(double X, double Y, string AText)` | `void` |
| `void TextOutEx(double X, double Y, string AText, TsgcPDFTextAlign AAlign, TsgcPDFTextVAlign AVAlign, double[] ADx, double AAngle)` | `void` |
| `void TextRect(double X1, double Y1, double X2, double Y2, string AText, TsgcPDFTextAlign AAlign, TsgcPDFTextVAlign AVAlign, bool AWordWrap)` | `void` |
| `double TextWidth(string AText)` | `double` |
| `void Translate(double DX, double DY)` | `void` |

