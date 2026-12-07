# TsgcPDFSignatureStroke

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `TsgcPDFSignatureRect Bounds { get; }` | [TsgcPDFSignatureRect](TsgcPDFSignatureRect.md) |
| `int Count { get; }` | `int` |
| `TsgcPDFSignaturePoint this[int AIndex] { get; }` | `TsgcPDFSignaturePoint` |

## Methods

| Method | Returns |
| --- | --- |
| `void Add(TsgcPDFSignaturePoint APoint)` | `void` |
| `void Add(double X, double Y, double APressure, uint ATime)` | `void` |
| `void Clear()` | `void` |
| `TsgcPDFSignatureStroke Clone()` | [TsgcPDFSignatureStroke](TsgcPDFSignatureStroke.md) |
| `TsgcPDFSignaturePoint GetPoint(int AIndex)` | `TsgcPDFSignaturePoint` |

