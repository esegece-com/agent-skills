# TsgcPDFImageAnnotation

kind: class
unit: sgcPDF_ImageEditor

## Properties

| Delphi | Type |
| --- | --- |
| `Kind: TsgcPDFImageAnnotationKind` | [TsgcPDFImageAnnotationKind](./TsgcPDFImageAnnotationKind.md) |
| `Color: Cardinal` | `Cardinal` |
| `Width: Double` | `Double` |
| `FillColor: Cardinal` | `Cardinal` |
| `PointCount: Integer (read-only)` | `Integer` |
| `Points[aIndex: Integer]: TsgcPDFImagePoint` | [TsgcPDFImagePoint](./TsgcPDFImagePoint.md) |
| `Rect: TsgcPDFImageRect` | [TsgcPDFImageRect](./TsgcPDFImageRect.md) |
| `Text: string` | `string` |
| `FontName: string` | `string` |
| `FontSize: Double` | `Double` |
| `Selected: Boolean` | `Boolean` |

## Methods

```pascal
procedure Assign(aSource: TsgcPDFImageAnnotation);
procedure AddPoint(aX, aY: Double);
procedure ClearPoints;
procedure Offset(aDX, aDY: Double);
function IsPointBased: Boolean;
function BoundsRect: TsgcPDFImageRect;
function HitTest(aX, aY, aTolerance: Double): Boolean;
function ArrowHead: TsgcPDFImagePoints;
```

