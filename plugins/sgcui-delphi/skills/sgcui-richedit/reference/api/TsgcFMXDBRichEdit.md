# TsgcFMXDBRichEdit

unit: sgcRichEdit_FMX_DB

Add `sgcRichEdit_FMX_DB` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcRichEdit_FMX_DB. **Packages:** sgcRichEditFMX (runtime) and dclsgcRichEditFMX (design time). **Palette page:** SGC RichEdit. Delphi XE6 and later.

The data-aware FireMonkey rich text editor, the FMX twin of TsgcVCLDBRichEdit with the same rules. It is a TsgcFMXCustomRichEdit, so it has every method and the document properties of TsgcFMXRichEdit, and its document follows a memo, wide memo, BLOB or string field through a TsgcRichEditDataBinding. No LiveBindings are needed.

### Other published properties

| Group | Properties |
| --- | --- |
| Appearance | Theme, Color, ShowSpelling, Zoom, DocumentWidth, MaxFPS |
| Spelling | SpellChecker, with ShowSpelling. See Spell Checking. |
| Standard | Align, Anchors, CanFocus (default True), ClipChildren (default True), Enabled, Height, HitTest (default True), Margins, Opacity, Padding, PopupMenu, Position, Size (Delphi 10.1 Berlin and later), TabOrder, TabStop, Touch, Visible, Width |

### Behaviour

- Every load of the binding places the caret at the start and scrolls to the top. A null field shows one empty paragraph.
- The first change of the user puts the dataset in edit mode and marks the binding modified.
- The focus loss writes the field once. A field that refuses the document raises an exception and the focus returns to the editor. The dataset writes a pending document before it posts.
- Escape reloads a modified document from the field when no IME composition is active.
- The FMX font registry is shared, so the controller is never created again and the binding lives as long as the control.
- The document is not written to the form file.

**Methods**

All the methods of TsgcFMXRichEdit, plus Binding.LoadDocument (load the field now), Binding.Reset (reload the field and drop the changes), Binding.Commit (write a changed document now) and Binding.StorageFormat (the format the next write uses).

**Events**

OnChange, OnSelectionChange, OnLinkClick and OnContextMenu, as in TsgcFMXRichEdit, plus OnEnter, OnExit, OnKeyDown, OnKeyUp, OnMouseDown, OnMouseMove, OnMouseUp, OnMouseWheel and OnGesture.

### Example

```pascal
uses
  sgcRichEdit_Formats, sgcRichEdit_FMX_DB;

procedure TfrmNotes.FormCreate(Sender: TObject);
begin
  sgcDBRichEdit1.DataSource := dsTickets;
  sgcDBRichEdit1.DataField := 'BODY';
  // native JSON keeps every feature of the document
  sgcDBRichEdit1.FieldFormat := refJSON;
  sgcDBRichEdit1.AutoDisplay := False;
end;

procedure TfrmNotes.btnShowClick(Sender: TObject);
begin
  sgcDBRichEdit1.Binding.LoadDocument;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Binding: TsgcRichEditDataBinding (read-only)` | [TsgcRichEditDataBinding](../types/TsgcRichEditDataBinding.md) | `__property TsgcRichEditDataBinding * Binding /* read-only */;` | The data binding: Link, LoadDocument, Reset, Commit and StorageFormat. FireMonkey has no CM_GETDATALINK, so Binding.Link gives the data link. |
