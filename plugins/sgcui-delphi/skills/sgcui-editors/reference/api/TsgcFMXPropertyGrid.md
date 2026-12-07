# TsgcFMXPropertyGrid

unit: sgcEditors_FMX_PropertyGrid

Add `sgcEditors_FMX_PropertyGrid` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `SelectedObject: TPersistent` | `TPersistent` | `__property TPersistent * SelectedObject;` |
| `SelectedRow: TsgcPropertyGridRow` | [TsgcPropertyGridRow](../types/TsgcPropertyGridRow.md) | `__property TsgcPropertyGridRow * SelectedRow;` |
| `Inspector: TsgcPropertyGridInspector (read-only)` | [TsgcPropertyGridInspector](../types/TsgcPropertyGridInspector.md) | `__property TsgcPropertyGridInspector * Inspector /* read-only */;` |
| `GridModel: TsgcPropertyGridModel (read-only)` | [TsgcPropertyGridModel](../types/TsgcPropertyGridModel.md) | `__property TsgcPropertyGridModel * GridModel /* read-only */;` |
| `Editor: TControl (read-only)` | `TControl` | `__property TControl * Editor /* read-only */;` |
| `SearchBox: TsgcFMXSearchEdit (read-only)` | [TsgcFMXSearchEdit](../types/TsgcFMXSearchEdit.md) | `__property TsgcFMXSearchEdit * SearchBox /* read-only */;` |
| `View: TsgcPropertyGridView` | [TsgcPropertyGridView](../types/TsgcPropertyGridView.md) | `__property TsgcPropertyGridView View;` |
| `FilterText: string` | `string` | `__property UnicodeString FilterText;` |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` |
| `MaxDepth: Integer` | `Integer` | `__property int MaxDepth;` |
| `Categories: TStrings` | `TStrings` | `__property TStrings * Categories;` |
| `Descriptions: TStrings` | `TStrings` | `__property TStrings * Descriptions;` |
| `ShowToolbar: Boolean` | `Boolean` | `__property bool ShowToolbar;` |
| `ShowSearch: Boolean` | `Boolean` | `__property bool ShowSearch;` |
| `ShowDescription: Boolean` | `Boolean` | `__property bool ShowDescription;` |
| `DescriptionHeight: Integer` | `Integer` | `__property int DescriptionHeight;` |
| `SplitterPosition: Integer` | `Integer` | `__property int SplitterPosition;` |
| `RowHeight: Integer` | `Integer` | `__property int RowHeight;` |
| `BooleanStyle: TsgcPropertyGridBooleanStyle` | [TsgcPropertyGridBooleanStyle](../types/TsgcPropertyGridBooleanStyle.md) | `__property TsgcPropertyGridBooleanStyle BooleanStyle;` |
| `DroppedDown: Boolean` | `Boolean` | `__property bool DroppedDown;` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` | `__property TFormatSettings FormatSettings;` |
| `Model: TsgcEditorModel (read-only)` | [TsgcEditorModel](../types/TsgcEditorModel.md) | `__property TsgcEditorModel * Model /* read-only */;` |
| `InnerEdit: TsgcFMXEditorInnerEdit (read-only)` | [TsgcFMXEditorInnerEdit](../types/TsgcFMXEditorInnerEdit.md) | `__property TsgcFMXEditorInnerEdit * InnerEdit /* read-only */;` |
| `Popup: TsgcFMXEditorPopup (read-only)` | [TsgcFMXEditorPopup](../types/TsgcFMXEditorPopup.md) | `__property TsgcFMXEditorPopup * Popup /* read-only */;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * TextStyle;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `CanFocus` |  | `__property CanFocus;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Height` |  | `__property Height;` |
| `HitTest` |  | `__property HitTest;` |
| `Margins` |  | `__property Margins;` |
| `Opacity` |  | `__property Opacity;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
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
| `OnPropertyChanging: TsgcPropertyGridChangingEvent` | [TsgcPropertyGridChangingEvent](../types/TsgcPropertyGridChangingEvent.md) | `__property TsgcPropertyGridChangingEvent OnPropertyChanging;` |
| `OnPropertyChanged: TsgcPropertyGridChangedEvent` | [TsgcPropertyGridChangedEvent](../types/TsgcPropertyGridChangedEvent.md) | `__property TsgcPropertyGridChangedEvent OnPropertyChanged;` |
| `OnGetCategory: TsgcPropertyGridCategoryEvent` | [TsgcPropertyGridCategoryEvent](../types/TsgcPropertyGridCategoryEvent.md) | `__property TsgcPropertyGridCategoryEvent OnGetCategory;` |
| `OnGetDescription: TsgcPropertyGridDescriptionEvent` | [TsgcPropertyGridDescriptionEvent](../types/TsgcPropertyGridDescriptionEvent.md) | `__property TsgcPropertyGridDescriptionEvent OnGetDescription;` |
| `OnFilterProperty: TsgcPropertyGridFilterEvent` | [TsgcPropertyGridFilterEvent](../types/TsgcPropertyGridFilterEvent.md) | `__property TsgcPropertyGridFilterEvent OnFilterProperty;` |
| `OnEditorButtonClick: TsgcPropertyGridButtonEvent` | [TsgcPropertyGridButtonEvent](../types/TsgcPropertyGridButtonEvent.md) | `__property TsgcPropertyGridButtonEvent OnEditorButtonClick;` |
| `OnGetCustomRows: TsgcPropertyGridCustomRowsEvent` | [TsgcPropertyGridCustomRowsEvent](../types/TsgcPropertyGridCustomRowsEvent.md) | `__property TsgcPropertyGridCustomRowsEvent OnGetCustomRows;` |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |

