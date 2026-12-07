# TsgcCodeHighlighter

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `string BlockCommentEnd { get; }` | `string` |
| `string BlockCommentStart { get; }` | `string` |
| `string BracketPairs { get; }` | `string` |
| `bool CaseSensitive { get; }` | `bool` |
| `string DisplayName { get; }` | `string` |
| `string FileExtensions { get; }` | `string` |
| `int InitialState { get; }` | `int` |
| `string LanguageName { get; }` | `string` |
| `string LineComment { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `bool IndentsAfter(string aLine, TsgcCodeTokenList aTokens)` | `bool` |
| `bool IsWordChar(char aChar)` | `bool` |
| `bool OutdentsOn(char aChar)` | `bool` |
| `void Tokenize(string aLine, int aState, TsgcCodeTokenList aTokens, out TsgcCodeLineInfo aInfo)` | `void` |

