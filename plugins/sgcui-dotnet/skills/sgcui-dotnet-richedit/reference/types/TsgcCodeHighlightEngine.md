# TsgcCodeHighlightEngine

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `TsgcCodeBuffer Buffer { get; }` | [TsgcCodeBuffer](TsgcCodeBuffer.md) |
| `TsgcCodeHighlighter Highlighter { get; set; }` | [TsgcCodeHighlighter](TsgcCodeHighlighter.md) |
| `TsgcCodeLinesChangeEvent OnStatesChanged { get; set; }` | `TsgcCodeLinesChangeEvent` |

## Methods

| Method | Returns |
| --- | --- |
| `bool Complete()` | `bool` |
| `void EnsureState(int aLine)` | `void` |
| `void LinesChanged(int aFirst, int aOldCount, int aNewCount)` | `void` |
| `int RescanFrom(int aLine, int aMaxLines)` | `int` |
| `bool ScanSlice(int aBudgetMs)` | `bool` |
| `void TokenizeLine(int aLine, TsgcCodeTokenList aTokens)` | `void` |
| `int ValidLines()` | `int` |

