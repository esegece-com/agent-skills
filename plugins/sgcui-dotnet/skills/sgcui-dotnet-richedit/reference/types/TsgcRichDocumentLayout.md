# TsgcRichDocumentLayout

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `int CacheLimit { get; set; }` | `int` |
| `TsgcRichDocument Document { get; }` | [TsgcRichDocument](TsgcRichDocument.md) |
| `int LayoutCount { get; }` | `int` |
| `TsgcRichFontRegistry Registry { get; }` | [TsgcRichFontRegistry](TsgcRichFontRegistry.md) |
| `TsgcRichFlowLayout Root { get; }` | [TsgcRichFlowLayout](TsgcRichFlowLayout.md) |
| `double Width { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void ApplyChange(object Sender, TsgcRichChange aChange)` | `void` |
| `TsgcRichRect BlockRect(TsgcRichBlock aBlock)` | [TsgcRichRect](TsgcRichRect.md) |
| `TsgcRichRect CellRect(TsgcRichTable aTable, int aRow, int aCol)` | [TsgcRichRect](TsgcRichRect.md) |
| `double Height()` | `double` |
| `bool IdleLayout(int aMilliseconds, ref double aScrollY)` | `bool` |
| `void Invalidate()` | `void` |
| `void LayoutAll()` | `void` |
| `TsgcRichRect LineRect(TsgcRichPos aPos)` | [TsgcRichRect](TsgcRichRect.md) |
| `TsgcRichParagraphLayout ParagraphLayoutOf(TsgcRichParagraph aParagraph, out double aX, out double aY)` | [TsgcRichParagraphLayout](TsgcRichParagraphLayout.md) |
| `TsgcRichPos PointToPos(double aX, double aY)` | [TsgcRichPos](TsgcRichPos.md) |
| `TsgcRichRect PosToCaretRect(TsgcRichPos aPos)` | [TsgcRichRect](TsgcRichRect.md) |
| `TsgcRichRect[] SelectionRects(TsgcRichSelection aSelection)` | [TsgcRichRect[]](TsgcRichRect.md) |
| `TsgcRichTableLayout TableLayoutOf(TsgcRichTable aTable, out double aX, out double aY)` | [TsgcRichTableLayout](TsgcRichTableLayout.md) |
| `bool VisibleRange(double aTop, double aHeight, out int aFirst, out int aLast)` | `bool` |

