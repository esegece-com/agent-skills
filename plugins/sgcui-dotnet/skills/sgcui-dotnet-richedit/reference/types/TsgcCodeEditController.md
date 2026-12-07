# TsgcCodeEditController

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `TsgcCodeBuffer Buffer { get; }` | [TsgcCodeBuffer](TsgcCodeBuffer.md) |
| `TsgcCodePos CaretPos { get; }` | [TsgcCodePos](TsgcCodePos.md) |
| `bool Composing { get; }` | `bool` |
| `byte[] CompositionAttrs { get; }` | `byte[]` |
| `int CompositionCursor { get; }` | `int` |
| `string CompositionText { get; }` | `string` |
| `TsgcCodeHighlightEngine Engine { get; }` | [TsgcCodeHighlightEngine](TsgcCodeHighlightEngine.md) |
| `TsgcCodeFindController Find { get; }` | [TsgcCodeFindController](TsgcCodeFindController.md) |
| `TsgcCodeFolding Folding { get; }` | [TsgcCodeFolding](TsgcCodeFolding.md) |
| `TsgcCodeHighlighter Highlighter { get; }` | [TsgcCodeHighlighter](TsgcCodeHighlighter.md) |
| `TsgcCodeIndentMode IndentMode { get; set; }` | [TsgcCodeIndentMode](TsgcCodeIndentMode.md) |
| `bool InsertSpaces { get; set; }` | `bool` |
| `string Language { get; set; }` | `string` |
| `bool MatchBrackets { get; set; }` | `bool` |
| `TsgcCodeAnnounceEvent OnAnnounce { get; set; }` | [TsgcCodeAnnounceEvent](TsgcCodeAnnounceEvent.md) |
| `TsgcCodeCanPasteEvent OnCanPaste { get; set; }` | [TsgcCodeCanPasteEvent](TsgcCodeCanPasteEvent.md) |
| `TsgcCodeChangeEvent OnChange { get; set; }` | [TsgcCodeChangeEvent](TsgcCodeChangeEvent.md) |
| `TsgcCodeCopyEvent OnCopy { get; set; }` | [TsgcCodeCopyEvent](TsgcCodeCopyEvent.md) |
| `TsgcCodeFindBarEvent OnFindBar { get; set; }` | [TsgcCodeFindBarEvent](TsgcCodeFindBarEvent.md) |
| `TsgcCodePasteEvent OnPaste { get; set; }` | [TsgcCodePasteEvent](TsgcCodePasteEvent.md) |
| `TsgcCodeScrollRequestEvent OnScrollRequest { get; set; }` | [TsgcCodeScrollRequestEvent](TsgcCodeScrollRequestEvent.md) |
| `bool Overwrite { get; set; }` | `bool` |
| `int PageRows { get; set; }` | `int` |
| `bool ReadOnly { get; set; }` | `bool` |
| `TsgcCodeSearch Search { get; }` | [TsgcCodeSearch](TsgcCodeSearch.md) |
| `TsgcCodeSelection Selection { get; }` | [TsgcCodeSelection](TsgcCodeSelection.md) |
| `int TabSize { get; set; }` | `int` |
| `bool WantTabs { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void BeginComposition()` | `void` |
| `void BeginUpdate()` | `void` |
| `void BindKey(int aKey, TsgcCodeShiftState aShift, TsgcCodeCommand aCommand)` | `void` |
| `bool BracketPair(out TsgcCodePos aBracket, out TsgcCodePos aMatch)` | `bool` |
| `bool CanRedo()` | `bool` |
| `bool CanUndo()` | `bool` |
| `void CancelComposition()` | `void` |
| `bool CommandEnabled(TsgcCodeCommand aCommand)` | `bool` |
| `void CommitComposition(string aText)` | `void` |
| `void Copy()` | `void` |
| `TsgcCodeCursorShape CursorAt(TsgcCodeHitPart aPart)` | [TsgcCodeCursorShape](TsgcCodeCursorShape.md) |
| `void Cut()` | `void` |
| `void DeleteBack(bool aWord)` | `void` |
| `void DeleteForward(bool aWord)` | `void` |
| `void DeleteSelection()` | `void` |
| `void Dispose()` | `void` |
| `void EndUpdate()` | `void` |
| `bool ExecuteCommand(TsgcCodeCommand aCommand)` | `bool` |
| `void GoToLine(int aLine, int aCol)` | `void` |
| `bool HasSelection()` | `bool` |
| `bool Idle(int aBudgetMs)` | `bool` |
| `void Indent()` | `void` |
| `void InsertText(string aText)` | `void` |
| `bool KeyChar(char aChar)` | `bool` |
| `bool KeyDown(int aKey, TsgcCodeShiftState aShift)` | `bool` |
| `bool KeyOfCommand(TsgcCodeCommand aCommand, out int aKey, out TsgcCodeShiftState aShift)` | `bool` |
| `void MouseDown(TsgcCodeMouseButton aButton, TsgcCodeShiftState aShift, TsgcCodeHitPart aPart, TsgcCodePos aPos, int aLine, int aClickCount)` | `void` |
| `void MouseMove(TsgcCodeHitPart aPart, TsgcCodePos aPos, int aLine, bool aDragging)` | `void` |
| `void MouseUp(TsgcCodeMouseButton aButton)` | `void` |
| `void MoveCaret(TsgcCodeCaretMove aMove, bool aExtend)` | `void` |
| `void MoveLines(int aDelta)` | `void` |
| `void NewLine()` | `void` |
| `void Outdent()` | `void` |
| `void Paste()` | `void` |
| `void Redo()` | `void` |
| `void ResetKeys()` | `void` |
| `string SelText()` | `string` |
| `void SelectAll()` | `void` |
| `void SelectLines(int aFirst, int aLast)` | `void` |
| `void SelectWord(TsgcCodePos aPos)` | `void` |
| `void SetHighlighter(TsgcCodeHighlighter aHighlighter, bool aOwned)` | `void` |
| `void SetSelection(TsgcCodePos aAnchor, TsgcCodePos aCaret, bool aScroll)` | `void` |
| `void ToggleComment()` | `void` |
| `void TypeChar(char aChar)` | `void` |
| `void UnbindKey(int aKey, TsgcCodeShiftState aShift)` | `void` |
| `void Undo()` | `void` |
| `void UpdateComposition(string aText, byte[] aAttrs, int aCursor)` | `void` |

