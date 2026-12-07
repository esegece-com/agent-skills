# TsgcVCLCodeEdit

unit: sgcRichEdit_Code_VCL

Add `sgcRichEdit_Code_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcRichEdit_Code_VCL. **Packages:** sgcRichEditVCL (runtime) and dclsgcRichEdit (design time). **Palette page:** SGC RichEdit.

The VCL code editor for Delphi 7 to 13 and C++Builder 2007 to 13. The control owns a `TsgcCodeEditController` and a `TsgcCodeView` and paints through the sgcUI renderer at the PPI of the control. It has line numbers, code folding, syntax highlighting, a find bar with regular expressions and go to line, bracket matching, smart indentation and multi level undo. See Code Editor.

TsgcVCLCodeEdit publishes the members of TsgcVCLCustomCodeEdit and the standard TControl properties and events, as TsgcVCLRichEdit does. Derive from TsgcVCLCustomCodeEdit to build your own editor.

### Context menu

An assigned `PopupMenu` is shown first. Without one, `OnContextMenu` is raised, and when it does not set aHandled the control shows a menu built from its commands: Undo, Redo, Cut, Copy, Paste, Delete, Select all, Find, Replace, Go to line, Toggle comment, the fold commands and the others, with their shortcut texts and their enabled and checked state.

### Platform notes

- IME: IMM32 inline composition. On Delphi 7 to 2007 the window is Unicode, so any language can be typed. See IME.
- Clipboard: Unicode text (CF_UNICODETEXT) on every Delphi version.
- Accessibility: UI Automation Text pattern, fold marker buttons and live announcements. See Accessibility.
- Native scroll bars, dark in the dark themes. Per monitor DPI.
- The caret blinks only while the control has the focus.

### Example

```pascal
uses
  sgcUICore_Theme, sgcRichEdit_Code_Types, sgcRichEdit_Code_VCL;

procedure TfrmMain.FormCreate(Sender: TObject);
begin
  sgcCodeEdit1.Theme := utDark;
  sgcCodeEdit1.Language := 'Pascal';
  sgcCodeEdit1.LoadFromFile('Unit1.pas');
end;

procedure TfrmMain.btnReplaceClick(Sender: TObject);
begin
  sgcCodeEdit1.ShowFindBar(cxwReplace);
end;
```

```cpp
#include "sgcRichEdit_Code_VCL.hpp"

void __fastcall TfrmMain::FormCreate(TObject *Sender)
{
  sgcCodeEdit1->Theme = utDark;
  sgcCodeEdit1->Language = "Pascal";
  sgcCodeEdit1->LoadFromFile("Unit1.pas");
}

