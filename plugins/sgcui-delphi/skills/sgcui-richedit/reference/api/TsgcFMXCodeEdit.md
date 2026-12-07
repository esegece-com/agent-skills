# TsgcFMXCodeEdit

unit: sgcRichEdit_Code_FMX

Add `sgcRichEdit_Code_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcRichEdit_Code_FMX. **Packages:** sgcRichEditFMX (runtime) and dclsgcRichEditFMX (design time). **Palette page:** SGC RichEdit. Delphi XE6 and later, and C++Builder, on Windows, macOS, iOS and Android.

The FireMonkey code editor. It has the members of TsgcVCLCodeEdit with the same names and behaviour, with the differences listed below. See Code Editor.

### Differences from the VCL control

- `ShowBorder` replaces `BorderStyle`, and `OnContextMenu` receives a `TPointF` in local coordinates.
- Context menu: `OnContextMenu` is raised first, then an assigned `PopupMenu` is shown, else a menu built from the commands (caption, enabled and checked state). Its items carry no shortcut texts.
- The scroll bars are painted by the control. A press on a thumb drags it and a press on the track pages. Ctrl+wheel zooms (Command+wheel on macOS).
- The find bar takes the full width of the editor on Android and iOS.
- Clipboard: plain text through `IFMXClipboardService`.
- IME: the control implements `ITextInput` with the text service of the platform (the IME of Windows, the marked text of macOS, the virtual keyboards of iOS and Android).
- Accessibility: UI Automation on Windows only, as for every sgcUI FireMonkey control.
- The editor is never mirrored: a right to left form mirrors only the find bar.

### Example

```pascal
uses
  sgcUICore_Theme, sgcRichEdit_Code_Types, sgcRichEdit_Code_FMX;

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
#include "sgcRichEdit_Code_FMX.hpp"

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
| `CanFocus` |  | `__property CanFocus;` |  |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |  |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Height` |  | `__property Height;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |  |
| `Margins` |  | `__property Margins;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Touch` |  | `__property Touch;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |  |
| `Controller: TsgcCodeEditController (read-only)` | [TsgcCodeEditController](../types/TsgcCodeEditController.md) | `__property TsgcCodeEditController * Controller /* read-only */;` | The editing engine: buffer, highlighting, folding, search, find bar state, caret, selection, key bindings and commands. Read only. |
| `View: TsgcCodeView (read-only)` | [TsgcCodeView](../types/TsgcCodeView.md) | `__property TsgcCodeView * View /* read-only */;` | Metrics, layout, painting and hit testing. Read only. |
| `Commands: TsgcCodeEditCommandSource (read-only)` | [TsgcCodeEditCommandSource](../types/TsgcCodeEditCommandSource.md) | `__property TsgcCodeEditCommandSource * Commands /* read-only */;` | The commands with their captions, shortcut texts and state, for menus, ribbons and the command palette. |
| `TextInput: TsgcFMXCodeTextInput (read-only)` | [TsgcFMXCodeTextInput](../types/TsgcFMXCodeTextInput.md) | `__property TsgcFMXCodeTextInput * TextInput /* read-only */;` |  |
| `Colors: TsgcCodeColors (read-only)` | [TsgcCodeColors](../types/TsgcCodeColors.md) | `__property TsgcCodeColors * Colors /* read-only */;` | The token styles and view colours (View.Colors). A theme change loads them again. |
| `Text: string` | `string` | `__property UnicodeString Text;` | The whole text. Setting it is not undoable and clears the undo history. |
| `SelText: string` | `string` | `__property UnicodeString SelText;` | The selected text. |
| `SelStart: Integer` | `Integer` | `__property int SelStart;` | The selection as flat offsets, where a line break counts as one character. |
| `SelLength: Integer` | `Integer` | `__property int SelLength;` | The selection as flat offsets, where a line break counts as one character. |
| `CaretPos: TsgcCodePos (read-only)` | [TsgcCodePos](../types/TsgcCodePos.md) | `__property TsgcCodePos CaretPos /* read-only */;` | The caret, 0 based Line and Col (UTF-16 index). |
| `Modified: Boolean (read-only)` | `Boolean` | `__property bool Modified /* read-only */;` | The text changed since the last load or save. Read only. |
| `LineCount: Integer (read-only)` | `Integer` | `__property int LineCount /* read-only */;` | The number of lines. |
| `Overwrite: Boolean` | `Boolean` | `__property bool Overwrite;` | Overwrite mode (the Insert key). |
| `TouchMode: Boolean` | `Boolean` | `__property bool TouchMode;` | A tap places the caret on release, a double tap selects a word and a one finger pan scrolls; the virtual keyboard shows on focus. Default True on iOS and Android, False elsewhere. |
| `ScrollBarVisibleV: Boolean (read-only)` | `Boolean` | `__property bool ScrollBarVisibleV /* read-only */;` |  |
| `ScrollBarVisibleH: Boolean (read-only)` | `Boolean` | `__property bool ScrollBarVisibleH /* read-only */;` |  |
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
| `ShowBorder: Boolean` | `Boolean` | `__property bool ShowBorder;` | Draws a 1 pixel frame in the Border colour of the theme. Default True. It replaces the BorderStyle of the VCL control. |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |  |
| `OnGesture` |  | `__property OnGesture;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` | The text changed. |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` | The caret or the selection moved. |
| `OnModifiedChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnModifiedChange;` | Modified changed. |
| `OnContextMenu: TsgcFMXCodeEditContextMenuEvent` | [TsgcFMXCodeEditContextMenuEvent](../types/TsgcFMXCodeEditContextMenuEvent.md) | `__property TsgcFMXCodeEditContextMenuEvent OnContextMenu;` | procedure(Sender: TObject; const aPoint: TPointF; var aHandled: Boolean). Right click, Shift+F10 or the menu key; aPoint is in client coordinates. Set aHandled to True to show your own menu. |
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
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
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
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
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

