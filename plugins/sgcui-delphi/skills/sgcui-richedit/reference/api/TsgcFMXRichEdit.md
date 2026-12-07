# TsgcFMXRichEdit

unit: sgcRichEdit_FMX

Add `sgcRichEdit_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcRichEdit_FMX. **Packages:** sgcRichEditFMX (runtime) and dclsgcRichEditFMX (design time). **Palette page:** SGC RichEdit. Delphi XE6 and later.

The FireMonkey rich text editor for Windows, macOS, Linux, iOS and Android. It is the FireMonkey twin of TsgcVCLRichEdit: the control owns a TsgcRichDocument, a TsgcRichEditController and a TsgcRichRenderer, and every FMX rich edit of the application shares one font registry. It adds touch editing (long press selection, selection handles, pan with inertia, pinch to zoom) and IME input through the platform text service.

TsgcFMXRichEdit publishes the members of TsgcFMXCustomRichEdit.

### Example

```pascal
uses
  sgcRichEdit_Types, sgcRichEdit_Formats, sgcRichEdit_Commands, sgcRichEdit_FMX,
  sgcRichEdit_HTML, sgcRichEdit_HTML_Writer, sgcUIPDF_Export;

procedure TfrmMain.FormCreate(Sender: TObject);
begin
  sgcRichEdit1.AsHTML := '<h1>Minutes</h1><p>Opened at <b>9:00</b>.</p>';
  sgcRichEdit1.OnLinkClick := DoLinkClick;
end;

procedure TfrmMain.DoLinkClick(Sender: TObject; aLinkId: Integer;
  const aURL: TsgcRichString);
begin
  ShowMessage(aURL);
end;

procedure TfrmMain.btnItalicClick(Sender: TObject);
begin
  sgcRichEdit1.ExecuteCommand(recItalic);
end;

