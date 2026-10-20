# TsgcPDFHighlightAnnotation

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `TsgcPDFAnnotationType AnnotType { get; }` | [TsgcPDFAnnotationType](TsgcPDFAnnotationType.md) |
| `string Author { get; set; }` | `string` |
| `double BorderWidth { get; set; }` | `double` |
| `double ColorB { get; }` | `double` |
| `double ColorG { get; }` | `double` |
| `double ColorR { get; }` | `double` |
| `string Contents { get; set; }` | `string` |
| `DateTime CreationDate { get; set; }` | `DateTime` |
| `TsgcPDFDictionary CustomEntries { get; }` | [TsgcPDFDictionary](TsgcPDFDictionary.md) |
| `int Flags { get; set; }` | `int` |
| `bool HasColor { get; }` | `bool` |
| `TsgcPDFAnnotation InReplyTo { get; set; }` | [TsgcPDFAnnotation](TsgcPDFAnnotation.md) |
| `DateTime ModDate { get; set; }` | `DateTime` |
| `bool Modified { get; }` | `bool` |
| `string Name { get; set; }` | `string` |
| `double Opacity { get; set; }` | `double` |
| `int PageIndex { get; set; }` | `int` |
| `int QuadCount { get; }` | `int` |
| `TsgcPDFRect Rect { get; set; }` | [TsgcPDFRect](TsgcPDFRect.md) |
| `string ReplyType { get; set; }` | `string` |
| `TsgcPDFDictionary SourceDictionary { get; }` | [TsgcPDFDictionary](TsgcPDFDictionary.md) |
| `int SourceObjectNumber { get; }` | `int` |
| `int WriteObjectNumber { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddQuadrilateral(double X1, double Y1, double X2, double Y2, double X3, double Y3, double X4, double Y4)` | `void` |
| `bool ChangedSinceLoad()` | `bool` |
| `TsgcPDFStream CreateAppearanceStream()` | [TsgcPDFStream](TsgcPDFStream.md) |
| `TsgcPDFDictionary CreatePDFDictionary(int APageRef)` | [TsgcPDFDictionary](TsgcPDFDictionary.md) |
| `bool IsReply()` | `bool` |
| `bool MergeInto(TsgcPDFDictionary ADict, int APageRef, out TsgcPDFStream ANewAppearance)` | `bool` |
| `void MoveBy(double ADX, double ADY)` | `void` |
| `double QuadPoint(int AIndex)` | `double` |
| `void SetColor(double R, double G, double B)` | `void` |
| `void SetRect(double ALeft, double ABottom, double ARight, double ATop)` | `void` |

