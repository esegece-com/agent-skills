# TsgcFMXDBRichEdit

unit: sgcRichEdit_FMX_DB

Add `sgcRichEdit_FMX_DB` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
| `CanFocus` |  | `__property CanFocus;` |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Height` |  | `__property Height;` |
| `HitTest` |  | `__property HitTest;` |
| `Margins` |  | `__property Margins;` |
| `Opacity` |  | `__property Opacity;` |
| `Padding` |  | `__property Padding;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Touch` |  | `__property Touch;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `Color: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor Color;` |
| `Zoom: Double` | `Double` | `__property double Zoom;` |
| `DocumentWidth: Double` | `Double` | `__property double DocumentWidth;` |
| `ShowSpelling: Boolean` | `Boolean` | `__property bool ShowSpelling;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `Document: TsgcRichDocument (read-only)` | [TsgcRichDocument](../types/TsgcRichDocument.md) | `__property TsgcRichDocument * Document /* read-only */;` |
| `FontRegistry: TsgcRichFontRegistry (read-only)` | [TsgcRichFontRegistry](../types/TsgcRichFontRegistry.md) | `__property TsgcRichFontRegistry * FontRegistry /* read-only */;` |
| `Controller: TsgcRichEditController (read-only)` | [TsgcRichEditController](../types/TsgcRichEditController.md) | `__property TsgcRichEditController * Controller /* read-only */;` |
| `Renderer: TsgcRichRenderer (read-only)` | [TsgcRichRenderer](../types/TsgcRichRenderer.md) | `__property TsgcRichRenderer * Renderer /* read-only */;` |
| `TextInput: TsgcFMXRichTextInput (read-only)` | [TsgcFMXRichTextInput](../types/TsgcFMXRichTextInput.md) | `__property TsgcFMXRichTextInput * TextInput /* read-only */;` |
| `Commands: TsgcRichEditCommands (read-only)` | [TsgcRichEditCommands](../types/TsgcRichEditCommands.md) | `__property TsgcRichEditCommands * Commands /* read-only */;` |
| `Selection: TsgcRichSelection (read-only)` | [TsgcRichSelection](../types/TsgcRichSelection.md) | `__property TsgcRichSelection Selection /* read-only */;` |
| `SelText: TsgcRichString (read-only)` | `TsgcRichString` | `__property TsgcRichString SelText /* read-only */;` |
| `PlainText: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString PlainText;` |
| `Text: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString Text;` |
| `AsText: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsText;` |
| `AsJSON: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsJSON;` |
| `AsHTML: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsHTML;` |
| `AsRTF: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsRTF;` |
| `AsMarkdown: TsgcRichString` | `TsgcRichString` | `__property TsgcRichString AsMarkdown;` |
| `TouchMode: Boolean` | `Boolean` | `__property bool TouchMode;` |
| `HandlesVisible: Boolean` | `Boolean` | `__property bool HandlesVisible;` |
| `CaretBlinkOn: Boolean (read-only)` | `Boolean` | `__property bool CaretBlinkOn /* read-only */;` |
| `ScrollBarVisibleV: Boolean (read-only)` | `Boolean` | `__property bool ScrollBarVisibleV /* read-only */;` |
| `ScrollBarVisibleH: Boolean (read-only)` | `Boolean` | `__property bool ScrollBarVisibleH /* read-only */;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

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
function LoadFromStream(aStream: TStream; aFormat: TsgcRichEditFormat = refAuto): TsgcRichEditFormat;
procedure SaveToStream(aStream: TStream; aFormat: TsgcRichEditFormat = refJSON);
function LoadFromFile(const aFileName: string; aFormat: TsgcRichEditFormat = refAuto): TsgcRichEditFormat;
procedure SaveToFile(const aFileName: string; aFormat: TsgcRichEditFormat = refAuto);
function LoadFromString(const aText: TsgcRichString; aFormat: TsgcRichEditFormat = refAuto): TsgcRichEditFormat;
function SaveToString(aFormat: TsgcRichEditFormat = refJSON) : TsgcRichString;
procedure Clear;
function ExecuteCommand(aCommand: TsgcRichEditCommand): Boolean;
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
function ExportToPNG(aStream: TStream; aPage: Integer = 0; aDPI: Double = 96): Integer;
class function DetectPixelOrder(var aData: TBitmapData) : TsgcUIFMXPixelOrder;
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
TsgcRichEditFormat __fastcall LoadFromStream(TStream * aStream, TsgcRichEditFormat aFormat = refAuto);
void __fastcall SaveToStream(TStream * aStream, TsgcRichEditFormat aFormat = refJSON);
TsgcRichEditFormat __fastcall LoadFromFile(const UnicodeString aFileName, TsgcRichEditFormat aFormat = refAuto);
void __fastcall SaveToFile(const UnicodeString aFileName, TsgcRichEditFormat aFormat = refAuto);
TsgcRichEditFormat __fastcall LoadFromString(const TsgcRichString aText, TsgcRichEditFormat aFormat = refAuto);
TsgcRichString __fastcall SaveToString(TsgcRichEditFormat aFormat = refJSON);
void __fastcall Clear();
bool __fastcall ExecuteCommand(TsgcRichEditCommand aCommand);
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
int __fastcall ExportToPNG(TStream * aStream, int aPage = 0, double aDPI = 96);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

