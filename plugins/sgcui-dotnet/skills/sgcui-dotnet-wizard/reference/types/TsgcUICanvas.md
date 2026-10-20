# TsgcUICanvas

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

## Properties

| Property | Type |
| --- | --- |
| `bool FlipTextAlign { get; set; }` | `bool` |
| `int Height { get; }` | `int` |
| `bool RightToLeft { get; set; }` | `bool` |
| `bool TaggingEnabled { get; }` | `bool` |
| `TsgcUITextDirection TextDirection { get; set; }` | [TsgcUITextDirection](TsgcUITextDirection.md) |
| `int Width { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddLink(double aLeft, double aTop, double aRight, double aBottom, string aURL, string aTitle)` | `void` |
| `void Arc(double aCX, double aCY, double aRX, double aRY, double aStartAngle, double aSweepAngle)` | `void` |
| `void AssignFonts(TsgcUICanvas aSource)` | `void` |
| `void BeginArtifact(TsgcUIArtifactKind aKind)` | `void` |
| `void BeginMirror(double aWidth)` | `void` |
| `void BeginNoMirror()` | `void` |
| `bool BeginOrigin(double aX, double aY)` | `bool` |
| `void BeginPath()` | `void` |
| `void BeginStructure(TsgcUIStructureKind aKind, string aAlt)` | `void` |
| `void BeginStructure(TsgcUIStructureAttr aAttr)` | `void` |
| `void Clear(uint aColor)` | `void` |
| `void ClosePath()` | `void` |
| `void CubicTo(double aC1X, double aC1Y, double aC2X, double aC2Y, double aX, double aY)` | `void` |
| `void DrawImage(TsgcUIARGBBuffer aImage, int aX, int aY, double aOpacity)` | `void` |
| `void DrawImage(TsgcUIARGBBuffer aImage, int aX, int aY, double aOpacity, bool aFlip)` | `void` |
| `void DrawImageRect(TsgcUIARGBBuffer aImage, double aLeft, double aTop, double aWidth, double aHeight, double aOpacity)` | `void` |
| `void DrawText(double aX, double aY, string aText, TsgcUIFontStyle aFont, TsgcUITextHAlign aHAlign, TsgcUITextVAlign aVAlign, double aAngle)` | `void` |
| `void DrawText(double aX, double aY, string aText, TsgcUIFaceStyle aStyle, TsgcUITextHAlign aHAlign, TsgcUITextVAlign aVAlign, double aAngle)` | `void` |
| `void EndArtifact()` | `void` |
| `void EndMirror()` | `void` |
| `void EndNoMirror()` | `void` |
| `void EndOrigin()` | `void` |
| `void EndStructure()` | `void` |
| `void FillPath(uint aColor, TsgcUIFillRule aRule)` | `void` |
| `void FillPathLinearGradient(double aX1, double aY1, double aX2, double aY2, TsgcUIGradientStop[] aStops, TsgcUIFillRule aRule)` | `void` |
| `string FitText(string aText, TsgcUIFontStyle aFont, double aMaxWidth)` | `string` |
| `TsgcUIFont GetFont(bool aBold)` | [TsgcUIFont](TsgcUIFont.md) |
| `double LineHeight(TsgcUIFontStyle aFont)` | `double` |
| `void LineTo(double aX, double aY)` | `void` |
| `void MeasureText(string aText, TsgcUIFaceStyle aStyle, out double aWidth, out double aAscent, out double aDescent)` | `void` |
| `void MeasureText(string aText, TsgcUIFontStyle aFont, out double aWidth, out double aAscent, out double aDescent)` | `void` |
| `double MirrorX(double aX)` | `double` |
| `bool Mirrored()` | `bool` |
| `void MoveTo(double aX, double aY)` | `void` |
| `void PopClip()` | `void` |
| `void PushClip(int aLeft, int aTop, int aRight, int aBottom)` | `void` |
| `void QuadTo(double aCX, double aCY, double aX, double aY)` | `void` |
| `void Rectangle(double aLeft, double aTop, double aRight, double aBottom)` | `void` |
| `void ResetTransform()` | `void` |
| `void RoundRect(double aLeft, double aTop, double aRight, double aBottom, double aRX, double aRY)` | `void` |
| `void SetFontFile(string aRegular, string aBold)` | `void` |
| `void SetTransform(double aA, double aB, double aC, double aD, double aE, double aF)` | `void` |
| `void StrokePath(uint aColor, double aWidth, TsgcUILineJoin aJoin, TsgcUILineCap aCap)` | `void` |
| `void StrokePath(uint aColor, double aWidth, TsgcUILineJoin aJoin, TsgcUILineCap aCap, double[] aDash, double aDashOffset)` | `void` |
| `TsgcUITextDecoration TextDecoration(TsgcUIFaceStyle aStyle)` | [TsgcUITextDecoration](TsgcUITextDecoration.md) |
| `double TextWidth(string aText, TsgcUIFontStyle aFont)` | `double` |

