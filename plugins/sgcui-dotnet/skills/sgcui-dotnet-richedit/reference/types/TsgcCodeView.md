# TsgcCodeView

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `TsgcCodePos BracketA { get; set; }` | [TsgcCodePos](TsgcCodePos.md) |
| `TsgcCodePos BracketB { get; set; }` | [TsgcCodePos](TsgcCodePos.md) |
| `TsgcCodeBuffer Buffer { get; }` | [TsgcCodeBuffer](TsgcCodeBuffer.md) |
| `bool CaretOn { get; set; }` | `bool` |
| `TsgcCodeColors Colors { get; }` | [TsgcCodeColors](TsgcCodeColors.md) |
| `string Composition { get; set; }` | `string` |
| `byte[] CompositionAttrs { get; set; }` | `byte[]` |
| `int CompositionCursor { get; set; }` | `int` |
| `TsgcCodeMatch CurrentMatch { get; set; }` | [TsgcCodeMatch](TsgcCodeMatch.md) |
| `TsgcCodeHighlightEngine Engine { get; }` | [TsgcCodeHighlightEngine](TsgcCodeHighlightEngine.md) |
| `bool Focused { get; set; }` | `bool` |
| `TsgcCodeFolding Folding { get; }` | [TsgcCodeFolding](TsgcCodeFolding.md) |
| `string FontName { get; set; }` | `string` |
| `TsgcRichFontRegistry FontRegistry { get; set; }` | [TsgcRichFontRegistry](TsgcRichFontRegistry.md) |
| `double FontSize { get; set; }` | `double` |
| `int Height { get; set; }` | `int` |
| `bool HighlightCurrentLine { get; set; }` | `bool` |
| `int HoverRegion { get; set; }` | `int` |
| `TsgcCodeTokenStyleEvent OnGetTokenStyle { get; set; }` | [TsgcCodeTokenStyleEvent](TsgcCodeTokenStyleEvent.md) |
| `TsgcUINotifyEvent OnInvalidate { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `bool Overwrite { get; set; }` | `bool` |
| `double Scale { get; set; }` | `double` |
| `double ScrollX { get; set; }` | `double` |
| `double ScrollY { get; set; }` | `double` |
| `TsgcCodeSearch Search { get; set; }` | [TsgcCodeSearch](TsgcCodeSearch.md) |
| `TsgcCodeSelection Selection { get; set; }` | [TsgcCodeSelection](TsgcCodeSelection.md) |
| `bool ShowFolding { get; set; }` | `bool` |
| `bool ShowLineNumbers { get; set; }` | `bool` |
| `bool ShowMatches { get; set; }` | `bool` |
| `bool ShowWhitespace { get; set; }` | `bool` |
| `int TabSize { get; set; }` | `int` |
| `int Width { get; set; }` | `int` |
| `double Zoom { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcUIRect CaretRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `double CellWidth()` | `double` |
| `void EnsureVisible(TsgcCodePos aPos, bool aCenter)` | `void` |
| `double FontPixels()` | `double` |
| `double GutterWidth()` | `double` |
| `TsgcCodeHit HitTest(double aX, double aY)` | [TsgcCodeHit](TsgcCodeHit.md) |
| `bool Idle(int aBudgetMs)` | `bool` |
| `double LineHeight()` | `double` |
| `void LinesChanged(int aFirst, int aOldCount, int aNewCount)` | `void` |
| `double MaxScrollX()` | `double` |
| `double MaxScrollY()` | `double` |
| `bool Monospaced()` | `bool` |
| `void Paint(TsgcUICanvas aCanvas)` | `void` |
| `void PaintCaret(TsgcUICanvas aCanvas)` | `void` |
| `bool PosToPoint(TsgcCodePos aPos, out double aX, out double aY)` | `bool` |
| `void RenderSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderTo(TsgcUICanvas aCanvas, double aScale)` | `void` |
| `TsgcUIRect RowRect(int aRow)` | [TsgcUIRect](TsgcUIRect.md) |
| `void SetBounds(int aWidth, int aHeight)` | `void` |
| `int TopRow()` | `int` |
| `void UpdateMetrics()` | `void` |
| `int VisibleRows()` | `int` |

