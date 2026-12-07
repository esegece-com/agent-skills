# TsgcCodeEditController

kind: class
unit: sgcRichEdit_Code_Editor

## Properties

| Delphi | Type |
| --- | --- |
| `Buffer: TsgcCodeBuffer (read-only)` | [TsgcCodeBuffer](./TsgcCodeBuffer.md) |
| `Engine: TsgcCodeHighlightEngine (read-only)` | [TsgcCodeHighlightEngine](./TsgcCodeHighlightEngine.md) |
| `Folding: TsgcCodeFolding (read-only)` | [TsgcCodeFolding](./TsgcCodeFolding.md) |
| `Search: TsgcCodeSearch (read-only)` | [TsgcCodeSearch](./TsgcCodeSearch.md) |
| `Find: TsgcCodeFindController (read-only)` | [TsgcCodeFindController](./TsgcCodeFindController.md) |
| `Language: string` | `string` |
| `Highlighter: TsgcCodeHighlighter (read-only)` | [TsgcCodeHighlighter](./TsgcCodeHighlighter.md) |
| `ReadOnly: Boolean` | `Boolean` |
| `TabSize: Integer` | `Integer` |
| `InsertSpaces: Boolean` | `Boolean` |
| `IndentMode: TsgcCodeIndentMode` | [TsgcCodeIndentMode](./TsgcCodeIndentMode.md) |
| `Overwrite: Boolean` | `Boolean` |
| `MatchBrackets: Boolean` | `Boolean` |
| `WantTabs: Boolean` | `Boolean` |
| `PageRows: Integer` | `Integer` |
| `Selection: TsgcCodeSelection (read-only)` | [TsgcCodeSelection](./TsgcCodeSelection.md) |
| `CaretPos: TsgcCodePos (read-only)` | [TsgcCodePos](./TsgcCodePos.md) |
| `Composing: Boolean (read-only)` | `Boolean` |
| `CompositionText: TsgcCodeString (read-only)` | `TsgcCodeString` |
| `CompositionAttrs: TsgcRichBytes (read-only)` | `TsgcRichBytes` |
| `CompositionCursor: Integer (read-only)` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TsgcCodeChangeEvent` | [TsgcCodeChangeEvent](./TsgcCodeChangeEvent.md) |
| `OnCopy: TsgcCodeCopyEvent` | [TsgcCodeCopyEvent](./TsgcCodeCopyEvent.md) |
| `OnPaste: TsgcCodePasteEvent` | [TsgcCodePasteEvent](./TsgcCodePasteEvent.md) |
| `OnCanPaste: TsgcCodeCanPasteEvent` | [TsgcCodeCanPasteEvent](./TsgcCodeCanPasteEvent.md) |
| `OnScrollRequest: TsgcCodeScrollRequestEvent` | [TsgcCodeScrollRequestEvent](./TsgcCodeScrollRequestEvent.md) |
| `OnFindBar: TsgcCodeFindBarEvent` | [TsgcCodeFindBarEvent](./TsgcCodeFindBarEvent.md) |
| `OnAnnounce: TsgcCodeAnnounceEvent` | [TsgcCodeAnnounceEvent](./TsgcCodeAnnounceEvent.md) |

## Methods

```pascal
procedure SetHighlighter(aHighlighter: TsgcCodeHighlighter; aOwned: Boolean);
procedure SetSelection(const aAnchor, aCaret: TsgcCodePos; aScroll: Boolean = True);
function HasSelection: Boolean;
function SelText: TsgcCodeString;
procedure SelectAll;
procedure SelectWord(const aPos: TsgcCodePos);
procedure SelectLines(aFirst, aLast: Integer);
procedure MoveCaret(aMove: TsgcCodeCaretMove; aExtend: Boolean);
function BracketPair(out aBracket, aMatch: TsgcCodePos): Boolean;
procedure InsertText(const aText: TsgcCodeString);
procedure TypeChar(aChar: WideChar);
procedure NewLine;
procedure DeleteBack(aWord: Boolean);
procedure DeleteForward(aWord: Boolean);
procedure DeleteSelection;
procedure Indent;
procedure Outdent;
procedure ToggleComment;
procedure MoveLines(aDelta: Integer);
procedure Undo;
procedure Redo;
function CanUndo: Boolean;
function CanRedo: Boolean;
procedure BeginUpdate;
procedure EndUpdate;
procedure Cut;
procedure Copy;
procedure Paste;
procedure BeginComposition;
procedure UpdateComposition(const aText: TsgcCodeString; const aAttrs: TsgcRichBytes; aCursor: Integer);
procedure CommitComposition(const aText: TsgcCodeString);
procedure CancelComposition;
function KeyDown(aKey: Word; aShift: TsgcCodeShiftState): Boolean;
function KeyChar(aChar: WideChar): Boolean;
procedure BindKey(aKey: Word; aShift: TsgcCodeShiftState; aCommand: TsgcCodeCommand);
procedure UnbindKey(aKey: Word; aShift: TsgcCodeShiftState);
procedure ResetKeys;
function KeyOfCommand(aCommand: TsgcCodeCommand; out aKey: Word; out aShift: TsgcCodeShiftState): Boolean;
procedure MouseDown(aButton: TsgcCodeMouseButton; aShift: TsgcCodeShiftState; aPart: TsgcCodeHitPart; const aPos: TsgcCodePos; aLine, aClickCount: Integer);
procedure MouseMove(aPart: TsgcCodeHitPart; const aPos: TsgcCodePos; aLine: Integer; aDragging: Boolean);
procedure MouseUp(aButton: TsgcCodeMouseButton);
function CursorAt(aPart: TsgcCodeHitPart): TsgcCodeCursorShape;
function ExecuteCommand(aCommand: TsgcCodeCommand): Boolean;
function CommandEnabled(aCommand: TsgcCodeCommand): Boolean;
procedure GoToLine(aLine: Integer; aCol: Integer = -1);
function Idle(aBudgetMs: Integer): Boolean;
```

