# TsgcRichEditCommands

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `TsgcRichEditCommandSource CommandSource { get; }` | [TsgcRichEditCommandSource](TsgcRichEditCommandSource.md) |
| `TsgcRichDocument Document { get; }` | [TsgcRichDocument](TsgcRichDocument.md) |
| `TsgcRichFindOptions FindOptions { get; set; }` | [TsgcRichFindOptions](TsgcRichFindOptions.md) |
| `string FindText { get; set; }` | `string` |
| `TsgcUISpellIgnoreOnce IgnoreOnce { get; }` | [TsgcUISpellIgnoreOnce](TsgcUISpellIgnoreOnce.md) |
| `double IndentStep { get; set; }` | `double` |
| `TsgcRichCanPasteEvent OnCanPaste { get; set; }` | [TsgcRichCanPasteEvent](TsgcRichCanPasteEvent.md) |
| `TsgcRichCheckWordEvent OnCheckWord { get; set; }` | [TsgcRichCheckWordEvent](TsgcRichCheckWordEvent.md) |
| `TsgcRichCopyEvent OnCopy { get; set; }` | [TsgcRichCopyEvent](TsgcRichCopyEvent.md) |
| `TsgcRichCommandImageEvent OnGetImage { get; set; }` | [TsgcRichCommandImageEvent](TsgcRichCommandImageEvent.md) |
| `TsgcRichCommandParamEvent OnGetParam { get; set; }` | [TsgcRichCommandParamEvent](TsgcRichCommandParamEvent.md) |
| `TsgcRichGetSuggestionsEvent OnGetSuggestions { get; set; }` | [TsgcRichGetSuggestionsEvent](TsgcRichGetSuggestionsEvent.md) |
| `TsgcRichPasteEvent OnPaste { get; set; }` | [TsgcRichPasteEvent](TsgcRichPasteEvent.md) |
| `TsgcUINotifyEvent OnSelect { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcRichEditOps Ops { get; }` | [TsgcRichEditOps](TsgcRichEditOps.md) |
| `TsgcRichCharFormat PendingFormat { get; }` | [TsgcRichCharFormat](TsgcRichCharFormat.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `string ReplaceWith { get; set; }` | `string` |
| `TsgcUISpellChecker SpellChecker { get; set; }` | [TsgcUISpellChecker](TsgcUISpellChecker.md) |

## Methods

| Method | Returns |
| --- | --- |
| `ICommand AsCommand(TsgcRichEditCommand aCommand)` | `ICommand` |
| `TsgcRichCharFormat CharFormatState(out TsgcRichCharFields aMixed)` | [TsgcRichCharFormat](TsgcRichCharFormat.md) |
| `void CheckSpelling(TsgcRichParagraph aParagraph, ref TsgcRichSpellRange[] aRanges)` | `void` |
| `bool Checked(TsgcRichEditCommand aCommand)` | `bool` |
| `void ClearPendingFormat()` | `void` |
| `void Dispose()` | `void` |
| `bool Enabled(TsgcRichEditCommand aCommand)` | `bool` |
| `bool Execute(TsgcRichEditCommand aCommand)` | `bool` |
| `bool Execute(TsgcRichEditCommand aCommand, TsgcRichCommandParam aParam)` | `bool` |
| `bool Find(string aText, TsgcRichFindOptions aOptions, out TsgcRichSelection aMatch)` | `bool` |
| `bool FindNext()` | `bool` |
| `TsgcRichCommandState GetState(TsgcRichEditCommand aCommand)` | [TsgcRichCommandState](TsgcRichCommandState.md) |
| `void GetSuggestions(string aWord, string aLanguage, IList<string> aList)` | `void` |
| `bool HasPendingFormat()` | `bool` |
| `string LanguageAt(TsgcRichParagraph aParagraph, int aOffset)` | `string` |
| `int LinkAt(TsgcRichPos aPos, out TsgcRichSelection aRange)` | `int` |
| `void NotifyStateChanged()` | `void` |
| `int ReplaceAll(string aText, string aReplace, TsgcRichFindOptions aOptions)` | `int` |
| `bool ReplaceNext()` | `bool` |
| `void ReplaceText(TsgcRichSelection aSelection, string aText)` | `void` |
| `string SelectedText()` | `string` |
| `bool SpellCheckActive()` | `bool` |
| `bool SpellRangeAt(TsgcRichPos aPos, out TsgcRichParagraph aParagraph, out TsgcRichSpellRange aRange)` | `bool` |
| `bool WordRangeAt(TsgcRichPos aPos, out int aStart, out int aLength)` | `bool` |

