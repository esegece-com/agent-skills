# TsgcVCLRichEdit

unit: sgcRichEdit_VCL

Add `sgcRichEdit_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcRichEdit_VCL. **Packages:** sgcRichEdit (runtime) and dclsgcRichEdit (design time). **Palette page:** SGC RichEdit.

The VCL rich text editor. The control owns a TsgcRichDocument and a TsgcRichEditController (the editing session, the layout and the commands) and paints the document through the sgcUI renderer at the PPI of the control. It edits paragraphs, character and paragraph styles, lists, tables, images and links, loads and saves native JSON, RTF, HTML, Markdown, plain text and DOCX, prints and exports to PDF and PNG.

TsgcVCLRichEdit publishes the members of TsgcVCLCustomRichEdit. Derive from TsgcVCLCustomRichEdit to build your own editor; the data-aware TsgcVCLDBRichEdit does it that way.

### Formats

Loading and saving use the format registry of sgcRichEdit_Formats, so the units of the formats you need must be linked: sgcRichEdit_RTF_Reader and sgcRichEdit_RTF_Writer for RTF, sgcRichEdit_HTML and sgcRichEdit_HTML_Writer for HTML, sgcRichEdit_Markdown for Markdown, and sgcRichEdit_DOCX_Reader and sgcRichEdit_DOCX for DOCX. The unit registers JPEG and GIF image decoders (GIF from Delphi 2007). See Formats and Printing and PDF.

### Example

```pascal
uses
  sgcRichEdit_Types, sgcRichEdit_Formats, sgcRichEdit_Commands, sgcRichEdit_VCL,
  sgcRichEdit_RTF_Reader, sgcRichEdit_DOCX, sgcUIPDF_Export;

procedure TfrmMain.FormCreate(Sender: TObject);
begin
  sgcRichEdit1.Zoom := 1.25;
  sgcRichEdit1.LoadFromFile('letter.rtf');
end;

procedure TfrmMain.btnBoldClick(Sender: TObject);
begin
  sgcRichEdit1.ExecuteCommand(recBold);
end;

procedure TfrmMain.btnFontClick(Sender: TObject);
var
  vParam: TsgcRichCommandParam;
begin
  sgcRichCommandParamClear(vParam);
  vParam.Text := 'Georgia';
  sgcRichEdit1.ExecuteCommand(recFontName, vParam);
end;

procedure TfrmMain.btnSaveClick(Sender: TObject);
begin
  sgcRichEdit1.SaveToFile('letter.docx', refDOCX);
  sgcRichEdit1.ExportToPDF('letter.pdf');
end;

procedure TfrmMain.sgcRichEdit1LinkClick(Sender: TObject;
  const aURL: TsgcRichString; var aHandled: Boolean);
begin
  // only open the link after a confirmation
  aHandled := MessageDlg('Open ' + aURL + '?', mtConfirmation,
    [mbYes, mbNo], 0) <> mrYes;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `AutoOpenLinks: Boolean` | `Boolean` | `__property bool AutoOpenLinks;` | A Ctrl+click on an http, https or mailto link opens it with the shell when OnLinkClick did not handle it. Default False. |
