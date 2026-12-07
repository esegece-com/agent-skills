# TsgcFMXToolbar

unit: sgcToolbar_FMX

Add `sgcToolbar_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcToolbar_FMX (Delphi XE6 or later)

**TsgcFMXToolbar** is the FireMonkey toolbar with the same properties, methods and events as TsgcVCLToolbar. It is aligned to the top by default and its height is ButtonSize plus two times Padding, in logical units. It handles the mouse and touch, the keyboard when it can be focused, and shows the FireMonkey TPopupMenu of a dropdown item and of the overflow button.

### Example

```pascal
uses
  System.Classes, FMX.Forms, FMX.Types, FMX.Memo,
  sgcUICore_Theme, sgcToolbar_Model, sgcToolbar_FMX;

procedure TMainForm.CreateBars;
var
  oItem: TsgcToolbarItem;
  oPanel: TsgcStatusBarPanel;
begin
  // the toolbar, aligned to the top by default; its height follows ButtonSize
  Toolbar := TsgcFMXToolbar.Create(Self);
  Toolbar.Parent := Self;
  Toolbar.Theme := utDark;
  Toolbar.OnItemClick := ToolbarItemClick;
  oItem := Toolbar.Items.Add;
  oItem.Caption := 'Open';
  oItem.Glyph := 'O';
  oItem := Toolbar.Items.Add;
  oItem.Kind := tikToggle;
  oItem.Caption := 'Wrap';
  oItem.Glyph := 'W';

  // the status bar, aligned to the bottom by default
  StatusBar := TsgcFMXStatusBar.Create(Self);
  StatusBar.Parent := Self;
  StatusBar.Theme := utDark;
  oPanel := StatusBar.Panels.Add;
  oPanel.Spring := True;
  oPanel.Text := 'Ready';
  oPanel := StatusBar.Panels.Add;
  oPanel.Kind := spkProgress;
  oPanel.Width := 120;

  Memo := TMemo.Create(Self);
  Memo.Parent := Self;
  Memo.Align := TAlignLayout.Client;
end;

procedure TMainForm.ToolbarItemClick(Sender: TObject; aItem: TsgcToolbarItem);
begin
  if aItem.Kind = tikToggle then
    Memo.WordWrap := aItem.Down
  else
    StatusBar.SetPanelText(0, aItem.Caption + ' clicked');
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
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | The image list of the item ImageIndex. It needs XE8 or later, and the images are drawn at 16 x 16 logical pixels. See Images and glyphs. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `CanFocus` |  | `__property CanFocus;` |  |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Margins` |  | `__property Margins;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | The frame pacing limit of the sgcUICore control base. |
| `Opacity` |  | `__property Opacity;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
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
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnItemClick: TsgcToolbarItemEvent` | [TsgcToolbarItemEvent](../types/TsgcToolbarItemEvent.md) | `__property TsgcToolbarItemEvent OnItemClick;` | An enabled button, toggle or dropdown was clicked, tapped, chosen in the overflow menu or activated with Enter or Space. Down of a toggle has already changed. The item OnClick or its Action runs after this event. |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |  |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |  |
| `OnPainting` |  | `__property OnPainting;` |  |
| `OnPaint` |  | `__property OnPaint;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |

## Methods

Delphi

```pascal
procedure SetBounds(X, Y, aWidth, aHeight: Single);
procedure InitiateAction;
function ItemAtPos(X, Y: Single): Integer;
function ItemRect(aIndex: Integer): TRectF;
function OverflowRect: TRectF;
procedure ClickItem(aIndex: Integer);
function CommandCount: Integer;
function GetCommand(aIndex: Integer; var aInfo: TsgcUICommandInfo): Boolean;
function GetCommandImage(aIndex: Integer; out aImage: TsgcUIImage): Boolean;
function ExecuteCommand(aIndex: Integer): Boolean;
procedure UpdateCommands;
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
void __fastcall SetBounds(float X, float Y, float aWidth, float aHeight);
void __fastcall InitiateAction();
int __fastcall ItemAtPos(float X, float Y);
TRectF __fastcall ItemRect(int aIndex);
TRectF __fastcall OverflowRect();
void __fastcall ClickItem(int aIndex);
int __fastcall CommandCount();
bool __fastcall GetCommand(int aIndex, TsgcUICommandInfo &aInfo);
bool __fastcall GetCommandImage(int aIndex, TsgcUIImage &aImage);
bool __fastcall ExecuteCommand(int aIndex);
void __fastcall UpdateCommands();
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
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
function ItemAtPos(X, Y: Single): Integer;
```

```cpp
int __fastcall ItemAtPos(float X, float Y);
```

**Returns:** Integer

### ItemRect

The rectangle of an item in control coordinates, or an empty rectangle when the item is not on the bar.

```pascal
function ItemRect(aIndex: Integer): TRectF;
```

```cpp
TRectF __fastcall ItemRect(int aIndex);
```

**Returns:** TRectF

### OverflowRect

The rectangle of the overflow button, empty when there is no overflow.

```pascal
function OverflowRect: TRectF;
```

```cpp
TRectF __fastcall OverflowRect();
```

**Returns:** TRectF

### ClickItem

Activates an item as a click would: flips a toggle, fires OnItemClick, runs the item OnClick or its Action and shows the menu of a dropdown.

```pascal
procedure ClickItem(aIndex: Integer);
```

```cpp
void __fastcall ClickItem(int aIndex);
```