| `Field: TField (read-only)` | `TField` | `__property TField * Field /* read-only */;` | The bound field, nil while the link is inactive. |
| `Modified: Boolean (read-only)` | `Boolean` | `__property bool Modified /* read-only */;` | The document differs from the field. Read only here; it reflects the binding while a field is bound, else the editing session. |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` | The data source of the dataset. Removing the DataSource clears the document. |
| `DataField: string` | `string` | `__property UnicodeString DataField;` | The memo, wide memo, BLOB or string field that holds the document. |
| `FieldFormat: TsgcRichEditFormat` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) | `__property TsgcRichEditFormat FieldFormat;` | The format of the field content. refAuto (default) detects the format on read and writes back the format that was read, native JSON for an empty field. refDOCX and refPDF cannot be used for a field. |
| `FieldEncoding: TsgcRichFieldEncoding` | [TsgcRichFieldEncoding](../types/TsgcRichFieldEncoding.md) | `__property TsgcRichFieldEncoding FieldEncoding;` | The text encoding of the field: rfeAuto (default), rfeUTF8, rfeANSI or rfeUTF16 (little endian with a BOM). |
| `AutoDisplay: Boolean` | `Boolean` | `__property bool AutoDisplay;` | True (default) loads the field on every record change. False: a BLOB or memo field is not read on a record change; the editor shows the display label of the field in brackets, read only, and a double click, a double tap or Enter loads the field. |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` | True keeps the editor read only. The editor is also read only while the field cannot be modified: no dataset, a read only dataset or field, or a document that was not loaded. Default False. |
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
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |  |
| `Color: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor Color;` |  |
| `Zoom: Double` | `Double` | `__property double Zoom;` |  |
| `DocumentWidth: Double` | `Double` | `__property double DocumentWidth;` |  |
| `ShowSpelling: Boolean` | `Boolean` | `__property bool ShowSpelling;` |  |
| `SpellChecker: TsgcUISpellChecker` | [TsgcUISpellChecker](../types/TsgcUISpellChecker.md) | `__property TsgcUISpellChecker * SpellChecker;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |  |
| `SpellMenu: TsgcFMXSpellPopupMenu (read-only)` | [TsgcFMXSpellPopupMenu](../types/TsgcFMXSpellPopupMenu.md) | `__property TsgcFMXSpellPopupMenu * SpellMenu /* read-only */;` |  |
| `Document: TsgcRichDocument (read-only)` | [TsgcRichDocument](../types/TsgcRichDocument.md) | `__property TsgcRichDocument * Document /* read-only */;` |  |
| `FontRegistry: TsgcRichFontRegistry (read-only)` | [TsgcRichFontRegistry](../types/TsgcRichFontRegistry.md) | `__property TsgcRichFontRegistry * FontRegistry /* read-only */;` |  |
| `Controller: TsgcRichEditController (read-only)` | [TsgcRichEditController](../types/TsgcRichEditController.md) | `__property TsgcRichEditController * Controller /* read-only */;` |  |
| `Renderer: TsgcRichRenderer (read-only)` | [TsgcRichRenderer](../types/TsgcRichRenderer.md) | `__property TsgcRichRenderer * Renderer /* read-only */;` |  |
| `TextInput: TsgcFMXRichTextInput (read-only)` | [TsgcFMXRichTextInput](../types/TsgcFMXRichTextInput.md) | `__property TsgcFMXRichTextInput * TextInput /* read-only */;` |  |
| `Commands: TsgcRichEditCommands (read-only)` | [TsgcRichEditCommands](../types/TsgcRichEditCommands.md) | `__property TsgcRichEditCommands * Commands /* read-only */;` |  |
| `Selection: TsgcRichSelection (read-only)` | [TsgcRichSelection](../types/TsgcRichSelection.md) | `__property TsgcRichSelection Selection /* read-only */;` |  |
| `SelText: TsgcRichString (read-only)` | `TsgcRichString` | `__property TsgcRichString SelText /* read-only */;` |  |
| `PlainText: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString PlainText;` |  |
| `Text: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString Text;` |  |
| `AsText: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsText;` |  |
| `AsJSON: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsJSON;` |  |
| `AsHTML: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsHTML;` |  |
| `AsRTF: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsRTF;` |  |
| `AsMarkdown: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsMarkdown;` |  |
| `TouchMode: Boolean` | `Boolean` | `__property bool TouchMode;` |  |
| `HandlesVisible: Boolean` | `Boolean` | `__property bool HandlesVisible;` |  |
| `CaretBlinkOn: Boolean (read-only)` | `Boolean` | `__property bool CaretBlinkOn /* read-only */;` |  |
| `ScrollBarVisibleV: Boolean (read-only)` | `Boolean` | `__property bool ScrollBarVisibleV /* read-only */;` |  |
| `ScrollBarVisibleH: Boolean (read-only)` | `Boolean` | `__property bool ScrollBarVisibleH /* read-only */;` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` |
| `OnLinkClick: TsgcRichLinkEvent` | [TsgcRichLinkEvent](../types/TsgcRichLinkEvent.md) | `__property TsgcRichLinkEvent OnLinkClick;` |
| `OnContextMenu: TsgcFMXRichContextMenuEvent` | [TsgcFMXRichContextMenuEvent](../types/TsgcFMXRichContextMenuEvent.md) | `__property TsgcFMXRichContextMenuEvent OnContextMenu;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |
| `OnGesture` |  | `__property OnGesture;` |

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

