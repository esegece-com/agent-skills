# TsgcPDFTextExtractor

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `bool IncludeAnnotations { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `int CharAt(double AX, double AY, double ATolerance)` | `int` |
| `void Extract()` | `void` |
| `bool FindText(string ASearchText, bool ACaseSensitive)` | `bool` |
| `TsgcPDFTextChar GetChar(int AIndex)` | `TsgcPDFTextChar` |
| `int GetCharCount()` | `int` |
| `string GetCharsText()` | `string` |
| `TsgcPDFTextFragment GetFragment(int AIndex)` | `TsgcPDFTextFragment` |
| `int GetFragmentCount()` | `int` |
| `TsgcPDFTextRange GetLine(int AIndex)` | `TsgcPDFTextRange` |
| `int GetLineCount()` | `int` |
| `string GetText()` | `string` |
| `string GetTextWithPositions()` | `string` |
| `TsgcPDFTextRange GetWord(int AIndex)` | `TsgcPDFTextRange` |
| `int GetWordCount()` | `int` |

