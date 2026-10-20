# TsgcFMXPivotFieldList

unit: sgcPivotGrid_FieldList_FMX

Add `sgcPivotGrid_FieldList_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Engine: TsgcPivotEngine` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | `__property TsgcPivotEngine * Engine;` |
| `Model: TsgcPivotFieldListModel (read-only)` | [TsgcPivotFieldListModel](../types/TsgcPivotFieldListModel.md) | `__property TsgcPivotFieldListModel * Model /* read-only */;` |
| `AggregationMenu: TPopupMenu (read-only)` | `TPopupMenu` | `__property TPopupMenu * AggregationMenu /* read-only */;` |
| `FieldMenu: TPopupMenu (read-only)` | `TPopupMenu` | `__property TPopupMenu * FieldMenu /* read-only */;` |
| `FilterPopup: TPopup (read-only)` | `TPopup` | `__property TPopup * FilterPopup /* read-only */;` |
| `FilterSearch: TEdit (read-only)` | `TEdit` | `__property TEdit * FilterSearch /* read-only */;` |
| `FilterSelectAll: TCheckBox (read-only)` | `TCheckBox` | `__property TCheckBox * FilterSelectAll /* read-only */;` |
| `FilterList: TListBox (read-only)` | `TListBox` | `__property TListBox * FilterList /* read-only */;` |
| `PivotGrid: TComponent` | `TComponent` | `__property TComponent * PivotGrid;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `FontSize: Double` | `Double` | `__property double FontSize;` |
| `ShowFilterArea: Boolean` | `Boolean` | `__property bool ShowFilterArea;` |
| `DeferUpdate: Boolean` | `Boolean` | `__property bool DeferUpdate;` |
| `Layout: TsgcPivotFieldListLayout` | [TsgcPivotFieldListLayout](../types/TsgcPivotFieldListLayout.md) | `__property TsgcPivotFieldListLayout Layout;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `CanFocus` |  | `__property CanFocus;` |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |
| `ClipParent: Boolean` | `Boolean` | `__property bool ClipParent;` |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |
| `Height` |  | `__property Height;` |
| `HitTest` |  | `__property HitTest;` |
| `Padding` |  | `__property Padding;` |
| `Opacity` |  | `__property Opacity;` |
| `Margins` |  | `__property Margins;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBeforeFieldMove: TsgcPivotBeforeFieldMoveEvent` | [TsgcPivotBeforeFieldMoveEvent](../types/TsgcPivotBeforeFieldMoveEvent.md) | `__property TsgcPivotBeforeFieldMoveEvent OnBeforeFieldMove;` |
| `OnFieldMoved: TsgcPivotFieldMovedEvent` | [TsgcPivotFieldMovedEvent](../types/TsgcPivotFieldMovedEvent.md) | `__property TsgcPivotFieldMovedEvent OnFieldMoved;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |
| `OnPainting` |  | `__property OnPainting;` |
| `OnPaint` |  | `__property OnPaint;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |
| `OnResized` |  | `__property OnResized;` |

## Methods

Delphi

```pascal
function HitAt(X, Y: Single): TsgcPivotFieldListHitInfo;
procedure ApplyChanges;
procedure ShowAggregationMenu(aField: TsgcPivotField);
procedure ShowMemberFilter(aField: TsgcPivotField);
procedure CloseMemberFilter(aApply: Boolean);
procedure ShowFieldMenu(aField: TsgcPivotField);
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
TsgcPivotFieldListHitInfo __fastcall HitAt(float X, float Y);
void __fastcall ApplyChanges();
void __fastcall ShowAggregationMenu(TsgcPivotField * aField);
void __fastcall ShowMemberFilter(TsgcPivotField * aField);
void __fastcall CloseMemberFilter(bool aApply);
void __fastcall ShowFieldMenu(TsgcPivotField * aField);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