void __fastcall TfrmMain::btnReplaceClick(TObject *Sender)
{
  sgcCodeEdit1->ShowFindBar(cxwReplace);
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Controller: TsgcCodeEditController (read-only)` | [TsgcCodeEditController](../types/TsgcCodeEditController.md) | `__property TsgcCodeEditController * Controller /* read-only */;` | The editing engine: buffer, highlighting, folding, search, find bar state, caret, selection, key bindings and commands. Read only. |
| `View: TsgcCodeView (read-only)` | [TsgcCodeView](../types/TsgcCodeView.md) | `__property TsgcCodeView * View /* read-only */;` | Metrics, layout, painting and hit testing. Read only. |
| `Commands: TsgcCodeEditCommandSource (read-only)` | [TsgcCodeEditCommandSource](../types/TsgcCodeEditCommandSource.md) | `__property TsgcCodeEditCommandSource * Commands /* read-only */;` | The commands with their captions, shortcut texts and state, for menus, ribbons and the command palette. |
| `Colors: TsgcCodeColors (read-only)` | [TsgcCodeColors](../types/TsgcCodeColors.md) | `__property TsgcCodeColors * Colors /* read-only */;` | The token styles and view colours (View.Colors). A theme change loads them again. |
| `Text: string` | `string` | `__property UnicodeString Text;` | The whole text. Setting it is not undoable and clears the undo history. |
| `SelText: string` | `string` | `__property UnicodeString SelText;` | The selected text. |
| `SelStart: Integer` | `Integer` | `__property int SelStart;` | The selection as flat offsets, where a line break counts as one character. |
| `SelLength: Integer` | `Integer` | `__property int SelLength;` | The selection as flat offsets, where a line break counts as one character. |
| `CaretPos: TsgcCodePos (read-only)` | [TsgcCodePos](../types/TsgcCodePos.md) | `__property TsgcCodePos CaretPos /* read-only */;` | The caret, 0 based Line and Col (UTF-16 index). |
| `Modified: Boolean (read-only)` | `Boolean` | `__property bool Modified /* read-only */;` | The text changed since the last load or save. Read only. |
| `LineCount: Integer (read-only)` | `Integer` | `__property int LineCount /* read-only */;` | The number of lines. |
| `Overwrite: Boolean` | `Boolean` | `__property bool Overwrite;` | Overwrite mode (the Insert key). |
| `Lines: TStrings` | `TStrings` | `__property TStrings * Lines;` | The text, one string per line, stored in the form file. Editing Lines is not undoable and clears the undo history. |
| `Language: string` | `string` | `__property UnicodeString Language;` | The registered highlighter: JSON, SQL, Pascal, CSharp (or C#), JavaScript, XML, Markdown or your own. Empty is plain text. The Object Inspector lists the registered languages. See Code Highlighting. |
| `FontName: string` | `string` | `__property UnicodeString FontName;` | The font, default Consolas, 10 points, with the monospace fallbacks of Code Editor. |
| `FontSize: Double` | `Double` | `__property double FontSize;` | The font, default Consolas, 10 points, with the monospace fallbacks of Code Editor. |
| `Zoom: Double` | `Double` | `__property double Zoom;` | The zoom factor, from 0.5 to 4. Ctrl+wheel changes it. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | The sgcUI theme; it selects the token palette and the colours of the view. Default utDefault. |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` | The user can select, copy, find and fold but not edit. Default False. |
| `TabSize: Integer` | `Integer` | `__property int TabSize;` | The tab stops, 1 to 16. Default 4. |
| `InsertSpaces: Boolean` | `Boolean` | `__property bool InsertSpaces;` | Tab inserts spaces. Default True. |
| `IndentMode: TsgcCodeIndentMode` | [TsgcCodeIndentMode](../types/TsgcCodeIndentMode.md) | `__property TsgcCodeIndentMode IndentMode;` | cxiNone, cxiKeep or cxiSmart (default). See Code Editing and Shortcuts. |
| `ShowLineNumbers: Boolean` | `Boolean` | `__property bool ShowLineNumbers;` | Shows the line numbers in the gutter. Default True. |
| `ShowFolding: Boolean` | `Boolean` | `__property bool ShowFolding;` | Shows the fold column. Default True. See Code Folding. |
| `HighlightCurrentLine: Boolean` | `Boolean` | `__property bool HighlightCurrentLine;` | Fills the caret line (a frame in high contrast). Default True. |
| `ShowWhitespace: Boolean` | `Boolean` | `__property bool ShowWhitespace;` | Draws dots for spaces and arrows for tabs. Default False. |
| `MatchBrackets: Boolean` | `Boolean` | `__property bool MatchBrackets;` | Frames the bracket next to the caret and its match. Default True. |
| `WantTabs: Boolean` | `Boolean` | `__property bool WantTabs;` | Tab and Shift+Tab indent and outdent. False leaves Tab to the form. Default True. |
| `UndoLimit: Integer` | `Integer` | `__property int UndoLimit;` | The number of undo steps. Default 1000. |
| `LineEnding: TsgcCodeLineEnding` | [TsgcCodeLineEnding](../types/TsgcCodeLineEnding.md) | `__property TsgcCodeLineEnding LineEnding;` | cxlCRLF, cxlLF or cxlCR: the line break written by Text and the save. A load sets it to the first line break of the file. |
| `Encoding: TsgcCodeEncoding` | [TsgcCodeEncoding](../types/TsgcCodeEncoding.md) | `__property TsgcCodeEncoding Encoding;` | cxeUTF8, cxeUTF8BOM, cxeUTF16LE, cxeUTF16BE or cxeANSI: the encoding of the save. A load sets it to the encoding it detected. |
| `BorderStyle: TBorderStyle` | `TBorderStyle` | `__property TBorderStyle BorderStyle;` | bsSingle draws a 1 px frame in the Border colour of the theme (the window text colour in high contrast); bsNone draws no frame. |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |  |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` | `__property TKeyPressEvent OnKeyPress;` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` | The text changed. |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` | The caret or the selection moved. |
| `OnModifiedChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnModifiedChange;` | Modified changed. |
| `OnContextMenu: TsgcCodeEditContextMenuEvent` | [TsgcCodeEditContextMenuEvent](../types/TsgcCodeEditContextMenuEvent.md) | `__property TsgcCodeEditContextMenuEvent OnContextMenu;` | procedure(Sender: TObject; const aPoint: TPoint; var aHandled: Boolean). Right click, Shift+F10 or the menu key; aPoint is in client coordinates. Set aHandled to True to show your own menu. |
| `OnGetTokenStyle: TsgcCodeTokenStyleEvent` | [TsgcCodeTokenStyleEvent](../types/TsgcCodeTokenStyleEvent.md) | `__property TsgcCodeTokenStyleEvent OnGetTokenStyle;` | procedure(Sender: TObject; aLine: Integer; const aToken: TsgcCodeToken; var aStyle: TsgcCodeStyle). Changes the style of a token before it is painted. See Code Highlighting. |

## Methods

Delphi

```pascal
procedure LoadFromFile(const aFileName: string);
procedure SaveToFile(const aFileName: string);
procedure LoadFromStream(aStream: TStream);
procedure SaveToStream(aStream: TStream);
procedure Clear;
procedure Undo;
procedure Redo;
function CanUndo: Boolean;
function CanRedo: Boolean;
procedure CutToClipboard;
procedure CopyToClipboard;
procedure PasteFromClipboard;
procedure SelectAll;
function Find(const aText: string; aOptions: TsgcCodeFindOptions): Boolean;
function FindNext: Boolean;
function FindPrevious: Boolean;
function ReplaceAll(const aText, aReplace: string; aOptions: TsgcCodeFindOptions): Integer;
procedure ShowFindBar(aMode: TsgcCodeFindBarMode = cxwFind);
procedure HideFindBar;
procedure GoToLine(aLine: Integer);
procedure FoldAll;
procedure UnfoldAll;
function ExecuteCommand(aCommand: TsgcCodeCommand): Boolean;
procedure BeginUpdate;
procedure EndUpdate;
procedure InsertText(const aText: string);
procedure RenderPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall LoadFromFile(const UnicodeString aFileName);
void __fastcall SaveToFile(const UnicodeString aFileName);
void __fastcall LoadFromStream(TStream * aStream);
void __fastcall SaveToStream(TStream * aStream);
void __fastcall Clear();
void __fastcall Undo();
void __fastcall Redo();
bool __fastcall CanUndo();
bool __fastcall CanRedo();
void __fastcall CutToClipboard();
void __fastcall CopyToClipboard();
void __fastcall PasteFromClipboard();
void __fastcall SelectAll();
bool __fastcall Find(const UnicodeString aText, TsgcCodeFindOptions aOptions);
bool __fastcall FindNext();
bool __fastcall FindPrevious();
int __fastcall ReplaceAll(const UnicodeString aText, const UnicodeString aReplace, TsgcCodeFindOptions aOptions);
void __fastcall ShowFindBar(TsgcCodeFindBarMode aMode = cxwFind);
void __fastcall HideFindBar();
void __fastcall GoToLine(int aLine);
void __fastcall FoldAll();
void __fastcall UnfoldAll();
bool __fastcall ExecuteCommand(TsgcCodeCommand aCommand);
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall InsertText(const UnicodeString aText);
void __fastcall RenderPNG(TStream * aStream, int aWidth, int aHeight, double aScale);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `LoadFromFile` | Loads a text and detects its encoding and line ending. LoadFromFile also sets Language from the extension when Language is empty. Clears the undo history. |
| `SaveToFile` | Saves the text with Encoding and LineEnding, and clears Modified. |
| `LoadFromStream` | Loads a text and detects its encoding and line ending. LoadFromFile also sets Language from the extension when Language is empty. Clears the undo history. |
| `SaveToStream` | Saves the text with Encoding and LineEnding, and clears Modified. |
| `Clear` | Leaves an empty text. |
| `Undo` | Undo and redo. |
| `Redo` | Undo and redo. |
| `CanUndo` | Undo and redo. |
| `CanRedo` | Undo and redo. |
| `CutToClipboard` | Clipboard (plain Unicode text) and selection. |
| `CopyToClipboard` | Clipboard (plain Unicode text) and selection. |
| `PasteFromClipboard` | Clipboard (plain Unicode text) and selection. |
| `SelectAll` | Clipboard (plain Unicode text) and selection. |
| `Find` | Selects the next match from the caret. See Code Find and Replace. |
| `FindNext` | Repeat the search. |
| `FindPrevious` | Repeat the search. |
| `ReplaceAll` | Replaces every match as one undo step and returns the count. |
| `ShowFindBar` | Open or close the find bar (cxwFind, cxwReplace, cxwGoToLine). |
| `HideFindBar` | Open or close the find bar (cxwFind, cxwReplace, cxwGoToLine). |
| `GoToLine` | Moves the caret to a 1 based line. |
| `FoldAll` | Collapse or expand every fold region. |
| `UnfoldAll` | Collapse or expand every fold region. |
| `ExecuteCommand` | Runs a command; False when it is disabled. |
| `BeginUpdate` | Group several edits into one undo step and one repaint. |
| `EndUpdate` | Group several edits into one undo step and one repaint. |
| `InsertText` | Replaces the selection with a text, as one undo step. |
| `RenderPNG` | Renders the visible text to a PNG image. |

## Method details

### LoadFromFile

Loads a text and detects its encoding and line ending. LoadFromFile also sets Language from the extension when Language is empty. Clears the undo history.

```pascal
procedure LoadFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadFromFile(const UnicodeString aFileName);
```

### SaveToFile

Saves the text with Encoding and LineEnding, and clears Modified.

```pascal
procedure SaveToFile(const aFileName: string);
```

```cpp
void __fastcall SaveToFile(const UnicodeString aFileName);
```

### LoadFromStream

Loads a text and detects its encoding and line ending. LoadFromFile also sets Language from the extension when Language is empty. Clears the undo history.

```pascal
procedure LoadFromStream(aStream: TStream);
```

```cpp
void __fastcall LoadFromStream(TStream * aStream);
```

### SaveToStream

Saves the text with Encoding and LineEnding, and clears Modified.

```pascal
procedure SaveToStream(aStream: TStream);
```

```cpp
void __fastcall SaveToStream(TStream * aStream);
```

### Clear

Leaves an empty text.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### Undo

Undo and redo.

```pascal
procedure Undo;
```

```cpp
void __fastcall Undo();
```

### Redo

Undo and redo.

```pascal
procedure Redo;
```

```cpp
void __fastcall Redo();
```

### CanUndo

Undo and redo.

```pascal
function CanUndo: Boolean;
```

```cpp
bool __fastcall CanUndo();
```

### CanRedo

Undo and redo.

```pascal
function CanRedo: Boolean;
```

```cpp
bool __fastcall CanRedo();
```

### CutToClipboard

Clipboard (plain Unicode text) and selection.

```pascal
procedure CutToClipboard;
```

```cpp
void __fastcall CutToClipboard();
```

### CopyToClipboard

Clipboard (plain Unicode text) and selection.

```pascal
procedure CopyToClipboard;
```

```cpp
void __fastcall CopyToClipboard();
```

### PasteFromClipboard

Clipboard (plain Unicode text) and selection.

```pascal
procedure PasteFromClipboard;
```

```cpp
void __fastcall PasteFromClipboard();
```

### SelectAll

Clipboard (plain Unicode text) and selection.

```pascal
procedure SelectAll;
```

```cpp
void __fastcall SelectAll();
```

### Find

Selects the next match from the caret. See Code Find and Replace.

```pascal
function Find(const aText: string; aOptions: TsgcCodeFindOptions): Boolean;
```

```cpp
bool __fastcall Find(const UnicodeString aText, TsgcCodeFindOptions aOptions);
```

### FindNext

Repeat the search.

```pascal
function FindNext: Boolean;
```

```cpp
bool __fastcall FindNext();
```

### FindPrevious

Repeat the search.

```pascal
function FindPrevious: Boolean;
```

```cpp
bool __fastcall FindPrevious();
```

### ReplaceAll

Replaces every match as one undo step and returns the count.

```pascal
function ReplaceAll(const aText, aReplace: string; aOptions: TsgcCodeFindOptions): Integer;
```

```cpp
int __fastcall ReplaceAll(const UnicodeString aText, const UnicodeString aReplace, TsgcCodeFindOptions aOptions);
```

### ShowFindBar

Open or close the find bar (cxwFind, cxwReplace, cxwGoToLine).

```pascal
procedure ShowFindBar(aMode: TsgcCodeFindBarMode = cxwFind);
```

```cpp
void __fastcall ShowFindBar(TsgcCodeFindBarMode aMode = cxwFind);
```

### HideFindBar

Open or close the find bar (cxwFind, cxwReplace, cxwGoToLine).

```pascal
procedure HideFindBar;
```

```cpp
void __fastcall HideFindBar();
```

### GoToLine

Moves the caret to a 1 based line.

```pascal
procedure GoToLine(aLine: Integer);
```

```cpp
void __fastcall GoToLine(int aLine);
```

### FoldAll

Collapse or expand every fold region.

```pascal
procedure FoldAll;
```

```cpp
void __fastcall FoldAll();
```

### UnfoldAll

Collapse or expand every fold region.

```pascal
procedure UnfoldAll;
```

```cpp
void __fastcall UnfoldAll();
```

### ExecuteCommand

Runs a command; False when it is disabled.

```pascal
function ExecuteCommand(aCommand: TsgcCodeCommand): Boolean;
```

```cpp
bool __fastcall ExecuteCommand(TsgcCodeCommand aCommand);
```

### BeginUpdate

Group several edits into one undo step and one repaint.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Group several edits into one undo step and one repaint.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### InsertText

Replaces the selection with a text, as one undo step.

```pascal
procedure InsertText(const aText: string);
```

```cpp
void __fastcall InsertText(const UnicodeString aText);
```

### RenderPNG

Renders the visible text to a PNG image.

```pascal
procedure RenderPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double);
```

```cpp
void __fastcall RenderPNG(TStream * aStream, int aWidth, int aHeight, double aScale);
```

