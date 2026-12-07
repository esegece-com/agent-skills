# TsgcUIRasterizer

kind: class
unit: sgcUICore_Raster

## Properties

| Delphi | Type |
| --- | --- |
| `Width: Integer (read-only)` | `Integer` |
| `Height: Integer (read-only)` | `Integer` |
| `Pixels[X, Y: Integer]: Cardinal` | `Cardinal` |
| `Bits: TsgcUICardinalArray (read-only)` | `TsgcUICardinalArray` |
| `Opacity: Double` | `Double` |
| `Transform: TsgcUIMatrix (read-only)` | [TsgcUIMatrix](./TsgcUIMatrix.md) |
| `ClipLeft: Integer (read-only)` | `Integer` |
| `ClipTop: Integer (read-only)` | `Integer` |
| `ClipRight: Integer (read-only)` | `Integer` |
| `ClipBottom: Integer (read-only)` | `Integer` |
| `ClipDepth: Integer (read-only)` | `Integer` |

## Methods

```pascal
procedure SetSize(aWidth, aHeight: Integer);
procedure Clear(aColor: Cardinal);
procedure BeginPath;
procedure MoveTo(aX, aY: Double);
procedure LineTo(aX, aY: Double);
procedure QuadTo(aCX, aCY, aX, aY: Double);
procedure CubicTo(aC1X, aC1Y, aC2X, aC2Y, aX, aY: Double);
procedure Arc(aCX, aCY, aRX, aRY, aStartAngle, aSweepAngle: Double);
procedure RoundRect(aLeft, aTop, aRight, aBottom, aRX, aRY: Double);
procedure ClosePath;
procedure SetTransform(aA, aB, aC, aD, aE, aF: Double);
procedure ResetTransform;
procedure Translate(aDX, aDY: Double);
procedure Scale(aSX, aSY: Double);
procedure Rotate(aAngle: Double);
procedure FillPath(aColor: Cardinal; aRule: TsgcUIFillRule = frNonZero);
procedure FillPathLinearGradient(aX1, aY1, aX2, aY2: Double; const aStops: array of TsgcUIGradientStop; aRule: TsgcUIFillRule = frNonZero);
procedure StrokePath(aColor: Cardinal; aWidth: Double; aJoin: TsgcUIStrokeJoin = sjMiter; aCap: TsgcUIStrokeCap = scButt; aMiterLimit: Double = 4);
procedure StrokePath(aColor: Cardinal; aWidth: Double; aJoin: TsgcUIStrokeJoin; aCap: TsgcUIStrokeCap; aMiterLimit: Double; const aDash: array of Double; aDashOffset: Double);
procedure DrawImage(const aSrc: TsgcUIARGBBuffer; aSrcW, aSrcH, aX, aY: Integer; aOpacity: Double = 1);
procedure DrawImage(const aSrc: TsgcUIARGBBuffer; aX, aY: Integer; aOpacity: Double = 1);
procedure SetClip(aLeft, aTop, aRight, aBottom: Integer);
procedure ResetClip;
procedure PushClip(aLeft, aTop, aRight, aBottom: Integer);
procedure PopClip;
function GetBuffer: TsgcUIARGBBuffer;
procedure ExportPremultipliedBGRA(var aDst: TsgcUICardinalArray);
procedure ExportPremultipliedBGRARow(aY: Integer; aDst: Pointer);
procedure SaveToBMP(aStream: TStream);
procedure SaveToBMPFile(const aFileName: string);
procedure SaveToPNGStream(aStream: TStream; aCompress: Boolean = True);
procedure SaveToPNGFile(const aFileName: string; aCompress: Boolean = True);
```

