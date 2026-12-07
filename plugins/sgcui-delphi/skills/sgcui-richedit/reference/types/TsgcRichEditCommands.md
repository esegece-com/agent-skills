# TsgcRichEditCommands

kind: class
unit: sgcRichEdit_Commands

## Properties

| Delphi | Type |
| --- | --- |
| `Ops: TsgcRichEditOps (read-only)` | [TsgcRichEditOps](./TsgcRichEditOps.md) |
| `Document: TsgcRichDocument (read-only)` | [TsgcRichDocument](./TsgcRichDocument.md) |
| `CommandSource: TsgcRichEditCommandSource (read-only)` | [TsgcRichEditCommandSource](./TsgcRichEditCommandSource.md) |
| `PendingFormat: TsgcRichCharFormat (read-only)` | [TsgcRichCharFormat](./TsgcRichCharFormat.md) |
| `ReadOnly: Boolean` | `Boolean` |
| `IndentStep: Double` | `Double` |
| `FindText: TsgcRichString` | `TsgcRichString` |
| `ReplaceWith: TsgcRichString` | `TsgcRichString` |
| `FindOptions: TsgcRichFindOptions` | `TsgcRichFindOptions` |
| `SpellChecker: TsgcUISpellChecker` | [TsgcUISpellChecker](./TsgcUISpellChecker.md) |
| `IgnoreOnce: TsgcUISpellIgnoreOnce (read-only)` | [TsgcUISpellIgnoreOnce](./TsgcUISpellIgnoreOnce.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnGetParam: TsgcRichCommandParamEvent` | [TsgcRichCommandParamEvent](./TsgcRichCommandParamEvent.md) |
| `OnGetImage: TsgcRichCommandImageEvent` | [TsgcRichCommandImageEvent](./TsgcRichCommandImageEvent.md) |
| `OnCopy: TsgcRichCopyEvent` | [TsgcRichCopyEvent](./TsgcRichCopyEvent.md) |
| `OnPaste: TsgcRichPasteEvent` | [TsgcRichPasteEvent](./TsgcRichPasteEvent.md) |
| `OnCanPaste: TsgcRichCanPasteEvent` | [TsgcRichCanPasteEvent](./TsgcRichCanPasteEvent.md) |
| `OnCheckWord: TsgcRichCheckWordEvent` | [TsgcRichCheckWordEvent](./TsgcRichCheckWordEvent.md) |
| `OnGetSuggestions: TsgcRichGetSuggestionsEvent` | [TsgcRichGetSuggestionsEvent](./TsgcRichGetSuggestionsEvent.md) |
| `OnSelect: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function Execute(aCommand: TsgcRichEditCommand): Boolean;
function Execute(aCommand: TsgcRichEditCommand; const aParam: TsgcRichCommandParam): Boolean;
function GetState(aCommand: TsgcRichEditCommand): TsgcRichCommandState;
function Enabled(aCommand: TsgcRichEditCommand): Boolean;
function Checked(aCommand: TsgcRichEditCommand): Boolean;
function CharFormatState(out aMixed: TsgcRichCharFields): TsgcRichCharFormat;
function SelectedText: TsgcRichString;
function WordRangeAt(const aPos: TsgcRichPos; out aStart, aLength: Integer): Boolean;
function LinkAt(const aPos: TsgcRichPos; out aRange: TsgcRichSelection): Integer;
function HasPendingFormat: Boolean;
procedure ClearPendingFormat;
function Find(const aText: TsgcRichString; aOptions: TsgcRichFindOptions; out aMatch: TsgcRichSelection): Boolean;
function FindNext: Boolean;
function ReplaceNext: Boolean;
function ReplaceAll(const aText, aReplace: TsgcRichString; aOptions: TsgcRichFindOptions): Integer;
procedure ReplaceText(const aSelection: TsgcRichSelection; const aText: TsgcRichString);
function SpellCheckActive: Boolean;
procedure CheckSpelling(aParagraph: TsgcRichParagraph; var aRanges: TsgcRichSpellRanges);
function LanguageAt(aParagraph: TsgcRichParagraph; aOffset: Integer): string;
procedure GetSuggestions(const aWord: TsgcRichString; const aLanguage: string; aList: TStrings);
function SpellRangeAt(const aPos: TsgcRichPos; out aRange: TsgcRichSpellRange): Boolean;
```

