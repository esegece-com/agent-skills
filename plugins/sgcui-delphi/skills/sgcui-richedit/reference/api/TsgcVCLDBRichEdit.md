# TsgcVCLDBRichEdit

unit: sgcRichEdit_VCL_DB

Add `sgcRichEdit_VCL_DB` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Binding: TsgcRichEditDataBinding (read-only)` | [TsgcRichEditDataBinding](../types/TsgcRichEditDataBinding.md) | `__property TsgcRichEditDataBinding * Binding /* read-only */;` |
| `Field: TField (read-only)` | `TField` | `__property TField * Field /* read-only */;` |
| `Modified: Boolean (read-only)` | `Boolean` | `__property bool Modified /* read-only */;` |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` |
| `DataField: string` | `string` | `__property UnicodeString DataField;` |
| `FieldFormat: TsgcRichEditFormat` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) | `__property TsgcRichEditFormat FieldFormat;` |
| `FieldEncoding: TsgcRichFieldEncoding` | [TsgcRichFieldEncoding](../types/TsgcRichFieldEncoding.md) | `__property TsgcRichFieldEncoding FieldEncoding;` |
| `AutoDisplay: Boolean` | `Boolean` | `__property bool AutoDisplay;` |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `AutoOpenLinks: Boolean` | `Boolean` | `__property bool AutoOpenLinks;` |
| `BorderStyle: TBorderStyle` | `TBorderStyle` | `__property TBorderStyle BorderStyle;` |
| `Color` |  | `__property Color;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |
| `DocumentWidth: Double` | `Double` | `__property double DocumentWidth;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `LogicalCaret: Boolean` | `Boolean` | `__property bool LogicalCaret;` |
| `ParentColor: Boolean` | `Boolean` | `__property bool ParentColor;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `ShowSpelling: Boolean` | `Boolean` | `__property bool ShowSpelling;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Zoom: Double` | `Double` | `__property double Zoom;` |
| `Document: TsgcRichDocument` | [TsgcRichDocument](../types/TsgcRichDocument.md) | `__property TsgcRichDocument * Document;` |
| `FontRegistry: TsgcRichFontRegistry` | [TsgcRichFontRegistry](../types/TsgcRichFontRegistry.md) | `__property TsgcRichFontRegistry * FontRegistry;` |
| `Controller: TsgcRichEditController (read-only)` | [TsgcRichEditController](../types/TsgcRichEditController.md) | `__property TsgcRichEditController * Controller /* read-only */;` |
| `Commands: TsgcRichEditCommands (read-only)` | [TsgcRichEditCommands](../types/TsgcRichEditCommands.md) | `__property TsgcRichEditCommands * Commands /* read-only */;` |
| `Selection: TsgcRichSelection (read-only)` | [TsgcRichSelection](../types/TsgcRichSelection.md) | `__property TsgcRichSelection Selection /* read-only */;` |
| `SelText: TsgcRichString (read-only)` | `TsgcRichString` | `__property TsgcRichString SelText /* read-only */;` |
| `Text: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString Text;` |
| `PlainText: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString PlainText;` |
| `AsText: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsText;` |
| `AsJSON: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsJSON;` |
| `AsHTML: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsHTML;` |
| `AsRTF: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsRTF;` |
| `AsMarkdown: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsMarkdown;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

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
function SaveToString(aFormat: TsgcRichEditFormat = refJSON) : TsgcRichString;
procedure DocumentChanged;
procedure Clear;
function ExecuteCommand(aCommand: TsgcRichEditCommand): Boolean;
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
function ExportToPNG(const aFileName: string; aPage: Integer = 0; aDPI: Double = 96): Integer;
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
int __fastcall ExportToPNG(const UnicodeString aFileName, int aPage = 0, double aDPI = 96);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

