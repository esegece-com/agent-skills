# TsgcVCLDBRichEdit

unit: sgcRichEdit_VCL_DB

Add `sgcRichEdit_VCL_DB` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcRichEdit_VCL_DB. **Packages:** sgcRichEdit (runtime) and dclsgcRichEdit (design time). **Palette page:** SGC RichEdit.

The data-aware VCL rich text editor. It is a TsgcVCLCustomRichEdit, so it has every method and the document properties of TsgcVCLRichEdit, and its document follows a memo, wide memo, BLOB or string field through a TsgcRichEditDataBinding, with the rules of the sgcEditors DB memo.

### Other published properties

| Group | Properties |
| --- | --- |
| Appearance | Theme, Color (default clWhite), BorderStyle, ShowSpelling, Zoom, DocumentWidth |
| Spelling | SpellChecker, with ShowSpelling. See Spell Checking. |
| Behaviour | AutoOpenLinks, LogicalCaret |
| Standard | Align, Anchors, Constraints, Cursor (default crIBeam), Enabled, Hint, ParentColor (default False), ParentShowHint, PopupMenu, ShowHint, TabOrder, TabStop (default True), Visible |

They work as in TsgcVCLRichEdit.

### Behaviour

- Every load of the binding (scroll, cancel, post, Reset, LoadDocument) places the caret at the start and scrolls to the top. A null field shows one empty paragraph.
- The first change of the user puts the dataset in edit mode and marks the binding modified.
- The focus loss writes the field once. A field that refuses the document raises an exception and the focus stays in the editor, as with TDBMemo. The dataset writes a pending document before it posts.
- Escape reloads a modified document from the field (when no IME composition is active), then reaches the form.
- The control answers CM_GETDATALINK with Binding.Link.
- The document is not written to the form file, and the control has no component editor: its document always comes from the field.
- Setting FontRegistry creates the controller again; a pending change is written first and the binding is created again with the same settings.

**Events**

OnChange, OnSelectionChange, OnLinkClick and OnContextMenu, as in TsgcVCLRichEdit, plus OnClick, OnContextPopup, OnDblClick, OnEnter, OnExit, OnKeyDown, OnKeyPress, OnKeyUp, OnMouseDown, OnMouseMove, OnMouseUp, OnMouseWheel and OnResize.

### Example

```pascal
uses
  sgcRichEdit_Formats, sgcRichEdit_VCL_DB, sgcRichEdit_RTF_Reader,
  sgcRichEdit_RTF_Writer;

procedure TfrmNotes.FormCreate(Sender: TObject);
begin
  // the NOTES memo field holds RTF documents
  sgcDBRichEdit1.DataSource := dsCustomers;
  sgcDBRichEdit1.DataField := 'NOTES';
  sgcDBRichEdit1.FieldFormat := refRTF;
end;

procedure TfrmNotes.btnSaveClick(Sender: TObject);
begin
  sgcDBRichEdit1.Binding.Commit;
  if qryCustomers.State in dsEditModes then
    qryCustomers.Post;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Binding: TsgcRichEditDataBinding (read-only)` | [TsgcRichEditDataBinding](../types/TsgcRichEditDataBinding.md) | `__property TsgcRichEditDataBinding * Binding /* read-only */;` | The data binding: Link (the TDataLink), LoadDocument, Reset, Commit and StorageFormat (the format the next write uses). |
