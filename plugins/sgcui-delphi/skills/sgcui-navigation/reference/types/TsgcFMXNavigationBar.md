# TsgcFMXNavigationBar

kind: class
unit: sgcNavigation_FMX

## Overview

**Unit:** sgcNavigation_FMX

**TsgcFMXNavigationBar** is the FireMonkey navigation bar, from Delphi XE6 on, for Windows, macOS, iOS, Android and Linux with FMXLinux. It has the properties, methods and events of TsgcVCLNavigationBar and adds touch input: a tap on a row works like a click. Sizes are logical units multiplied by the scale of the form. From 10.1 Berlin on, the Hint of the control follows the item under the cursor.

### Example

```pascal
uses
  System.Classes, FMX.Forms, FMX.Types, FMX.StdCtrls,
  sgcUICore_Theme, sgcNavigation_Model, sgcNavigation_FMX;

constructor TfrmMain.Create(aOwner: TComponent);
begin
  inherited CreateNew(aOwner);
  Caption := 'sgcNavigation FMX Quick Start';
  Width := 900;
  Height := 560;

  FNav := TsgcFMXNavigationBar.Create(Self);
  FNav.Parent := Self;
  FNav.Align := TAlignLayout.Left;
  FNav.Items.AddItem('Main', '', True);
  FNav.Items.AddItem('Dashboard', 'D');
  FNav.Items.AddItem('Inbox', 'I').Badge := '12';
  FNav.Items.AddItem('Settings', 'S');
  FNav.SelectedIndex := 1;
  FNav.OnItemClick := OnNavItemClick;

  FTitle := TLabel.Create(Self);
  FTitle.Parent := Self;
  FTitle.Align := TAlignLayout.Client;
  FTitle.Text := 'Dashboard';

  FNav.Theme := utDark;
end;

procedure TfrmMain.OnNavItemClick(Sender: TObject; aItem: TsgcNavigationItem);
begin
  FTitle.Text := aItem.Caption;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Model: TsgcNavigationModel (read-only)` | [TsgcNavigationModel](./TsgcNavigationModel.md) | The model of the bar. See TsgcNavigationModel. |