procedure TfrmMain.btnExportClick(Sender: TObject);
begin
  sgcRichEdit1.SaveToFile('minutes.html', refHTML);
  sgcRichEdit1.ExportToPDF('minutes.pdf');
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `CanFocus` |  | `__property CanFocus;` |  |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Height` |  | `__property Height;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Margins` |  | `__property Margins;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `Padding` |  | `__property Padding;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Touch` |  | `__property Touch;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | The sgcUI theme of the control. Default utDefault. |
| `Color: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor Color;` | The paper colour behind the document. Default White. |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` | The user can select and copy but not edit. Default False. |
| `Zoom: Double` | `Double` | `__property double Zoom;` | The zoom factor, from 0.5 to 4. Ctrl+wheel and a pinch change it. |
| `DocumentWidth: Double` | `Double` | `__property double DocumentWidth;` | The layout width in points. 0 wraps the text at the width of the control; a positive value lays the document out at that width. |
| `ShowSpelling: Boolean` | `Boolean` | `__property bool ShowSpelling;` | Draws squiggles under the words that the spell check hook rejects (Commands.OnCheckWord). Default False. |
| `SpellChecker: TsgcUISpellChecker` | [TsgcUISpellChecker](../types/TsgcUISpellChecker.md) | `__property TsgcUISpellChecker * SpellChecker;` | The spell checker of sgcUICore, not owned. With ShowSpelling the misspelled words are underlined, and a right click on one shows the spelling menu. See Spell Checking. |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | The maximum number of repaints per second of the control (TsgcUIFMXControl). Changes that arrive faster wait for the shared frame clock, so the control is never repainted more often than this. Default 60. |
| `SpellMenu: TsgcFMXSpellPopupMenu (read-only)` | [TsgcFMXSpellPopupMenu](../types/TsgcFMXSpellPopupMenu.md) | `__property TsgcFMXSpellPopupMenu * SpellMenu /* read-only */;` |  |
| `Document: TsgcRichDocument (read-only)` | [TsgcRichDocument](../types/TsgcRichDocument.md) | `__property TsgcRichDocument * Document /* read-only */;` | The document shown by the control. Read only reference. See Document Model. |
| `FontRegistry: TsgcRichFontRegistry (read-only)` | [TsgcRichFontRegistry](../types/TsgcRichFontRegistry.md) | `__property TsgcRichFontRegistry * FontRegistry /* read-only */;` | The font registry shared by every FMX rich edit of the application, created by the first control and freed with the last one. Read only. |
| `Controller: TsgcRichEditController (read-only)` | [TsgcRichEditController](../types/TsgcRichEditController.md) | `__property TsgcRichEditController * Controller /* read-only */;` | The editing session: caret, selection, view, input and editing operations. |
| `Renderer: TsgcRichRenderer (read-only)` | [TsgcRichRenderer](../types/TsgcRichRenderer.md) | `__property TsgcRichRenderer * Renderer /* read-only */;` | The renderer that paints the document. |
| `TextInput: TsgcFMXRichTextInput (read-only)` | [TsgcFMXRichTextInput](../types/TsgcFMXRichTextInput.md) | `__property TsgcFMXRichTextInput * TextInput /* read-only */;` | The ITextInput and IME composition part of the control. See IME. |
| `Commands: TsgcRichEditCommands (read-only)` | [TsgcRichEditCommands](../types/TsgcRichEditCommands.md) | `__property TsgcRichEditCommands * Commands /* read-only */;` | The command layer. See Actions and Commands. |
| `Selection: TsgcRichSelection (read-only)` | [TsgcRichSelection](../types/TsgcRichSelection.md) | `__property TsgcRichSelection Selection /* read-only */;` | The current selection. |
| `SelText: TsgcRichString (read-only)` | `TsgcRichString` | `__property TsgcRichString SelText /* read-only */;` | The selected text as plain text. |
| `Modified: Boolean` | `Boolean` | `__property bool Modified;` | True when the document changed since it was loaded or since Modified was set to False. |
| `PlainText: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString PlainText;` | The document as plain text, one paragraph per line. Writing replaces the document. |
| `Text: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString Text;` | The document as plain text, one paragraph per line. Writing replaces the document. |
| `AsText: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsText;` | The document in that format. Writing loads the text and replaces the document. |
| `AsJSON: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsJSON;` | The document in that format. Writing loads the text and replaces the document. |
| `AsHTML: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsHTML;` | The document in that format. Writing loads the text and replaces the document. |
| `AsRTF: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsRTF;` | The document in that format. Writing loads the text and replaces the document. |
| `AsMarkdown: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsMarkdown;` | The document in that format. Writing loads the text and replaces the document. |
| `TouchMode: Boolean` | `Boolean` | `__property bool TouchMode;` | Public. A finger drag pans and a tap places the caret. True by default on iOS and Android. |
| `HandlesVisible: Boolean` | `Boolean` | `__property bool HandlesVisible;` | Public. The two touch selection handles are shown. |
| `CaretBlinkOn: Boolean (read-only)` | `Boolean` | `__property bool CaretBlinkOn /* read-only */;` | The blinking caret is in its visible phase. Read only. |
| `ScrollBarVisibleV: Boolean (read-only)` | `Boolean` | `__property bool ScrollBarVisibleV /* read-only */;` | The vertical or horizontal scroll bar is shown. Read only. |
| `ScrollBarVisibleH: Boolean (read-only)` | `Boolean` | `__property bool ScrollBarVisibleH /* read-only */;` | The vertical or horizontal scroll bar is shown. Read only. |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` | The document changed. |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` | The caret or the selection moved. |
| `OnLinkClick: TsgcRichLinkEvent` | [TsgcRichLinkEvent](../types/TsgcRichLinkEvent.md) | `__property TsgcRichLinkEvent OnLinkClick;` | procedure(Sender: TObject; aLinkId: Integer; const aURL: TsgcRichString). A Ctrl+click on a link. |
| `OnContextMenu: TsgcFMXRichContextMenuEvent` | [TsgcFMXRichContextMenuEvent](../types/TsgcFMXRichContextMenuEvent.md) | `__property TsgcFMXRichContextMenuEvent OnContextMenu;` | procedure(Sender: TObject; const aPoint: TPointF; var aHandled: Boolean). A right click, Shift+F10 or the menu key; aPoint is in local coordinates. aHandled True skips the PopupMenu. |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |  |
| `OnGesture` |  | `__property OnGesture;` |  |

