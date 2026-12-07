# TsgcPDFImageAnnotations

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcPDFImageAnnotation this[int AIndex] { get; }` | [TsgcPDFImageAnnotation](TsgcPDFImageAnnotation.md) |
| `int Selected { get; }` | `int` |
| `int SelectedCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `int Add(TsgcPDFImageAnnotation AAnnotation)` | `int` |
| `TsgcPDFImageAnnotation Add(TsgcPDFImageAnnotationKind AKind)` | [TsgcPDFImageAnnotation](TsgcPDFImageAnnotation.md) |
| `void BringToFront(int AIndex)` | `void` |
| `void Clear()` | `void` |
| `void ClearSelection()` | `void` |
| `void Delete(int AIndex)` | `void` |
| `int HitTest(double AX, double AY)` | `int` |
| `int HitTest(double AX, double AY, double ATolerance)` | `int` |
| `int IndexOf(TsgcPDFImageAnnotation AAnnotation)` | `int` |
| `void SendToBack(int AIndex)` | `void` |

