# TsgcPDFStructElement

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `string ActualText { get; set; }` | `string` |
| `string Alt { get; set; }` | `string` |
| `int ColSpan { get; set; }` | `int` |
| `int ElementCount { get; }` | `int` |
| `string Expansion { get; set; }` | `string` |
| `TsgcStringList Headers { get; }` | [TsgcStringList](TsgcStringList.md) |
| `string ID { get; set; }` | `string` |
| `string Lang { get; set; }` | `string` |
| `string ListNumbering { get; set; }` | `string` |
| `TsgcPDFStructElement Parent { get; }` | [TsgcPDFStructElement](TsgcPDFStructElement.md) |
| `int RowSpan { get; set; }` | `int` |
| `TsgcPDFTableScope Scope { get; set; }` | `TsgcPDFTableScope` |
| `TsgcPDFStructType StructType { get; }` | [TsgcPDFStructType](TsgcPDFStructType.md) |
| `string Title { get; set; }` | `string` |
| `string TypeName { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddAnnotation(object AAnnotation)` | `void` |
| `TsgcPDFStructElement Elements(int AIndex)` | [TsgcPDFStructElement](TsgcPDFStructElement.md) |
| `void SetBBox(double ALeft, double ABottom, double ARight, double ATop)` | `void` |

