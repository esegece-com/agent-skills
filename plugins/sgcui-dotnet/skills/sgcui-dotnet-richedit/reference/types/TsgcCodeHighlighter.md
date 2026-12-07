# TsgcCodeHighlighter

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Overview

**Unit:** sgcRichEdit_Code_Highlighter (package sgcRichEdit, also Linux64). **Namespace:** esegece.sgcRichEdit (package esegece.sgcRichEdit).

The abstract base class of the code editor highlighters. A highlighter tokenizes one line at a time: it receives the line and the Integer lexer state at its start and returns the tokens of the line (0 based columns, in order, without overlaps; the gaps are plain text) and a `TsgcCodeLineInfo` with the state at the end of the line and the fold marks. It also describes the language facts used by editing. A highlighter instance keeps scratch data while it tokenizes, so one instance serves one thread. See Code Highlighting for an example.

### Members

| Member | Description |
| --- | --- |
| DoTokenize(aLine, aLength, aState, aTokens, aInfo) | Protected, abstract. Tokenizes the first aLength characters of aLine (1 based in Delphi, 0 based in .NET). aInfo.EndState is preset to aState. |
| FoldOpen(aInfo, aKind), FoldClose(aInfo, aIndex) | Protected. Report a fold delimiter; aIndex is the index of the first character of the close. |
| FirstColumn | Protected. The index of the first character that is not a space or a tab, valid inside DoTokenize. |
| LanguageName | The registry key (JSON, SQL, Pascal, CSharp, JavaScript, XML, Markdown). A class function in Delphi, a property in .NET. |
| DisplayName | The name shown to the user, C# for CSharp, else LanguageName. |
| FileExtensions | The extensions, for example '.pas;.dpr'. |
| InitialState | The state at the start of the text. Default 0. |
| Tokenize(aLine, aState, aTokens, aInfo) | Public entry point: applies the column cap and calls DoTokenize. |
| LineComment, BlockCommentStart, BlockCommentEnd | The comment syntax used by toggle comment. Empty when the language has none. |
| BracketPairs | The bracket pairs for matching, default '()[]{}'. |
| CaseSensitive | Default True. |
| IsWordChar(aChar) | The word characters for whole word search, word navigation and double click. |
| IndentsAfter(aLine, aTokens) | True when Enter after this line adds one indent level (IndentMode cxiSmart). |
| OutdentsOn(aChar) | True when this character, typed as the first non blank character of a line, removes one level. |

### Related types

| Type | Description |
| --- | --- |
| TsgcCodeTokenList | The tokens of one line: Add(aStart, aLength, aKind) (joins a token with the previous one of the same kind that touches it), Clear, Count, Items[aIndex], KindAt(aCol), IndexAt(aCol). |
| TsgcCodeToken | Start (0 based column), Length and Kind (TsgcCodeTokenKind). |
| TsgcCodeLineInfo | EndState, FoldOpens (opens left unmatched at the end of the line), FoldCloses (closes met before any open of the line), FoldKind (kind of the last unmatched open) and CloseAtStart (the first unmatched close starts at the first non blank character). |
| TsgcCodeKeywords | A keyword table: Create(aCaseSensitive), AddWords(aWords) with space separated words, Contains(aLine, aStart, aLength) without allocating a substring. |
| TsgcCodePlainHighlighter | Plain text: one cxtText token per line, no folds. LanguageName is empty and it is never registered. |
| TsgcCodeHighlightEngine | Keeps the per line states of a buffer up to date (Controller.Engine): RescanFrom, ScanSlice, EnsureState, TokenizeLine, ValidLines, Complete. |

### Built in classes

TsgcCodeHighlighterJSON, TsgcCodeHighlighterXML and TsgcCodeHighlighterMarkdown (unit sgcRichEdit_Code_HL_Markup); TsgcCodeHighlighterPascal, TsgcCodeHighlighterSQL, TsgcCodeHighlighterCSharp and TsgcCodeHighlighterJavaScript (unit sgcRichEdit_Code_HL_Lang). The same class names are used in .NET.

### Registry

Delphi: `sgcRegisterCodeHighlighter`, `sgcUnregisterCodeHighlighter`, `sgcFindCodeHighlighter`, `sgcCodeHighlighterForFile`, `sgcCodeHighlighterCount` and `sgcCodeHighlighterClass`. .NET: the static class `TsgcCodeHighlighters` with `Register(Type)`, `Register<T>()`, `Unregister`, `Find`, `ForFile`, `Count` and `Item`. See Code Highlighting.

### Example

```csharp
using esegece.sgcRichEdit;

// fill a combo box with the registered languages
cboLanguage.Items.Add("");
for (int i = 0; i < TsgcCodeHighlighters.Count; i++)
{
    TsgcCodeHighlighter vHighlighter = (TsgcCodeHighlighter)Activator.CreateInstance(TsgcCodeHighlighters.Item(i));
    cboLanguage.Items.Add(vHighlighter.LanguageName);
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string BlockCommentEnd { get; }` | `string` | The comment syntax used by toggle comment. Empty when the language has none. |
| `string BlockCommentStart { get; }` | `string` | The comment syntax used by toggle comment. Empty when the language has none. |
| `string BracketPairs { get; }` | `string` | The bracket pairs for matching, default '()[]{}'. |
| `bool CaseSensitive { get; }` | `bool` | Default True. |
| `string DisplayName { get; }` | `string` | The name shown to the user, C# for CSharp, else LanguageName. |
| `string FileExtensions { get; }` | `string` | The extensions, for example '.pas;.dpr'. |
| `int InitialState { get; }` | `int` | The state at the start of the text. Default 0. |
| `string LanguageName { get; }` | `string` | The registry key (JSON, SQL, Pascal, CSharp, JavaScript, XML, Markdown). A class function in Delphi, a property in .NET. |
| `string LineComment { get; }` | `string` | The comment syntax used by toggle comment. Empty when the language has none. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool IndentsAfter(string aLine, TsgcCodeTokenList aTokens)` | `bool` | True when Enter after this line adds one indent level (IndentMode cxiSmart). |
| `bool IsWordChar(char aChar)` | `bool` | The word characters for whole word search, word navigation and double click. |
| `bool OutdentsOn(char aChar)` | `bool` | True when this character, typed as the first non blank character of a line, removes one level. |
| `void Tokenize(string aLine, int aState, TsgcCodeTokenList aTokens, out TsgcCodeLineInfo aInfo)` | `void` | Public entry point: applies the column cap and calls DoTokenize. |