## Methods

Delphi

```pascal
procedure SelectObjects(const aObjects: array of TPersistent);
procedure ClearObjects;
function ObjectCount: Integer;
function GetObject(aIndex: Integer): TPersistent;
procedure Rebuild;
procedure Refresh;
procedure ExpandAll;
procedure CollapseAll;
function FindRow(const aPath: string): TsgcPropertyGridRow;
function GetValue(const aPath: string): string;
function SetValue(const aPath, aValue: string): Boolean;
function EditSelected: Boolean;
function CommitEdit: Boolean;
procedure CancelEdit;
function LogicalToClient(const aRect: TsgcUIRect): TRectF;
procedure DropDown;
procedure CloseUp(aAccept: Boolean);
function ValidationCheck(out aMessage: string): Boolean;
procedure ValidationSetState(const aMessage: string; aRequired: Boolean);
function ValidationGetValue: string;
procedure SaveToPNG(aStream: TStream; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aScale: Double = 1);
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
void __fastcall SelectObjects(const TPersistent * *aObjects, const NativeInt aObjects_High);
void __fastcall ClearObjects();
int __fastcall ObjectCount();
TPersistent * __fastcall GetObject(int aIndex);
void __fastcall Rebuild();
void __fastcall Refresh();
void __fastcall ExpandAll();
void __fastcall CollapseAll();
TsgcPropertyGridRow * __fastcall FindRow(const UnicodeString aPath);
UnicodeString __fastcall GetValue(const UnicodeString aPath);
bool __fastcall SetValue(const UnicodeString aPath, const UnicodeString aValue);
bool __fastcall EditSelected();
bool __fastcall CommitEdit();
void __fastcall CancelEdit();
TRectF __fastcall LogicalToClient(const TsgcUIRect &aRect);
void __fastcall DropDown();
void __fastcall CloseUp(bool aAccept);
bool __fastcall ValidationCheck(UnicodeString &aMessage);
void __fastcall ValidationSetState(const UnicodeString aMessage, bool aRequired);
UnicodeString __fastcall ValidationGetValue();
void __fastcall SaveToPNG(TStream * aStream, double aScale = 1);
void __fastcall SaveToPNG(const UnicodeString aFileName, double aScale = 1);
void __fastcall SaveToSVG(TStream * aStream, double aScale = 1);
void __fastcall SaveToSVG(const UnicodeString aFileName, double aScale = 1);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

