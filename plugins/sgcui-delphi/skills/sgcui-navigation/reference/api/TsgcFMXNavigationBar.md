# TsgcFMXNavigationBar

unit: sgcNavigation_FMX

Add `sgcNavigation_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Model: TsgcNavigationModel (read-only)` | [TsgcNavigationModel](../types/TsgcNavigationModel.md) | `__property TsgcNavigationModel * Model /* read-only */;` |
| `ScrollY: Integer (read-only)` | `Integer` | `__property int ScrollY /* read-only */;` |
| `Items: TsgcNavigationItems` | [TsgcNavigationItems](../types/TsgcNavigationItems.md) | `__property TsgcNavigationItems * Items;` |
| `Mode: TsgcNavigationMode` | [TsgcNavigationMode](../types/TsgcNavigationMode.md) | `__property TsgcNavigationMode Mode;` |
| `Collapsed: Boolean` | `Boolean` | `__property bool Collapsed;` |
| `ExpandedWidth: Integer` | `Integer` | `__property int ExpandedWidth;` |
| `CollapsedWidth: Integer` | `Integer` | `__property int CollapsedWidth;` |
| `ItemHeight: Integer` | `Integer` | `__property int ItemHeight;` |
| `GroupHeight: Integer` | `Integer` | `__property int GroupHeight;` |
| `Indent: Integer` | `Integer` | `__property int Indent;` |
| `AllowMultiExpand: Boolean` | `Boolean` | `__property bool AllowMultiExpand;` |
| `SelectedIndex: Integer` | `Integer` | `__property int SelectedIndex;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` |
| `Filter: string` | `string` | `__property UnicodeString Filter;` |
| `FilterMode: TsgcNavigationFilterMode` | [TsgcNavigationFilterMode](../types/TsgcNavigationFilterMode.md) | `__property TsgcNavigationFilterMode FilterMode;` |
| `ShowSearch: Boolean` | `Boolean` | `__property bool ShowSearch;` |
| `SearchPlaceholder: string` | `string` | `__property UnicodeString SearchPlaceholder;` |
| `AnimateCollapse: Boolean` | `Boolean` | `__property bool AnimateCollapse;` |
| `ShowMenuButton: Boolean` | `Boolean` | `__property bool ShowMenuButton;` |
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
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnItemClick: TsgcNavigationItemEvent` | [TsgcNavigationItemEvent](../types/TsgcNavigationItemEvent.md) | `__property TsgcNavigationItemEvent OnItemClick;` |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` |
| `OnCollapsedChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnCollapsedChange;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |
| `OnPainting` |  | `__property OnPainting;` |
| `OnPaint` |  | `__property OnPaint;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |
| `OnResized` |  | `__property OnResized;` |

## Methods

Delphi

```pascal
procedure InitiateAction;
function ItemAtPos(X, Y: Single): Integer;
function ItemRect(aIndex: Integer): TRectF;
procedure ScrollIntoView(aIndex: Integer);
function CommandCount: Integer;
function GetCommand(aIndex: Integer; var aInfo: TsgcUICommandInfo): Boolean;
function GetCommandImage(aIndex: Integer; out aImage: TsgcUIImage): Boolean;
function ExecuteCommand(aIndex: Integer): Boolean;
procedure UpdateCommands;
procedure RegisterChanges(aLink: TsgcFMXNavigationBarChangeLink);
procedure UnRegisterChanges(aLink: TsgcFMXNavigationBarChangeLink);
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
void __fastcall InitiateAction();
int __fastcall ItemAtPos(float X, float Y);
TRectF __fastcall ItemRect(int aIndex);
void __fastcall ScrollIntoView(int aIndex);
int __fastcall CommandCount();
bool __fastcall GetCommand(int aIndex, TsgcUICommandInfo &aInfo);
bool __fastcall GetCommandImage(int aIndex, TsgcUIImage &aImage);
bool __fastcall ExecuteCommand(int aIndex);
void __fastcall UpdateCommands();
void __fastcall RegisterChanges(TsgcFMXNavigationBarChangeLink * aLink);
void __fastcall UnRegisterChanges(TsgcFMXNavigationBarChangeLink * aLink);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