## Methods

Delphi

```pascal
procedure DocumentChanged;
function PrepareSpellMenu(const aPoint: TPointF): Boolean;
function LoadFromStream(aStream: TStream; aFormat: TsgcRichEditFormat = refAuto): TsgcRichEditFormat;
procedure SaveToStream(aStream: TStream; aFormat: TsgcRichEditFormat = refJSON);
function LoadFromFile(const aFileName: string; aFormat: TsgcRichEditFormat = refAuto): TsgcRichEditFormat;
procedure SaveToFile(const aFileName: string; aFormat: TsgcRichEditFormat = refAuto);
function LoadFromString(const aText: TsgcRichString; aFormat: TsgcRichEditFormat = refAuto): TsgcRichEditFormat;
function SaveToString(aFormat: TsgcRichEditFormat = refJSON): TsgcRichString;
procedure Clear;
function ExecuteCommand(aCommand: TsgcRichEditCommand): Boolean;
function ExecuteCommand(aCommand: TsgcRichEditCommand; const aParam: TsgcRichCommandParam): Boolean;
function CommandState(aCommand: TsgcRichEditCommand): TsgcRichCommandState;
procedure Undo;
procedure Redo;
procedure SelectAll;
procedure CopyToClipboard;
procedure CutToClipboard;
procedure PasteFromClipboard;
procedure PasteAsPlainText;
procedure ScrollCaretIntoView;
function CreatePrintSource: TsgcRichEditPageSource;
procedure Print(aShowDialog: Boolean = True);
function PrintPreview: Boolean;
procedure ExportToPDF(const aFileName: string; aTagged: Boolean = True);
procedure ExportToPDF(aStream: TStream; aTagged: Boolean = True);
function ExportToPNG(aStream: TStream; aPage: Integer = 0; aDPI: Double = 96): Integer;
function ExportToPNG(const aFileName: string; aPage: Integer = 0; aDPI: Double = 96): Integer;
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
void __fastcall DocumentChanged();
bool __fastcall PrepareSpellMenu(const TPointF &aPoint);
TsgcRichEditFormat __fastcall LoadFromStream(TStream * aStream, TsgcRichEditFormat aFormat = refAuto);
void __fastcall SaveToStream(TStream * aStream, TsgcRichEditFormat aFormat = refJSON);
TsgcRichEditFormat __fastcall LoadFromFile(const UnicodeString aFileName, TsgcRichEditFormat aFormat = refAuto);
void __fastcall SaveToFile(const UnicodeString aFileName, TsgcRichEditFormat aFormat = refAuto);
TsgcRichEditFormat __fastcall LoadFromString(const TsgcRichString aText, TsgcRichEditFormat aFormat = refAuto);
TsgcRichString __fastcall SaveToString(TsgcRichEditFormat aFormat = refJSON);
void __fastcall Clear();
bool __fastcall ExecuteCommand(TsgcRichEditCommand aCommand);
bool __fastcall ExecuteCommand(TsgcRichEditCommand aCommand, const TsgcRichCommandParam &aParam);
TsgcRichCommandState __fastcall CommandState(TsgcRichEditCommand aCommand);
void __fastcall Undo();
void __fastcall Redo();
void __fastcall SelectAll();
void __fastcall CopyToClipboard();
void __fastcall CutToClipboard();
void __fastcall PasteFromClipboard();
void __fastcall PasteAsPlainText();
void __fastcall ScrollCaretIntoView();
TsgcRichEditPageSource * __fastcall CreatePrintSource();
void __fastcall Print(bool aShowDialog = True);
bool __fastcall PrintPreview();
void __fastcall ExportToPDF(const UnicodeString aFileName, bool aTagged = True);
void __fastcall ExportToPDF(TStream * aStream, bool aTagged = True);
int __fastcall ExportToPNG(TStream * aStream, int aPage = 0, double aDPI = 96);
int __fastcall ExportToPNG(const UnicodeString aFileName, int aPage = 0, double aDPI = 96);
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
| `DocumentChanged` | Call it after the Document was changed outside the controller. |
| `LoadFromStream` | Loads a stream. |
| `SaveToStream` | Saves the document to a stream. |
| `LoadFromFile` | Loads a file through the format registry and returns the format that was read. |
| `SaveToFile` | Saves the document. refAuto takes the format from the file extension; refDOCX writes a Word document. |
| `LoadFromString` | Loads a string. |
| `SaveToString` | Returns the document as a string in a text format. |
| `Clear` | Leaves an empty document. |
| `ExecuteCommand` | Runs a command. A command that needs a value asks Commands.OnGetParam. |
| `CommandState` | Enabled, Checked, Mixed and the current value of a command. |
| `Undo` | Undoes or redoes the last editing step. |
| `Redo` | Undoes or redoes the last editing step. |
| `SelectAll` | Selects the whole document. |
| `CopyToClipboard` | Clipboard operations with native JSON, RTF, HTML and text. See Clipboard. |
| `CutToClipboard` | Clipboard operations with native JSON, RTF, HTML and text. See Clipboard. |
| `PasteFromClipboard` | Clipboard operations with native JSON, RTF, HTML and text. See Clipboard. |
| `PasteAsPlainText` | Pastes the text of the clipboard without formatting. |
| `ScrollCaretIntoView` | Scrolls the view so the caret is visible. |
| `CreatePrintSource` | A page source with the page settings of the document. The caller frees it. |
| `Print` | Prints the document, with the print dialog by default. Windows and macOS. |
| `PrintPreview` | Shows the print preview. Windows and macOS. |
| `ExportToPDF` | Writes the document as PDF, tagged by default. The application must use sgcUIPDF_Export. An overload writes to a TStream. |
| `ExportToPNG` | Writes one page (0 based) as PNG and returns the page count. An overload writes to a TStream. |

## Method details

### DocumentChanged

Call it after the Document was changed outside the controller.

```pascal
procedure DocumentChanged;
```

```cpp
void __fastcall DocumentChanged();
```

### LoadFromStream

Loads a stream.

```pascal
function LoadFromStream(aStream: TStream; aFormat: TsgcRichEditFormat = refAuto): TsgcRichEditFormat;
```

```cpp
TsgcRichEditFormat __fastcall LoadFromStream(TStream * aStream, TsgcRichEditFormat aFormat = refAuto);
```

**Returns:** TsgcRichEditFormat

### SaveToStream

Saves the document to a stream.

```pascal
procedure SaveToStream(aStream: TStream; aFormat: TsgcRichEditFormat = refJSON);
```

```cpp
void __fastcall SaveToStream(TStream * aStream, TsgcRichEditFormat aFormat = refJSON);
```

### LoadFromFile

Loads a file through the format registry and returns the format that was read.

```pascal
function LoadFromFile(const aFileName: string; aFormat: TsgcRichEditFormat = refAuto): TsgcRichEditFormat;
```

```cpp
TsgcRichEditFormat __fastcall LoadFromFile(const UnicodeString aFileName, TsgcRichEditFormat aFormat = refAuto);
```

**Returns:** TsgcRichEditFormat

### SaveToFile

Saves the document. refAuto takes the format from the file extension; refDOCX writes a Word document.

```pascal
procedure SaveToFile(const aFileName: string; aFormat: TsgcRichEditFormat = refAuto);
```

```cpp
void __fastcall SaveToFile(const UnicodeString aFileName, TsgcRichEditFormat aFormat = refAuto);
```

### LoadFromString

Loads a string.

```pascal
function LoadFromString(const aText: TsgcRichString; aFormat: TsgcRichEditFormat = refAuto): TsgcRichEditFormat;
```

```cpp
TsgcRichEditFormat __fastcall LoadFromString(const TsgcRichString aText, TsgcRichEditFormat aFormat = refAuto);
```

**Returns:** TsgcRichEditFormat

### SaveToString

Returns the document as a string in a text format.

```pascal
function SaveToString(aFormat: TsgcRichEditFormat = refJSON): TsgcRichString;
```

```cpp
TsgcRichString __fastcall SaveToString(TsgcRichEditFormat aFormat = refJSON);
```

**Returns:** TsgcRichString

### Clear

Leaves an empty document.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### ExecuteCommand

Runs a command. A command that needs a value asks Commands.OnGetParam.

```pascal
function ExecuteCommand(aCommand: TsgcRichEditCommand): Boolean;
function ExecuteCommand(aCommand: TsgcRichEditCommand; const aParam: TsgcRichCommandParam): Boolean;
```

```cpp
bool __fastcall ExecuteCommand(TsgcRichEditCommand aCommand);
bool __fastcall ExecuteCommand(TsgcRichEditCommand aCommand, const TsgcRichCommandParam &aParam);
```

**Returns:** Boolean

### CommandState

Enabled, Checked, Mixed and the current value of a command.

```pascal
function CommandState(aCommand: TsgcRichEditCommand): TsgcRichCommandState;
```

```cpp
TsgcRichCommandState __fastcall CommandState(TsgcRichEditCommand aCommand);
```

**Returns:** TsgcRichCommandState

### Undo

Undoes or redoes the last editing step.

```pascal
procedure Undo;
```

```cpp
void __fastcall Undo();
```

### Redo

Undoes or redoes the last editing step.

```pascal
procedure Redo;
```

```cpp
void __fastcall Redo();
```

### SelectAll

Selects the whole document.

```pascal
procedure SelectAll;
```

```cpp
void __fastcall SelectAll();
```

### CopyToClipboard

Clipboard operations with native JSON, RTF, HTML and text. See Clipboard.

```pascal
procedure CopyToClipboard;
```

```cpp
void __fastcall CopyToClipboard();
```

### CutToClipboard

Clipboard operations with native JSON, RTF, HTML and text. See Clipboard.

```pascal
procedure CutToClipboard;
```

```cpp
void __fastcall CutToClipboard();
```

### PasteFromClipboard

Clipboard operations with native JSON, RTF, HTML and text. See Clipboard.

```pascal
procedure PasteFromClipboard;
```

```cpp
void __fastcall PasteFromClipboard();
```

### PasteAsPlainText

Pastes the text of the clipboard without formatting.

```pascal
procedure PasteAsPlainText;
```

```cpp
void __fastcall PasteAsPlainText();
```

### ScrollCaretIntoView

Scrolls the view so the caret is visible.

```pascal
procedure ScrollCaretIntoView;
```

```cpp
void __fastcall ScrollCaretIntoView();
```

### CreatePrintSource

A page source with the page settings of the document. The caller frees it.

```pascal
function CreatePrintSource: TsgcRichEditPageSource;
```

```cpp
TsgcRichEditPageSource * __fastcall CreatePrintSource();
```

**Returns:** TsgcRichEditPageSource

### Print

Prints the document, with the print dialog by default. Windows and macOS.

```pascal
procedure Print(aShowDialog: Boolean = True);
```

```cpp
void __fastcall Print(bool aShowDialog = True);
```

### PrintPreview

Shows the print preview. Windows and macOS.

```pascal
function PrintPreview: Boolean;
```

```cpp
bool __fastcall PrintPreview();
```

**Returns:** Boolean

### ExportToPDF

Writes the document as PDF, tagged by default. The application must use sgcUIPDF_Export. An overload writes to a TStream.

```pascal
procedure ExportToPDF(const aFileName: string; aTagged: Boolean = True);
procedure ExportToPDF(aStream: TStream; aTagged: Boolean = True);
```

```cpp
void __fastcall ExportToPDF(const UnicodeString aFileName, bool aTagged = True);
void __fastcall ExportToPDF(TStream * aStream, bool aTagged = True);
```

### ExportToPNG

Writes one page (0 based) as PNG and returns the page count. An overload writes to a TStream.

```pascal
function ExportToPNG(aStream: TStream; aPage: Integer = 0; aDPI: Double = 96): Integer;
function ExportToPNG(const aFileName: string; aPage: Integer = 0; aDPI: Double = 96): Integer;
```

```cpp
int __fastcall ExportToPNG(TStream * aStream, int aPage = 0, double aDPI = 96);
int __fastcall ExportToPNG(const UnicodeString aFileName, int aPage = 0, double aDPI = 96);
```

**Returns:** Integer