| `BorderStyle: TBorderStyle` | `TBorderStyle` | `__property TBorderStyle BorderStyle;` | The frame of the control. Default bsSingle, a 1 px frame in the Border colour of the theme (in high contrast the window text colour), not the Windows 3D edge. bsNone draws no frame. |
| `Color` |  | `__property Color;` | The paper colour behind the document. Default clWhite. In high contrast mode the system Window colour is used. |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |  |
| `DocumentWidth: Double` | `Double` | `__property double DocumentWidth;` | The layout width in points. 0 wraps the text at the client width (continuous view); a positive value lays the document out at that width, with a horizontal scroll bar when it is wider than the view. |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |  |
| `LogicalCaret: Boolean` | `Boolean` | `__property bool LogicalCaret;` | False (default): Left and Right move the caret in the arrow direction on the line, as Word and Windows do. True: they move logically, Right goes forward in a left to right paragraph and backward in a right to left one. |
| `ParentColor: Boolean` | `Boolean` | `__property bool ParentColor;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` | The user can select and copy but not edit. Every editing command is disabled. Default False. |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `ShowSpelling: Boolean` | `Boolean` | `__property bool ShowSpelling;` | Draws squiggles under the words that the spell check hook rejects (Commands.OnCheckWord). Default False. See Editing and Shortcuts. |
| `SpellChecker: TsgcUISpellChecker` | [TsgcUISpellChecker](../types/TsgcUISpellChecker.md) | `__property TsgcUISpellChecker * SpellChecker;` | The spell checker of sgcUICore, not owned. With ShowSpelling the misspelled words are underlined, and a right click on one shows the spelling menu. See Spell Checking. |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | The sgcUI theme of the control; the selection uses its accent colour. Default utDefault. |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Zoom: Double` | `Double` | `__property double Zoom;` | The zoom factor, from 0.5 to 4. Ctrl+wheel changes it. |
| `SpellMenu: TsgcVCLSpellPopupMenu (read-only)` | [TsgcVCLSpellPopupMenu](../types/TsgcVCLSpellPopupMenu.md) | `__property TsgcVCLSpellPopupMenu * SpellMenu /* read-only */;` |  |
| `Document: TsgcRichDocument` | [TsgcRichDocument](../types/TsgcRichDocument.md) | `__property TsgcRichDocument * Document;` | The document shown by the control. See Document Model. |
| `FontRegistry: TsgcRichFontRegistry` | [TsgcRichFontRegistry](../types/TsgcRichFontRegistry.md) | `__property TsgcRichFontRegistry * FontRegistry;` | The fonts used for layout and painting. A registry given here is not owned by the control and must live longer than it. Setting it creates the controller again and drops the undo history. |
| `Controller: TsgcRichEditController (read-only)` | [TsgcRichEditController](../types/TsgcRichEditController.md) | `__property TsgcRichEditController * Controller /* read-only */;` | The editing session: caret, selection, view, input and the editing operations (Controller.Ops). Read only. |
| `Commands: TsgcRichEditCommands (read-only)` | [TsgcRichEditCommands](../types/TsgcRichEditCommands.md) | `__property TsgcRichEditCommands * Commands /* read-only */;` | The command layer: Execute, GetState, find and replace, pending format, spell check hook, OnGetParam. See Actions and Commands. |
| `Selection: TsgcRichSelection (read-only)` | [TsgcRichSelection](../types/TsgcRichSelection.md) | `__property TsgcRichSelection Selection /* read-only */;` | The current selection. Read only. |
| `SelText: TsgcRichString (read-only)` | `TsgcRichString` | `__property TsgcRichString SelText /* read-only */;` | The selected text as plain text. Read only. |
| `Modified: Boolean` | `Boolean` | `__property bool Modified;` | True when the document changed since it was loaded or since Modified was set to False. |
| `Text: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString Text;` | The document as plain text, one paragraph per line. Writing replaces the document. |
| `PlainText: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString PlainText;` | The document as plain text, one paragraph per line. Writing replaces the document. |
| `AsText: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsText;` | The document in that format of the format registry. Writing loads the text and replaces the document. |
| `AsJSON: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsJSON;` | The document in that format of the format registry. Writing loads the text and replaces the document. |
| `AsHTML: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsHTML;` | The document in that format of the format registry. Writing loads the text and replaces the document. |
| `AsRTF: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsRTF;` | The document in that format of the format registry. Writing loads the text and replaces the document. |
| `AsMarkdown: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsMarkdown;` | The document in that format of the format registry. Writing loads the text and replaces the document. |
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
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` | The document changed. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnContextMenu: TsgcRichEditContextMenuEvent` | [TsgcRichEditContextMenuEvent](../types/TsgcRichEditContextMenuEvent.md) | `__property TsgcRichEditContextMenuEvent OnContextMenu;` | procedure(Sender: TObject; const aPoint: TPoint; var aHandled: Boolean). Right click, Shift+F10 or the menu key; aPoint is in client coordinates (below the caret when the keyboard opened it). When aHandled stays False the PopupMenu shows. |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |  |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` | `__property TKeyPressEvent OnKeyPress;` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
| `OnLinkClick: TsgcRichEditLinkClickEvent` | [TsgcRichEditLinkClickEvent](../types/TsgcRichEditLinkClickEvent.md) | `__property TsgcRichEditLinkClickEvent OnLinkClick;` | procedure(Sender: TObject; const aURL: TsgcRichString; var aHandled: Boolean). A Ctrl+click on a link. Set aHandled to True to stop AutoOpenLinks. |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` | The caret or the selection moved. |

## Methods

Delphi

```pascal
function LoadFromFile(const aFileName: string; aFormat: TsgcRichEditFormat = refAuto): TsgcRichEditFormat;
function LoadFromStream(aStream: TStream; aFormat: TsgcRichEditFormat = refAuto): TsgcRichEditFormat;
function LoadFromString(const aText: TsgcRichString; aFormat: TsgcRichEditFormat = refAuto): TsgcRichEditFormat;
procedure SaveToFile(const aFileName: string; aFormat: TsgcRichEditFormat = refAuto);
procedure SaveToStream(aStream: TStream; aFormat: TsgcRichEditFormat = refJSON);
function SaveToString(aFormat: TsgcRichEditFormat = refJSON): TsgcRichString;
procedure DocumentChanged;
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
procedure ScrollCaretIntoView;
function CreatePrintSource: TsgcRichEditPageSource;
function Print(const aPrinterName: string = ''): Integer;
function PrintPreview(const aCaption: string = ''): Boolean;
procedure ExportToPDF(const aFileName: string; aTagged: Boolean = True);
procedure ExportToPDF(aStream: TStream; aTagged: Boolean = True);
function ExportToPNG(const aFileName: string; aPage: Integer = 0; aDPI: Double = 96): Integer;
function ExportToPNG(aStream: TStream; aPage: Integer = 0; aDPI: Double = 96): Integer;
function PrepareSpellMenu(const aPoint: TPoint): Boolean;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
TsgcRichEditFormat __fastcall LoadFromFile(const UnicodeString aFileName, TsgcRichEditFormat aFormat = refAuto);
TsgcRichEditFormat __fastcall LoadFromStream(TStream * aStream, TsgcRichEditFormat aFormat = refAuto);
TsgcRichEditFormat __fastcall LoadFromString(const TsgcRichString aText, TsgcRichEditFormat aFormat = refAuto);
void __fastcall SaveToFile(const UnicodeString aFileName, TsgcRichEditFormat aFormat = refAuto);
void __fastcall SaveToStream(TStream * aStream, TsgcRichEditFormat aFormat = refJSON);
TsgcRichString __fastcall SaveToString(TsgcRichEditFormat aFormat = refJSON);
void __fastcall DocumentChanged();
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
void __fastcall ScrollCaretIntoView();
TsgcRichEditPageSource * __fastcall CreatePrintSource();
int __fastcall Print(const UnicodeString aPrinterName = '');
bool __fastcall PrintPreview(const UnicodeString aCaption = '');
void __fastcall ExportToPDF(const UnicodeString aFileName, bool aTagged = True);
void __fastcall ExportToPDF(TStream * aStream, bool aTagged = True);
int __fastcall ExportToPNG(const UnicodeString aFileName, int aPage = 0, double aDPI = 96);
int __fastcall ExportToPNG(TStream * aStream, int aPage = 0, double aDPI = 96);
bool __fastcall PrepareSpellMenu(const TPoint &aPoint);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `LoadFromFile` | Loads a file through the format registry. refAuto takes the format from the content or the file extension. Returns the format that was read. |
| `LoadFromStream` | Loads a stream. |
| `LoadFromString` | Loads a string. |
| `SaveToFile` | Saves the document. refAuto takes the format from the file extension. Use refDOCX to write a Word document. |
| `SaveToStream` | Saves the document to a stream. |
| `SaveToString` | Returns the document as a string in a text format. |
| `DocumentChanged` | Call it after the Document was changed outside the editing session; the control lays the document out and repaints. |
| `Clear` | Leaves an empty document with one paragraph. |
| `ExecuteCommand` | Runs a command. A command that needs a value asks Commands.OnGetParam. |
| `CommandState` | Enabled, Checked, Mixed and the current value of a command, to update toolbars. |
| `Undo` | Undoes or redoes the last editing step. |
| `Redo` | Undoes or redoes the last editing step. |
| `SelectAll` | Selects the whole document. |
| `CopyToClipboard` | Clipboard operations with the private JSON format, RTF, HTML, images and text. Paste as plain text is the command recPastePlainText. See Clipboard. |
| `CutToClipboard` | Clipboard operations with the private JSON format, RTF, HTML, images and text. Paste as plain text is the command recPastePlainText. See Clipboard. |
| `PasteFromClipboard` | Clipboard operations with the private JSON format, RTF, HTML, images and text. Paste as plain text is the command recPastePlainText. See Clipboard. |
| `ScrollCaretIntoView` | Scrolls the view so the caret is visible. |
| `CreatePrintSource` | A page source of the document with Document.PageSettings, for print and preview. The caller frees it. |
| `Print` | Prints without a dialog on the named printer. Returns the printed page count. |
| `PrintPreview` | Shows the print preview window. |
| `ExportToPDF` | Writes the document as PDF, tagged by default. The application must use sgcUIPDF_Export. An overload writes to a TStream. |
| `ExportToPNG` | Writes one page (0 based) as PNG and returns the page count. An overload writes to a TStream. |

