# TsgcUICanvas

kind: class
unit: sgcUICore_Canvas

## Properties

| Delphi | Type |
| --- | --- |
| `TaggingEnabled: Boolean (read-only)` | `Boolean` |
| `Width: Integer (read-only)` | `Integer` |
| `Height: Integer (read-only)` | `Integer` |
| `TextDirection: TsgcUITextDirection` | [TsgcUITextDirection](./TsgcUITextDirection.md) |
| `FlipTextAlign: Boolean` | `Boolean` |
| `RightToLeft: Boolean` | `Boolean` |
| `Serial: Cardinal (read-only)` | `Cardinal` |

## Methods

```pascal
procedure SetFontFile(const aRegular, aBold: string);
function GetFont(aBold: Boolean): TsgcUIFont;
procedure AssignFonts(aSource: TsgcUICanvas);
procedure Clear(aColor: TsgcUIColor);
procedure BeginPath;
procedure MoveTo(aX, aY: Double);
procedure LineTo(aX, aY: Double);
procedure QuadTo(aCX, aCY, aX, aY: Double);
procedure CubicTo(aC1X, aC1Y, aC2X, aC2Y, aX, aY: Double);
procedure Arc(aCX, aCY, aRX, aRY, aStartAngle, aSweepAngle: Double);
procedure RoundRect(aLeft, aTop, aRight, aBottom, aRX, aRY: Double);
procedure Rectangle(aLeft, aTop, aRight, aBottom: Double);
procedure ClosePath;
procedure FillPath(aColor: TsgcUIColor; aRule: TsgcUIFillRule = frNonZero);
procedure FillPathLinearGradient(aX1, aY1, aX2, aY2: Double; const aStops: array of TsgcUIGradientStop; aRule: TsgcUIFillRule = frNonZero);
procedure StrokePath(aColor: TsgcUIColor; aWidth: Double; aJoin: TsgcUILineJoin = ljMiter; aCap: TsgcUILineCap = lcButt);
procedure StrokePath(aColor: TsgcUIColor; aWidth: Double; aJoin: TsgcUILineJoin; aCap: TsgcUILineCap; const aDash: array of Double; aDashOffset: Double = 0);
procedure DrawText(aX, aY: Double; const aText: string; const aFont: TsgcUIFontStyle; aHAlign: TsgcUITextHAlign = thaLeft; aVAlign: TsgcUITextVAlign = tvaBaseline; aAngle: Double = 0);
procedure MeasureText(const aText: string; const aFont: TsgcUIFontStyle; out aWidth, aAscent, aDescent: Double);
procedure DrawText(aX, aY: Double; const aText: string; const aStyle: TsgcUIFaceStyle; aHAlign: TsgcUITextHAlign = thaLeft; aVAlign: TsgcUITextVAlign = tvaBaseline; aAngle: Double = 0);
procedure MeasureText(const aText: string; const aStyle: TsgcUIFaceStyle; out aWidth, aAscent, aDescent: Double);
function TextDecoration(const aStyle: TsgcUIFaceStyle): TsgcUITextDecoration;
procedure AddLink(aLeft, aTop, aRight, aBottom: Double; const aURL: string; const aTitle: string = '');
function TextWidth(const aText: string; const aFont: TsgcUIFontStyle): Double;
function LineHeight(const aFont: TsgcUIFontStyle): Double;
function FitText(const aText: string; const aFont: TsgcUIFontStyle; aMaxWidth: Double): string;
procedure DrawImage(const aImage: TsgcUIImage; aX, aY: Integer; aOpacity: Double = 1);
procedure DrawImage(const aImage: TsgcUIImage; aX, aY: Integer; aOpacity: Double; aFlip: Boolean);
procedure DrawImageRect(const aImage: TsgcUIImage; aLeft, aTop, aWidth, aHeight: Double; aOpacity: Double = 1);
procedure BeginStructure(aKind: TsgcUIStructureKind; const aAlt: string = '');
procedure BeginStructure(const aAttr: TsgcUIStructureAttr);
procedure EndStructure;
procedure BeginArtifact(aKind: TsgcUIArtifactKind = uakLayout);
procedure EndArtifact;
function BeginOrigin(aX, aY: Double): Boolean;
procedure EndOrigin;
procedure PushClip(aLeft, aTop, aRight, aBottom: Integer);
procedure PopClip;
procedure SetTransform(aA, aB, aC, aD, aE, aF: Double);
procedure ResetTransform;
procedure BeginMirror(aWidth: Double);
procedure EndMirror;
procedure BeginNoMirror;
procedure EndNoMirror;
function Mirrored: Boolean;
function MirrorX(aX: Double): Double;
```

