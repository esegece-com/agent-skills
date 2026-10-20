# TsgcRichParagraphLayout

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `int BaseLevel { get; }` | `int` |
| `double Height { get; }` | `double` |
| `int LineCount { get; }` | `int` |
| `TsgcRichLayoutItem Marker { get; }` | `TsgcRichLayoutItem` |
| `TsgcRichParaFormat ParaFormat { get; }` | [TsgcRichParaFormat](TsgcRichParaFormat.md) |
| `TsgcRichParagraph Paragraph { get; }` | [TsgcRichParagraph](TsgcRichParagraph.md) |
| `TsgcRichFontRegistry Registry { get; }` | [TsgcRichFontRegistry](TsgcRichFontRegistry.md) |
| `int Version { get; }` | `int` |
| `double Width { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `void Extents(TsgcRichParagraph aParagraph, out double aMinWidth, out double aMaxWidth)` | `void` |
| `TsgcRichLayoutLine GetLine(int aIndex)` | `TsgcRichLayoutLine` |
| `bool IsCurrent(double aWidth)` | `bool` |
| `void Layout(TsgcRichParagraph aParagraph, double aWidth)` | `void` |
| `int LineAtY(double aY)` | `int` |
| `int LineOf(int aOffset, bool aUpstream)` | `int` |

