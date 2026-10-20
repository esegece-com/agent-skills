# TsgcPDFAnnotation

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `TsgcPDFAnnotationType AnnotType { get; }` | `TsgcPDFAnnotationType` |
| `string Author { get; set; }` | `string` |
| `double BorderWidth { get; set; }` | `double` |
| `double ColorB { get; }` | `double` |
| `double ColorG { get; }` | `double` |
| `double ColorR { get; }` | `double` |
| `string Contents { get; set; }` | `string` |
| `DateTime CreationDate { get; set; }` | `DateTime` |
| `TsgcPDFDictionary CustomEntries { get; }` | `TsgcPDFDictionary` |
| `int Flags { get; set; }` | `int` |
| `bool HasColor { get; }` | `bool` |
| `TsgcPDFAnnotation InReplyTo { get; set; }` | [TsgcPDFAnnotation](TsgcPDFAnnotation.md) |
| `DateTime ModDate { get; set; }` | `DateTime` |
| `bool Modified { get; }` | `bool` |
| `string Name { get; set; }` | `string` |
| `double Opacity { get; set; }` | `double` |
| `int PageIndex { get; set; }` | `int` |
| `TsgcPDFRect Rect { get; set; }` | [TsgcPDFRect](TsgcPDFRect.md) |
| `string ReplyType { get; set; }` | `string` |
| `TsgcPDFDictionary SourceDictionary { get; }` | `TsgcPDFDictionary` |
| `int SourceObjectNumber { get; }` | `int` |
| `int WriteObjectNumber { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `bool ChangedSinceLoad()` | `bool` |
| `TsgcPDFStream CreateAppearanceStream()` | `TsgcPDFStream` |
| `TsgcPDFDictionary CreatePDFDictionary(int APageRef)` | `TsgcPDFDictionary` |
| `bool IsReply()` | `bool` |
| `bool MergeInto(TsgcPDFDictionary ADict, int APageRef, out TsgcPDFStream ANewAppearance)` | `bool` |
| `void MoveBy(double ADX, double ADY)` | `void` |
| `void SetColor(double R, double G, double B)` | `void` |
| `void SetRect(double ALeft, double ABottom, double ARight, double ATop)` | `void` |

