# TsgcCodeHighlighter

kind: class
unit: sgcRichEdit_Code_Highlighter

## Overview

**Unit:** sgcRichEdit_Code_Highlighter (package sgcRichEdit, also Linux64). **Namespace:** esegece.sgcRichEdit (package esegece.sgcRichEdit).

The abstract base class of the code editor highlighters. A highlighter tokenizes one line at a time: it receives the line and the Integer lexer state at its start and returns the tokens of the line (0 based columns, in order, without overlaps; the gaps are plain text) and a `TsgcCodeLineInfo` with the state at the end of the line and the fold marks. It also describes the language facts used by editing. A highlighter instance keeps scratch data while it tokenizes, so one instance serves one thread. See Code Highlighting for an example.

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

```pascal
uses
  sgcRichEdit_Code_Highlighter;

// fill a combo box with the registered languages
procedure TfrmMain.FormCreate(Sender: TObject);
var
  i: Integer;
begin
  cboLanguage.Items.Add('');
  for i := 0 to sgcCodeHighlighterCount - 1 do
    cboLanguage.Items.Add(sgcCodeHighlighterClass(i).LanguageName);
end;
```

```cpp
#include "sgcRichEdit_Code_Highlighter.hpp"

// fill a combo box with the registered languages
void __fastcall TfrmMain::FormCreate(TObject *Sender)
{
  cboLanguage->Items->Add("");
  for (int i = 0; i < sgcCodeHighlighterCount(); i++)
    cboLanguage->Items->Add(sgcCodeHighlighterClass(i)->LanguageName());
}
```

## Methods

```pascal
class function LanguageName: string;
class function DisplayName: string;
class function FileExtensions: string;
function InitialState: Integer;
procedure Tokenize(const aLine: TsgcCodeString; aState: Integer; aTokens: TsgcCodeTokenList; var aInfo: TsgcCodeLineInfo);
function LineComment: string;
function BlockCommentStart: string;
function BlockCommentEnd: string;
function BracketPairs: string;
function CaseSensitive: Boolean;
function IsWordChar(aChar: WideChar): Boolean;
function IndentsAfter(const aLine: TsgcCodeString; aTokens: TsgcCodeTokenList): Boolean;
function OutdentsOn(aChar: WideChar): Boolean;
```

| Methods | Description |
| --- | --- |
| `LanguageName` | The registry key (JSON, SQL, Pascal, CSharp, JavaScript, XML, Markdown). A class function in Delphi, a property in .NET. |
| `DisplayName` | The name shown to the user, C# for CSharp, else LanguageName. |
| `FileExtensions` | The extensions, for example '.pas;.dpr'. |
| `InitialState` | The state at the start of the text. Default 0. |
| `Tokenize` | Public entry point: applies the column cap and calls DoTokenize. |
| `LineComment` | The comment syntax used by toggle comment. Empty when the language has none. |
| `BlockCommentStart` | The comment syntax used by toggle comment. Empty when the language has none. |
| `BlockCommentEnd` | The comment syntax used by toggle comment. Empty when the language has none. |
| `BracketPairs` | The bracket pairs for matching, default '()[]{}'. |
| `CaseSensitive` | Default True. |
| `IsWordChar` | The word characters for whole word search, word navigation and double click. |
| `IndentsAfter` | True when Enter after this line adds one indent level (IndentMode cxiSmart). |
| `OutdentsOn` | True when this character, typed as the first non blank character of a line, removes one level. |

## Method details

### LanguageName

The registry key (JSON, SQL, Pascal, CSharp, JavaScript, XML, Markdown). A class function in Delphi, a property in .NET.

```pascal
class function LanguageName: string;
```

```cpp
static UnicodeString __fastcall LanguageName();
```

### DisplayName

The name shown to the user, C# for CSharp, else LanguageName.

```pascal
class function DisplayName: string;
```

```cpp
static UnicodeString __fastcall DisplayName();
```

### FileExtensions

The extensions, for example '.pas;.dpr'.

```pascal
class function FileExtensions: string;
```

```cpp
static UnicodeString __fastcall FileExtensions();
```

### InitialState

The state at the start of the text. Default 0.

```pascal
function InitialState: Integer;
```

```cpp
int __fastcall InitialState();
```

### Tokenize

Public entry point: applies the column cap and calls DoTokenize.

```pascal
procedure Tokenize(const aLine: TsgcCodeString; aState: Integer; aTokens: TsgcCodeTokenList; var aInfo: TsgcCodeLineInfo);
```

```cpp
void __fastcall Tokenize(const TsgcCodeString aLine, int aState, TsgcCodeTokenList * aTokens, TsgcCodeLineInfo &aInfo);
```

### LineComment

The comment syntax used by toggle comment. Empty when the language has none.

```pascal
function LineComment: string;
```

```cpp
UnicodeString __fastcall LineComment();
```

### BlockCommentStart

The comment syntax used by toggle comment. Empty when the language has none.

```pascal
function BlockCommentStart: string;
```

```cpp
UnicodeString __fastcall BlockCommentStart();
```

### BlockCommentEnd

The comment syntax used by toggle comment. Empty when the language has none.

```pascal
function BlockCommentEnd: string;
```

```cpp
UnicodeString __fastcall BlockCommentEnd();
```

### BracketPairs

The bracket pairs for matching, default '()[]{}'.

```pascal
function BracketPairs: string;
```

```cpp
UnicodeString __fastcall BracketPairs();
```

### CaseSensitive

Default True.

```pascal
function CaseSensitive: Boolean;
```

```cpp
bool __fastcall CaseSensitive();
```

### IsWordChar

The word characters for whole word search, word navigation and double click.

```pascal
function IsWordChar(aChar: WideChar): Boolean;
```

```cpp
bool __fastcall IsWordChar(wchar_t aChar);
```

### IndentsAfter

True when Enter after this line adds one indent level (IndentMode cxiSmart).

```pascal
function IndentsAfter(const aLine: TsgcCodeString; aTokens: TsgcCodeTokenList): Boolean;
```

```cpp
bool __fastcall IndentsAfter(const TsgcCodeString aLine, TsgcCodeTokenList * aTokens);
```

### OutdentsOn

True when this character, typed as the first non blank character of a line, removes one level.

```pascal
function OutdentsOn(aChar: WideChar): Boolean;
```

```cpp
bool __fastcall OutdentsOn(wchar_t aChar);
```

