# TsgcPDFImageAnnotation

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `uint Color { get; set; }` | `uint` |
| `uint FillColor { get; set; }` | `uint` |
| `string FontName { get; set; }` | `string` |
| `double FontSize { get; set; }` | `double` |
| `bool IsLineBased { get; }` | `bool` |
| `bool IsPointBased { get; }` | `bool` |
| `bool IsRectBased { get; }` | `bool` |
| `TsgcPDFImageAnnotationKind Kind { get; set; }` | [TsgcPDFImageAnnotationKind](TsgcPDFImageAnnotationKind.md) |
| `int PointCount { get; }` | `int` |
| `List<TsgcPDFImagePoint> Points { get; }` | `List<TsgcPDFImagePoint>` |
| `TsgcPDFImageRect Rect { get; set; }` | [TsgcPDFImageRect](TsgcPDFImageRect.md) |
| `bool Selected { get; }` | `bool` |
| `string Text { get; set; }` | `string` |
| `double Width { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddPoint(double AX, double AY)` | `void` |
| `TsgcPDFImagePoint[] ArrowHead()` | [TsgcPDFImagePoint[]](TsgcPDFImagePoint.md) |
| `void Assign(TsgcPDFImageAnnotation ASource)` | `void` |
| `TsgcPDFImageRect BoundsRect()` | [TsgcPDFImageRect](TsgcPDFImageRect.md) |
| `void ClearPoints()` | `void` |
| `TsgcPDFImageAnnotation Clone()` | [TsgcPDFImageAnnotation](TsgcPDFImageAnnotation.md) |
| `bool HitTest(double AX, double AY, double ATolerance)` | `bool` |
| `void Offset(double ADX, double ADY)` | `void` |

