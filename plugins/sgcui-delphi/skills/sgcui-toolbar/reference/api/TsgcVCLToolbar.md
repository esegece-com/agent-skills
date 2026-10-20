# TsgcVCLToolbar

unit: sgcToolbar_VCL

Add `sgcToolbar_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Model: TsgcToolbarModel (read-only)` | [TsgcToolbarModel](../types/TsgcToolbarModel.md) | `__property TsgcToolbarModel * Model /* read-only */;` |
| `OverflowMenu: TPopupMenu (read-only)` | `TPopupMenu` | `__property TPopupMenu * OverflowMenu /* read-only */;` |
| `Items: TsgcToolbarItems` | [TsgcToolbarItems](../types/TsgcToolbarItems.md) | `__property TsgcToolbarItems * Items;` |
| `ShowCaptions: Boolean` | `Boolean` | `__property bool ShowCaptions;` |
| `ButtonSize: Integer` | `Integer` | `__property int ButtonSize;` |
| `Spacing: Integer` | `Integer` | `__property int Spacing;` |
| `Padding: Integer` | `Integer` | `__property int Padding;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnItemClick: TsgcToolbarItemEvent` | [TsgcToolbarItemEvent](../types/TsgcToolbarItemEvent.md) | `__property TsgcToolbarItemEvent OnItemClick;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |

## Methods

Delphi

```pascal
procedure SetBounds(ALeft, ATop, aWidth, aHeight: Integer);
procedure InitiateAction;
function ItemAtPos(X, Y: Integer): Integer;
function ItemRect(aIndex: Integer): TRect;
function OverflowRect: TRect;
procedure ClickItem(aIndex: Integer);
function CommandCount: Integer;
function GetCommand(aIndex: Integer; var aInfo: TsgcUICommandInfo): Boolean;
function GetCommandImage(aIndex: Integer; out aImage: TsgcUIImage): Boolean;
function ExecuteCommand(aIndex: Integer): Boolean;
procedure UpdateCommands;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall SetBounds(int ALeft, int ATop, int aWidth, int aHeight);
void __fastcall InitiateAction();
int __fastcall ItemAtPos(int X, int Y);
TRect __fastcall ItemRect(int aIndex);
TRect __fastcall OverflowRect();
void __fastcall ClickItem(int aIndex);
int __fastcall CommandCount();
bool __fastcall GetCommand(int aIndex, TsgcUICommandInfo &aInfo);
bool __fastcall GetCommandImage(int aIndex, TsgcUIImage &aImage);
bool __fastcall ExecuteCommand(int aIndex);
void __fastcall UpdateCommands();
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