## Method details

### LoadFromFile

Loads a file through the format registry. refAuto takes the format from the content or the file extension. Returns the format that was read.

```pascal
function LoadFromFile(const aFileName: string; aFormat: TsgcRichEditFormat = refAuto): TsgcRichEditFormat;
```

```cpp
TsgcRichEditFormat __fastcall LoadFromFile(const UnicodeString aFileName, TsgcRichEditFormat aFormat = refAuto);
```

**Returns:** TsgcRichEditFormat

### LoadFromStream

Loads a stream.

```pascal
function LoadFromStream(aStream: TStream; aFormat: TsgcRichEditFormat = refAuto): TsgcRichEditFormat;
```

```cpp
TsgcRichEditFormat __fastcall LoadFromStream(TStream * aStream, TsgcRichEditFormat aFormat = refAuto);
```

**Returns:** TsgcRichEditFormat

### LoadFromString

Loads a string.

```pascal
function LoadFromString(const aText: TsgcRichString; aFormat: TsgcRichEditFormat = refAuto): TsgcRichEditFormat;
```

```cpp
TsgcRichEditFormat __fastcall LoadFromString(const TsgcRichString aText, TsgcRichEditFormat aFormat = refAuto);
```

**Returns:** TsgcRichEditFormat

### SaveToFile

