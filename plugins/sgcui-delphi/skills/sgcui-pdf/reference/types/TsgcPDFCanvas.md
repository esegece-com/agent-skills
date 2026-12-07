# TsgcPDFCanvas

kind: class
unit: sgcPDF_Canvas

## Properties

| Delphi | Type |
| --- | --- |
| `Page: TsgcPDFPage` | [TsgcPDFPage](./TsgcPDFPage.md) |
| `Pen: TsgcPDFCanvasPen (read-only)` | [TsgcPDFCanvasPen](./TsgcPDFCanvasPen.md) |
| `Brush: TsgcPDFCanvasBrush (read-only)` | [TsgcPDFCanvasBrush](./TsgcPDFCanvasBrush.md) |
| `Font: TsgcPDFCanvasFont (read-only)` | [TsgcPDFCanvasFont](./TsgcPDFCanvasFont.md) |
| `Opacity: Double` | `Double` |
| `PenPos: TsgcPDFCanvasPoint (read-only)` | [TsgcPDFCanvasPoint](./TsgcPDFCanvasPoint.md) |
| `ArcDirection: TsgcPDFArcDirection` | [TsgcPDFArcDirection](./TsgcPDFArcDirection.md) |
| `FillMode: TsgcPDFFillMode` | [TsgcPDFFillMode](./TsgcPDFFillMode.md) |
| `TextDirection: TsgcPDFTextDirection` | [TsgcPDFTextDirection](./TsgcPDFTextDirection.md) |
| `TrueTypeFonts: Boolean` | `Boolean` |
| `CanvasUnit: TsgcPDFCanvasUnit (read-only)` | [TsgcPDFCanvasUnit](./TsgcPDFCanvasUnit.md) |
| `DPI: Double (read-only)` | `Double` |
| `PointsPerUnit: Double (read-only)` | `Double` |
| `InPath: Boolean (read-only)` | `Boolean` |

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

