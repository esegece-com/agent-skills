# TsgcCodeSearch

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `TsgcCodeBuffer Buffer { get; }` | [TsgcCodeBuffer](TsgcCodeBuffer.md) |
| `string ErrorText { get; }` | `string` |
| `TsgcCodeFindOptions Options { get; }` | [TsgcCodeFindOptions](TsgcCodeFindOptions.md) |
| `string Pattern { get; }` | `string` |
| `TsgcCodeRange Scope { get; set; }` | `TsgcCodeRange` |
| `TsgcCodeHighlighter WordChars { get; set; }` | [TsgcCodeHighlighter](TsgcCodeHighlighter.md) |
| `bool Wrapped { get; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `int CountAll(int aBudgetMs, out bool aDone)` | `int` |
| `bool FindFrom(TsgcCodePos aPos, bool aBackward, out TsgcCodeMatch aMatch)` | `bool` |
| `int IndexOfMatch(TsgcCodeMatch aMatch)` | `int` |
| `int MatchesInLine(int aLine, ref TsgcCodeMatch[] aMatches)` | `int` |
| `int ReplaceAll(string aReplace, TsgcCodeSelection aSelBefore)` | `int` |
| `bool SetPattern(string aText, TsgcCodeFindOptions aOptions)` | `bool` |

