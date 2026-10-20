# TsgcPDFTextExtractor

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF
host: none (model, shared by every host)
delphi: TsgcPDFTextExtractor (unit sgcPDF_TextExtract)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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
| `TsgcPDFTextChar GetChar(int AIndex)` | [TsgcPDFTextChar](../types/TsgcPDFTextChar.md) |
| `int GetCharCount()` | `int` |
| `string GetCharsText()` | `string` |
| `TsgcPDFTextFragment GetFragment(int AIndex)` | [TsgcPDFTextFragment](../types/TsgcPDFTextFragment.md) |
| `int GetFragmentCount()` | `int` |
| `TsgcPDFTextRange GetLine(int AIndex)` | [TsgcPDFTextRange](../types/TsgcPDFTextRange.md) |
| `int GetLineCount()` | `int` |
| `string GetText()` | `string` |
| `string GetTextWithPositions()` | `string` |
| `TsgcPDFTextRange GetWord(int AIndex)` | [TsgcPDFTextRange](../types/TsgcPDFTextRange.md) |
| `int GetWordCount()` | `int` |

