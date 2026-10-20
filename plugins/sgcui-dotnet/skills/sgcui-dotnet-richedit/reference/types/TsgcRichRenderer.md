# TsgcRichRenderer

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `uint CaretColor { get; set; }` | `uint` |
| `TsgcRichRect CaretRect { get; set; }` | [TsgcRichRect](TsgcRichRect.md) |
| `bool CaretVisible { get; set; }` | `bool` |
| `TsgcRichRect[] CompositionRects { get; set; }` | [TsgcRichRect[]](TsgcRichRect.md) |
| `TsgcRichDocumentLayout Layout { get; }` | [TsgcRichDocumentLayout](TsgcRichDocumentLayout.md) |
| `double Scale { get; set; }` | `double` |
| `uint SelectionColor { get; set; }` | `uint` |
| `TsgcRichRect[] SelectionRects { get; set; }` | [TsgcRichRect[]](TsgcRichRect.md) |
| `bool ShowPageBreaks { get; set; }` | `bool` |
| `bool ShowSpelling { get; set; }` | `bool` |
| `TsgcRichEditCommands SpellChecker { get; set; }` | [TsgcRichEditCommands](TsgcRichEditCommands.md) |
| `bool Tagged { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void BeginArtifact(TsgcUICanvas aCanvas, TsgcUIArtifactKind aKind)` | `void` |
| `void ClearImageCache()` | `void` |
| `void CloseTags(TsgcUICanvas aCanvas)` | `void` |
| `void DrawFlow(TsgcUICanvas aCanvas, TsgcRichFlowLayout aFlow, double aX, double aY)` | `void` |
| `void DrawParagraph(TsgcUICanvas aCanvas, TsgcRichParagraphLayout aLayout, double aX, double aY, int aFirstLine, int aLastLine)` | `void` |
| `void DrawTable(TsgcUICanvas aCanvas, TsgcRichTableLayout aLayout, double aX, double aY, int aFirstRow, int aLastRow)` | `void` |
| `void EndArtifact(TsgcUICanvas aCanvas)` | `void` |
| `bool ImageOf(int aImageId, ref TsgcUIARGBBuffer aImage)` | `bool` |
| `void Paint(TsgcUICanvas aCanvas, double aOriginX, double aOriginY, double aViewTop, double aViewHeight)` | `void` |