| `ScrollY: Integer (read-only)` | `Integer` | The vertical scroll offset in device pixels. |
| `Items: TsgcNavigationItems` | [TsgcNavigationItems](./TsgcNavigationItems.md) | The items and group headers, in display order. See TsgcNavigationItems. |
| `Mode: TsgcNavigationMode` | [TsgcNavigationMode](./TsgcNavigationMode.md) | nbmSidebar (default), a flat list, or nbmAccordion, groups that expand and collapse. |
| `Collapsed: Boolean` | `Boolean` | Shows the bar as an icon rail CollapsedWidth wide instead of ExpandedWidth. Default False. |
| `ExpandedWidth: Integer` | `Integer` | Width of the expanded bar in logical pixels. Default 220. |
| `CollapsedWidth: Integer` | `Integer` | Width of the icon rail in logical pixels. Default 56. |
| `ItemHeight: Integer` | `Integer` | Height of an item row in logical pixels. Default 40. |
| `GroupHeight: Integer` | `Integer` | Height of a group header row in logical pixels. Default 32. A group header shows its ImageIndex image in the same column as the items, in the sidebar, accordion and tree modes. |
| `Indent: Integer` | `Integer` | Indent of the items of a group in accordion mode, in logical pixels. Default 16. |
| `AllowMultiExpand: Boolean` | `Boolean` | In accordion mode, lets more than one group be expanded. When False (default), expanding a group collapses the others. |
| `SelectedIndex: Integer` | `Integer` | Index of the selected item, -1 (default) when none. An index out of range becomes -1. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark or utCustom, which uses the light colours. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | Colour of the selection, the focus and the badges as $AARRGGBB. 0 (default) uses the accent of the theme. |
| `Images: TCustomImageList` | `TCustomImageList` | The image list of the item ImageIndex. On FMX it needs XE8 or later and the images are drawn at 16 x 16 logical pixels. |
| `Filter: string` | `string` |  |
| `FilterMode: TsgcNavigationFilterMode` | [TsgcNavigationFilterMode](./TsgcNavigationFilterMode.md) |  |
| `ShowSearch: Boolean` | `Boolean` |  |
| `SearchPlaceholder: string` | `string` |  |
| `AnimateCollapse: Boolean` | `Boolean` | Animates the width over about 150 ms when Collapsed changes at run time. Default True. |
| `ShowMenuButton: Boolean` | `Boolean` | Shows a menu button row at the top of the bar, above the search row and also in the collapsed rail. A click, Enter or Space toggles Collapsed. Default False. See Footer and Menu Button. |
| `Align` |  |  |
| `Anchors: TAnchors` | `TAnchors` |  |
| `CanFocus` |  |  |
| `ClipChildren: Boolean` | `Boolean` |  |
| `ClipParent: Boolean` | `Boolean` |  |
| `Cursor: TCursor` | `TCursor` |  |
| `Enabled: Boolean` | `Boolean` |  |
| `Locked: Boolean` | `Boolean` |  |
| `Height` |  |  |
| `HitTest` |  |  |
| `Padding` |  |  |
| `Opacity` |  |  |
| `Margins` |  |  |
| `PopupMenu` |  |  |
| `Position` |  |  |
| `Size` |  |  |
| `TabOrder: TTabOrder` | `TTabOrder` |  |
| `TabStop: Boolean` | `Boolean` |  |
| `Visible: Boolean` | `Boolean` |  |
| `Width` |  |  |
| `ParentShowHint: Boolean` | `Boolean` |  |
| `ShowHint: Boolean` | `Boolean` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `MaxFPS: Integer` | `Integer` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |  |
| `ParentBiDiMode: Boolean` | `Boolean` |  |
| `AccessibleName: string` | `string` |  |
| `AccessibleDescription: string` | `string` |  |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnItemClick: TsgcNavigationItemEvent` | [TsgcNavigationItemEvent](./TsgcNavigationItemEvent.md) | An enabled item was clicked, tapped or activated with Enter or Space. The item is already selected. The item OnClick or its Action runs after this event. |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | SelectedIndex changed, by the user or from code. |
| `OnCollapsedChange: TNotifyEvent` | `TNotifyEvent` | Collapsed changed. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |  |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` |  |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` |  |
| `OnPainting` |  |  |
| `OnPaint` |  |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |  |
| `OnResized` |  |  |

## Methods

```pascal
procedure InitiateAction;
function ItemAtPos(X, Y: Single): Integer;
function ItemAtPos(X, Y: Single; out aPart: TsgcNavigationPart): Integer;
function ItemRect(aIndex: Integer): TRectF;
procedure ScrollIntoView(aIndex: Integer);
function CommandCount: Integer;
function GetCommand(aIndex: Integer; var aInfo: TsgcUICommandInfo): Boolean;
function GetCommandImage(aIndex: Integer; out aImage: TsgcUIImage): Boolean;
function ExecuteCommand(aIndex: Integer): Boolean;
procedure UpdateCommands;
procedure RegisterChanges(aLink: TsgcFMXNavigationBarChangeLink);
procedure UnRegisterChanges(aLink: TsgcFMXNavigationBarChangeLink);
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

| Methods | Description |
| --- | --- |
| `InitiateAction` | Lets every item with an Action update itself. The framework calls it on idle. |
| `ItemAtPos` | The item at a point of the control, -1 when none. An overload also returns the part under the point, npItem or npExpander. |
| `ItemRect` | The row of an item in control coordinates, scrolled, or an empty rectangle when the item is not shown. |
| `ScrollIntoView` | Scrolls the bar so the row of the item is visible. |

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

The item at a point of the control, -1 when none. An overload also returns the part under the point, npItem or npExpander.

```pascal
function ItemAtPos(X, Y: Single): Integer;
function ItemAtPos(X, Y: Single; out aPart: TsgcNavigationPart): Integer;
```

```cpp
int __fastcall ItemAtPos(float X, float Y);
int __fastcall ItemAtPos(float X, float Y, TsgcNavigationPart &aPart);
```

**Returns:** Integer

### ItemRect

The row of an item in control coordinates, scrolled, or an empty rectangle when the item is not shown.

```pascal
function ItemRect(aIndex: Integer): TRectF;
```

```cpp
TRectF __fastcall ItemRect(int aIndex);
```

**Returns:** TRectF

### ScrollIntoView

Scrolls the bar so the row of the item is visible.

```pascal
procedure ScrollIntoView(aIndex: Integer);
```

```cpp
void __fastcall ScrollIntoView(int aIndex);
```