| `Field: TField (read-only)` | `TField` | `__property TField * Field /* read-only */;` | The bound field, nil while the link is inactive. |
| `Modified: Boolean (read-only)` | `Boolean` | `__property bool Modified /* read-only */;` | The document differs from the field. Read only here; it reflects the binding while a field is bound, else the editing session. |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` | The data source of the dataset. Removing the DataSource clears the document. |
| `DataField: string` | `string` | `__property UnicodeString DataField;` | The memo, wide memo, BLOB or string field that holds the document. |
| `FieldFormat: TsgcRichEditFormat` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) | `__property TsgcRichEditFormat FieldFormat;` | The format of the field content. refAuto (default) detects the format on read and writes back the format that was read, native JSON for an empty field. refDOCX and refPDF cannot be used for a field. |
| `FieldEncoding: TsgcRichFieldEncoding` | [TsgcRichFieldEncoding](../types/TsgcRichFieldEncoding.md) | `__property TsgcRichFieldEncoding FieldEncoding;` | The text encoding of the field: rfeAuto (default), rfeUTF8, rfeANSI or rfeUTF16 (little endian with a BOM). |
| `AutoDisplay: Boolean` | `Boolean` | `__property bool AutoDisplay;` | True (default) loads the field on every record change. False: a BLOB or memo field is not read on a record change; the editor shows the display label of the field in brackets, read only, and a double click or Enter loads the field. |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` | True keeps the editor read only. The editor is also read only while the field cannot be modified: no dataset, a read only dataset or field, or a document that was not loaded. Default False. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `AutoOpenLinks: Boolean` | `Boolean` | `__property bool AutoOpenLinks;` |  |
| `BorderStyle: TBorderStyle` | `TBorderStyle` | `__property TBorderStyle BorderStyle;` |  |
| `Color` |  | `__property Color;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |  |
| `DocumentWidth: Double` | `Double` | `__property double DocumentWidth;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |  |
| `LogicalCaret: Boolean` | `Boolean` | `__property bool LogicalCaret;` |  |
| `ParentColor: Boolean` | `Boolean` | `__property bool ParentColor;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `ShowSpelling: Boolean` | `Boolean` | `__property bool ShowSpelling;` |  |
| `SpellChecker: TsgcUISpellChecker` | [TsgcUISpellChecker](../types/TsgcUISpellChecker.md) | `__property TsgcUISpellChecker * SpellChecker;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Zoom: Double` | `Double` | `__property double Zoom;` |  |
| `SpellMenu: TsgcVCLSpellPopupMenu (read-only)` | [TsgcVCLSpellPopupMenu](../types/TsgcVCLSpellPopupMenu.md) | `__property TsgcVCLSpellPopupMenu * SpellMenu /* read-only */;` |  |
| `Document: TsgcRichDocument` | [TsgcRichDocument](../types/TsgcRichDocument.md) | `__property TsgcRichDocument * Document;` |  |
| `FontRegistry: TsgcRichFontRegistry` | [TsgcRichFontRegistry](../types/TsgcRichFontRegistry.md) | `__property TsgcRichFontRegistry * FontRegistry;` |  |
| `Controller: TsgcRichEditController (read-only)` | [TsgcRichEditController](../types/TsgcRichEditController.md) | `__property TsgcRichEditController * Controller /* read-only */;` |  |
| `Commands: TsgcRichEditCommands (read-only)` | [TsgcRichEditCommands](../types/TsgcRichEditCommands.md) | `__property TsgcRichEditCommands * Commands /* read-only */;` |  |
| `Selection: TsgcRichSelection (read-only)` | [TsgcRichSelection](../types/TsgcRichSelection.md) | `__property TsgcRichSelection Selection /* read-only */;` |  |
| `SelText: TsgcRichString (read-only)` | `TsgcRichString` | `__property TsgcRichString SelText /* read-only */;` |  |
| `Text: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString Text;` |  |
| `PlainText: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString PlainText;` |  |
| `AsText: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsText;` |  |
| `AsJSON: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsJSON;` |  |
| `AsHTML: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsHTML;` |  |
| `AsRTF: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsRTF;` |  |
| `AsMarkdown: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsMarkdown;` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnContextMenu: TsgcRichEditContextMenuEvent` | [TsgcRichEditContextMenuEvent](../types/TsgcRichEditContextMenuEvent.md) | `__property TsgcRichEditContextMenuEvent OnContextMenu;` |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` | `__property TKeyPressEvent OnKeyPress;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnLinkClick: TsgcRichEditLinkClickEvent` | [TsgcRichEditLinkClickEvent](../types/TsgcRichEditLinkClickEvent.md) | `__property TsgcRichEditLinkClickEvent OnLinkClick;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` |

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

