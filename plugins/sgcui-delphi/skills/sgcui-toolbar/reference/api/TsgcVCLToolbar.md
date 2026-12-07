# TsgcVCLToolbar

unit: sgcToolbar_VCL

Add `sgcToolbar_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcToolbar_VCL

**TsgcVCLToolbar** is the VCL toolbar, Windows only. It is aligned to the top by default and shows its Items from left to right: see Item kinds. It handles the mouse, the keyboard, the hints of the items, the dropdown menus and the overflow menu. Its height follows ButtonSize and Padding, multiplied by PPI / 96.

### Example

The example is a method of a VCL form with a **Toolbar** (TsgcVCLToolbar), a **StatusBar** (TsgcVCLStatusBar) and a **Memo** (TMemo).

```pascal
var
  vIndex: Integer;
  vRect: TRect;
  vPoint: TPoint;
begin
  Toolbar.ShowCaptions := False;       // icons only; the caption becomes the hint
  Toolbar.ButtonSize := 28;            // the height follows: 28 + 2 x Padding
  vPoint := Toolbar.ScreenToClient(Mouse.CursorPos);
  vIndex := Toolbar.ItemAtPos(vPoint.X, vPoint.Y);
  if vIndex >= 0 then
  begin
    vRect := Toolbar.ItemRect(vIndex);
    Caption := Format('%s at x=%d', [Toolbar.Items[vIndex].Caption, vRect.Left]);
  end
  else if vIndex = CS_TOOLBAR_HIT_OVERFLOW then
    Caption := 'The overflow button';
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcToolbarModel (read-only)` | [TsgcToolbarModel](../types/TsgcToolbarModel.md) | `__property TsgcToolbarModel * Model /* read-only */;` | The model of the bar. See TsgcToolbarModel. |
| `OverflowMenu: TPopupMenu (read-only)` | `TPopupMenu` | `__property TPopupMenu * OverflowMenu /* read-only */;` | The menu of the overflow button, rebuilt every time it is shown. Not in the Community edition. See Overflow. |
| `Items: TsgcToolbarItems` | [TsgcToolbarItems](../types/TsgcToolbarItems.md) | `__property TsgcToolbarItems * Items;` | The items, in display order. See TsgcToolbarItems. |
| `ShowCaptions: Boolean` | `Boolean` | `__property bool ShowCaptions;` | Draws the caption next to the icon. When False the buttons with an icon show only the icon and the caption becomes the hint. An item without Glyph and ImageIndex always shows its caption. Default True. |
| `ButtonSize: Integer` | `Integer` | `__property int ButtonSize;` | Height of a button, and width of a button without a caption, in logical pixels. Default 32. |
| `Spacing: Integer` | `Integer` | `__property int Spacing;` | Gap between two items in logical pixels. Default 4. |
| `Padding: Integer` | `Integer` | `__property int Padding;` | Space around the buttons in logical pixels. The height of the bar is ButtonSize plus two times Padding. Default 6. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight, utDark or utCustom, which uses the light colours. See Themes. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | Colour of the focus ring and of a toggle that is down, as $AARRGGBB. 0 (default) uses the accent of the theme. |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | The image list of the item ImageIndex. Every image is converted once to straight ARGB and cached until the list changes. See Images and glyphs. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | The frame pacing limit of the sgcUICore control base. |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnItemClick: TsgcToolbarItemEvent` | [TsgcToolbarItemEvent](../types/TsgcToolbarItemEvent.md) | `__property TsgcToolbarItemEvent OnItemClick;` | An enabled button, toggle or dropdown was clicked, tapped, chosen in the overflow menu or activated with Enter or Space. Down of a toggle has already changed. The item OnClick or its Action runs after this event. |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |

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

| Methods | Description |
| --- | --- |
| `InitiateAction` | Lets every item with an Action update itself. The framework calls it on idle. |
| `ItemAtPos` | The index of the item at a point of the control, CS_TOOLBAR_HIT_OVERFLOW (-2) for the overflow button or CS_TOOLBAR_HIT_NONE (-1). Separators and spacers are never hit. |
| `ItemRect` | The rectangle of an item in control coordinates, or an empty rectangle when the item is not on the bar. |
| `OverflowRect` | The rectangle of the overflow button, empty when there is no overflow. |
| `ClickItem` | Activates an item as a click would: flips a toggle, fires OnItemClick, runs the item OnClick or its Action and shows the menu of a dropdown. |

## Method details

### InitiateAction

Lets every item with an Action update itself. The framework calls it on idle.

```pascal
procedure InitiateAction;
```

```cpp
void __fastcall InitiateAction();
```

### ItemAtPos

The index of the item at a point of the control, CS_TOOLBAR_HIT_OVERFLOW (-2) for the overflow button or CS_TOOLBAR_HIT_NONE (-1). Separators and spacers are never hit.

```pascal
function ItemAtPos(X, Y: Integer): Integer;
```

```cpp
int __fastcall ItemAtPos(int X, int Y);
```

**Returns:** Integer

### ItemRect

The rectangle of an item in control coordinates, or an empty rectangle when the item is not on the bar.

```pascal
function ItemRect(aIndex: Integer): TRect;
```

```cpp
TRect __fastcall ItemRect(int aIndex);
```

**Returns:** TRect

### OverflowRect

The rectangle of the overflow button, empty when there is no overflow.

```pascal
function OverflowRect: TRect;
```

```cpp
TRect __fastcall OverflowRect();
```

**Returns:** TRect

### ClickItem

Activates an item as a click would: flips a toggle, fires OnItemClick, runs the item OnClick or its Action and shows the menu of a dropdown.

```pascal
procedure ClickItem(aIndex: Integer);
```

```cpp
void __fastcall ClickItem(int aIndex);
```

