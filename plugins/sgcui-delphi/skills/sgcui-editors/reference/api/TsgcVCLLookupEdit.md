# TsgcVCLLookupEdit

unit: sgcEditors_VCL_Lookup

Add `sgcEditors_VCL_Lookup` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Items: TStrings` | `TStrings` | `__property TStrings * Items;` |
| `ColumnDelimiter: Char` | `Char` | `__property wchar_t ColumnDelimiter;` |
| `Columns: TsgcLookupColumns` | [TsgcLookupColumns](../types/TsgcLookupColumns.md) | `__property TsgcLookupColumns * Columns;` |
| `KeyColumn: Integer` | `Integer` | `__property int KeyColumn;` |
| `DisplayColumn: Integer` | `Integer` | `__property int DisplayColumn;` |
| `KeyValue: string` | `string` | `__property UnicodeString KeyValue;` |
| `MatchMode: TsgcEditorMatchMode` | [TsgcEditorMatchMode](../types/TsgcEditorMatchMode.md) | `__property TsgcEditorMatchMode MatchMode;` |
| `CaseSensitive: Boolean` | `Boolean` | `__property bool CaseSensitive;` |
| `DropDownRows: Integer` | `Integer` | `__property int DropDownRows;` |
| `DropDownWidth: Integer` | `Integer` | `__property int DropDownWidth;` |
| `ShowHeader: Boolean` | `Boolean` | `__property bool ShowHeader;` |
| `PickOnly: Boolean` | `Boolean` | `__property bool PickOnly;` |
| `TextHint: string` | `string` | `__property UnicodeString TextHint;` |
| `Buttons: TsgcEditorButtons` | [TsgcEditorButtons](../types/TsgcEditorButtons.md) | `__property TsgcEditorButtons * Buttons;` |
| `Text: string (read-only)` | `string` | `__property UnicodeString Text /* read-only */;` |
| `ItemIndex: Integer` | `Integer` | `__property int ItemIndex;` |
| `LookupModel: TsgcLookupEditModel (read-only)` | [TsgcLookupEditModel](../types/TsgcLookupEditModel.md) | `__property TsgcLookupEditModel * LookupModel /* read-only */;` |
| `ButtonModel: TsgcButtonEditModel (read-only)` | [TsgcButtonEditModel](../types/TsgcButtonEditModel.md) | `__property TsgcButtonEditModel * ButtonModel /* read-only */;` |
| `DroppedDown: Boolean` | `Boolean` | `__property bool DroppedDown;` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` | `__property TFormatSettings FormatSettings;` |
| `Model: TsgcEditorModel (read-only)` | [TsgcEditorModel](../types/TsgcEditorModel.md) | `__property TsgcEditorModel * Model /* read-only */;` |
| `InnerEdit: TsgcVCLEditorInnerEdit (read-only)` | [TsgcVCLEditorInnerEdit](../types/TsgcVCLEditorInnerEdit.md) | `__property TsgcVCLEditorInnerEdit * InnerEdit /* read-only */;` |
| `Popup: TsgcVCLEditorPopup (read-only)` | [TsgcVCLEditorPopup](../types/TsgcVCLEditorPopup.md) | `__property TsgcVCLEditorPopup * Popup /* read-only */;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * TextStyle;` |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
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
| `OnButtonClick: TsgcEditorButtonClickEvent` | [TsgcEditorButtonClickEvent](../types/TsgcEditorButtonClickEvent.md) | `__property TsgcEditorButtonClickEvent OnButtonClick;` |
| `OnDrawButton: TsgcEditorDrawButtonEvent` | [TsgcEditorDrawButtonEvent](../types/TsgcEditorDrawButtonEvent.md) | `__property TsgcEditorDrawButtonEvent OnDrawButton;` |
| `OnGetItems: TsgcEditorLookupGetItemsEvent` | [TsgcEditorLookupGetItemsEvent](../types/TsgcEditorLookupGetItemsEvent.md) | `__property TsgcEditorLookupGetItemsEvent OnGetItems;` |
| `OnNotInList: TsgcEditorLookupNotInListEvent` | [TsgcEditorLookupNotInListEvent](../types/TsgcEditorLookupNotInListEvent.md) | `__property TsgcEditorLookupNotInListEvent OnNotInList;` |
| `OnDropDown: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDropDown;` |
| `OnCloseUp: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnCloseUp;` |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` | `__property TKeyPressEvent OnKeyPress;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |

## Methods

Delphi

```pascal
function SmartPasteFieldType: TsgcUISmartPasteFieldType;
function SmartPasteGetValue: string;
function SmartPasteSetValue(const aValue: string): Boolean;
procedure SmartPasteAllowedValues(aList: TStrings);
procedure SetBounds(aLeft, aTop, aWidth, aHeight: Integer);
procedure GetChildren(Proc: TGetChildProc; Root: TComponent);
function Focused: Boolean;
procedure DropDown;
procedure CloseUp(aAccept: Boolean);
function ValidationCheck(out aMessage: string): Boolean;
procedure ValidationSetState(const aMessage: string; aRequired: Boolean);
function ValidationGetValue: string;
procedure SaveToPNG(aStream: TStream; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aScale: Double = 1);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
TsgcUISmartPasteFieldType __fastcall SmartPasteFieldType();
UnicodeString __fastcall SmartPasteGetValue();
bool __fastcall SmartPasteSetValue(const UnicodeString aValue);
void __fastcall SmartPasteAllowedValues(TStrings * aList);
void __fastcall SetBounds(int aLeft, int aTop, int aWidth, int aHeight);
void __fastcall GetChildren(TGetChildProc Proc, TComponent * Root);
bool __fastcall Focused();
void __fastcall DropDown();
void __fastcall CloseUp(bool aAccept);
bool __fastcall ValidationCheck(UnicodeString &aMessage);
void __fastcall ValidationSetState(const UnicodeString aMessage, bool aRequired);
UnicodeString __fastcall ValidationGetValue();
void __fastcall SaveToPNG(TStream * aStream, double aScale = 1);
void __fastcall SaveToPNG(const UnicodeString aFileName, double aScale = 1);
void __fastcall SaveToSVG(TStream * aStream, double aScale = 1);
void __fastcall SaveToSVG(const UnicodeString aFileName, double aScale = 1);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

