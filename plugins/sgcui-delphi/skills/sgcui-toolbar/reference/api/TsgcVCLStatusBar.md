# TsgcVCLStatusBar

unit: sgcToolbar_VCL

Add `sgcToolbar_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Model: TsgcStatusBarModel (read-only)` | [TsgcStatusBarModel](../types/TsgcStatusBarModel.md) | `__property TsgcStatusBarModel * Model /* read-only */;` |
| `Panels: TsgcStatusBarPanels` | [TsgcStatusBarPanels](../types/TsgcStatusBarPanels.md) | `__property TsgcStatusBarPanels * Panels;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `SizeGrip: Boolean` | `Boolean` | `__property bool SizeGrip;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Height` |  | `__property Height;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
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
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnPanelClick: TsgcStatusBarPanelEvent` | [TsgcStatusBarPanelEvent](../types/TsgcStatusBarPanelEvent.md) | `__property TsgcStatusBarPanelEvent OnPanelClick;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |

## Methods

Delphi

```pascal
function PanelAtPos(X, Y: Integer): Integer;
function PanelRect(aIndex: Integer): TRect;
function GripRect: TRect;
procedure SetPanelText(aIndex: Integer; const aText: string);
procedure SetProgress(aIndex: Integer; aValue: Integer);
procedure SetIndicator(aIndex: Integer; aState: TsgcStatusIndicatorState);
procedure SetPanelVisible(aIndex: Integer; aValue: Boolean);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
int __fastcall PanelAtPos(int X, int Y);
TRect __fastcall PanelRect(int aIndex);
TRect __fastcall GripRect();
void __fastcall SetPanelText(int aIndex, const UnicodeString aText);
void __fastcall SetProgress(int aIndex, int aValue);
void __fastcall SetIndicator(int aIndex, TsgcStatusIndicatorState aState);
void __fastcall SetPanelVisible(int aIndex, bool aValue);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