Saves the document. refAuto takes the format from the file extension. Use refDOCX to write a Word document.

```pascal
procedure SaveToFile(const aFileName: string; aFormat: TsgcRichEditFormat = refAuto);
```

```cpp
void __fastcall SaveToFile(const UnicodeString aFileName, TsgcRichEditFormat aFormat = refAuto);
```

### SaveToStream

Saves the document to a stream.

```pascal
procedure SaveToStream(aStream: TStream; aFormat: TsgcRichEditFormat = refJSON);
```

```cpp
void __fastcall SaveToStream(TStream * aStream, TsgcRichEditFormat aFormat = refJSON);
```

### SaveToString

Returns the document as a string in a text format.

```pascal
function SaveToString(aFormat: TsgcRichEditFormat = refJSON): TsgcRichString;
```

```cpp
TsgcRichString __fastcall SaveToString(TsgcRichEditFormat aFormat = refJSON);
```

**Returns:** TsgcRichString

### DocumentChanged

Call it after the Document was changed outside the editing session; the control lays the document out and repaints.

```pascal
procedure DocumentChanged;
```

```cpp
void __fastcall DocumentChanged();
```

### Clear

Leaves an empty document with one paragraph.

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

Enabled, Checked, Mixed and the current value of a command, to update toolbars.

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

Clipboard operations with the private JSON format, RTF, HTML, images and text. Paste as plain text is the command recPastePlainText. See Clipboard.

```pascal
procedure CopyToClipboard;
```

```cpp
void __fastcall CopyToClipboard();
```

### CutToClipboard

Clipboard operations with the private JSON format, RTF, HTML, images and text. Paste as plain text is the command recPastePlainText. See Clipboard.

```pascal
procedure CutToClipboard;
```

```cpp
void __fastcall CutToClipboard();
```

### PasteFromClipboard

Clipboard operations with the private JSON format, RTF, HTML, images and text. Paste as plain text is the command recPastePlainText. See Clipboard.

```pascal
procedure PasteFromClipboard;
```

```cpp
void __fastcall PasteFromClipboard();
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

A page source of the document with Document.PageSettings, for print and preview. The caller frees it.

```pascal
function CreatePrintSource: TsgcRichEditPageSource;
```

```cpp
TsgcRichEditPageSource * __fastcall CreatePrintSource();
```

**Returns:** TsgcRichEditPageSource

### Print

Prints without a dialog on the named printer. Returns the printed page count.

```pascal
function Print(const aPrinterName: string = ''): Integer;
```

```cpp
int __fastcall Print(const UnicodeString aPrinterName = '');
```

**Returns:** Integer

### PrintPreview

Shows the print preview window.

```pascal
function PrintPreview(const aCaption: string = ''): Boolean;
```

```cpp
bool __fastcall PrintPreview(const UnicodeString aCaption = '');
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
function ExportToPNG(const aFileName: string; aPage: Integer = 0; aDPI: Double = 96): Integer;
function ExportToPNG(aStream: TStream; aPage: Integer = 0; aDPI: Double = 96): Integer;
```

```cpp
int __fastcall ExportToPNG(const UnicodeString aFileName, int aPage = 0, double aDPI = 96);
int __fastcall ExportToPNG(TStream * aStream, int aPage = 0, double aDPI = 96);
```

**Returns:** Integer

