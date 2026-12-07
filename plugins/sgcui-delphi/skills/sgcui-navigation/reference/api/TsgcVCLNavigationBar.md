# TsgcVCLNavigationBar

unit: sgcNavigation_VCL

Add `sgcNavigation_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_VCL

**TsgcVCLNavigationBar** is the VCL navigation bar, Windows only. It is aligned to the left by default and shows its Items as rows, in sidebar mode or in accordion mode. It handles the mouse, the wheel, the keyboard and the hints, and it scrolls when the rows are taller than the control. All sizes are logical pixels multiplied by PPI / 96.

### Example

```pascal
uses
  Forms, Classes, Controls, StdCtrls, ExtCtrls,
  sgcUICore_Theme, sgcNavigation_Model, sgcNavigation_VCL;

constructor TfrmMain.Create(aOwner: TComponent);
var
  oPanel: TPanel;
begin
  inherited CreateNew(aOwner);
  Caption := 'sgcNavigation VCL Quick Start';
  Width := 900;
  Height := 560;

  // the navigation bar, aligned to the left of the form
  FNav := TsgcVCLNavigationBar.Create(Self);
  FNav.Parent := Self;
  FNav.Align := alLeft;
  FNav.Mode := nbmSidebar;

  // a group header, then the items: Caption, Glyph (drawn in the icon slot)
  FNav.Items.AddItem('Main', '', True);
  FNav.Items.AddItem('Dashboard', 'D');
  FNav.Items.AddItem('Inbox', 'I').Badge := '12';
  FNav.Items.AddItem('Reports', 'R');
  FNav.Items.AddItem('System', '', True);
  FNav.Items.AddItem('Settings', 'S').Hint := 'Application settings';
  FNav.SelectedIndex := 1;
  FNav.OnItemClick := OnNavItemClick;

  // the content area on the right
  oPanel := TPanel.Create(Self);
  oPanel.Parent := Self;
  oPanel.Align := alClient;
  FTitle := TLabel.Create(Self);
  FTitle.Parent := oPanel;
  FTitle.Left := 16;
  FTitle.Top := 16;
  FTitle.Caption := 'Dashboard';

  FNav.Theme := utDark;
end;

procedure TfrmMain.OnNavItemClick(Sender: TObject; aItem: TsgcNavigationItem);
begin
  FTitle.Caption := aItem.Caption;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcNavigationModel (read-only)` | [TsgcNavigationModel](../types/TsgcNavigationModel.md) | `__property TsgcNavigationModel * Model /* read-only */;` | The model of the bar. See TsgcNavigationModel. |
| `ScrollY: Integer (read-only)` | `Integer` | `__property int ScrollY /* read-only */;` | The vertical scroll offset in device pixels. |
| `Items: TsgcNavigationItems` | [TsgcNavigationItems](../types/TsgcNavigationItems.md) | `__property TsgcNavigationItems * Items;` | The items and group headers, in display order. See TsgcNavigationItems. |
| `Mode: TsgcNavigationMode` | [TsgcNavigationMode](../types/TsgcNavigationMode.md) | `__property TsgcNavigationMode Mode;` | nbmSidebar (default), a flat list, or nbmAccordion, groups that expand and collapse. |
| `Collapsed: Boolean` | `Boolean` | `__property bool Collapsed;` | Shows the bar as an icon rail CollapsedWidth wide instead of ExpandedWidth. Default False. |
| `ExpandedWidth: Integer` | `Integer` | `__property int ExpandedWidth;` | Width of the expanded bar in logical pixels. Default 220. |
| `CollapsedWidth: Integer` | `Integer` | `__property int CollapsedWidth;` | Width of the icon rail in logical pixels. Default 56. |
| `ItemHeight: Integer` | `Integer` | `__property int ItemHeight;` | Height of an item row in logical pixels. Default 40. |
| `GroupHeight: Integer` | `Integer` | `__property int GroupHeight;` | Height of a group header row in logical pixels. Default 32. A group header shows its ImageIndex image in the same column as the items, in the sidebar, accordion and tree modes. |
| `Indent: Integer` | `Integer` | `__property int Indent;` | Indent of the items of a group in accordion mode, in logical pixels. Default 16. |
| `AllowMultiExpand: Boolean` | `Boolean` | `__property bool AllowMultiExpand;` | In accordion mode, lets more than one group be expanded. When False (default), expanding a group collapses the others. |
| `SelectedIndex: Integer` | `Integer` | `__property int SelectedIndex;` | Index of the selected item, -1 (default) when none. An index out of range becomes -1. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight, utDark or utCustom, which uses the light colours. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | Colour of the selection, the focus and the badges as $AARRGGBB. 0 (default) uses the accent of the theme. |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | The image list of the item ImageIndex. The images are drawn at their own size. |
| `Filter: string` | `string` | `__property UnicodeString Filter;` |  |
| `FilterMode: TsgcNavigationFilterMode` | [TsgcNavigationFilterMode](../types/TsgcNavigationFilterMode.md) | `__property TsgcNavigationFilterMode FilterMode;` |  |
| `ShowSearch: Boolean` | `Boolean` | `__property bool ShowSearch;` |  |
| `SearchPlaceholder: string` | `string` | `__property UnicodeString SearchPlaceholder;` |  |
| `AnimateCollapse: Boolean` | `Boolean` | `__property bool AnimateCollapse;` | Animates the width over about 150 ms when Collapsed changes at run time. Default True. |
| `ShowMenuButton: Boolean` | `Boolean` | `__property bool ShowMenuButton;` | Shows a menu button row at the top of the bar, above the search row and also in the collapsed rail. A click, Enter or Space toggles Collapsed. Default False. See Footer and Menu Button. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnItemClick: TsgcNavigationItemEvent` | [TsgcNavigationItemEvent](../types/TsgcNavigationItemEvent.md) | `__property TsgcNavigationItemEvent OnItemClick;` | An enabled item was clicked, tapped or activated with Enter or Space. The item is already selected. The item OnClick or its Action runs after this event. |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` | SelectedIndex changed, by the user or from code. |
| `OnCollapsedChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnCollapsedChange;` | Collapsed changed. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |

## Methods

Delphi

```pascal
procedure InitiateAction;
function ItemAtPos(X, Y: Integer): Integer;
function ItemAtPos(X, Y: Integer; out aPart: TsgcNavigationPart): Integer;
function ItemRect(aIndex: Integer): TRect;
procedure ScrollIntoView(aIndex: Integer);
function CommandCount: Integer;
function GetCommand(aIndex: Integer; var aInfo: TsgcUICommandInfo): Boolean;
function GetCommandImage(aIndex: Integer; out aImage: TsgcUIImage): Boolean;
function ExecuteCommand(aIndex: Integer): Boolean;
procedure UpdateCommands;
procedure RegisterChanges(aLink: TsgcVCLNavigationBarChangeLink);
procedure UnRegisterChanges(aLink: TsgcVCLNavigationBarChangeLink);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall InitiateAction();
int __fastcall ItemAtPos(int X, int Y);
int __fastcall ItemAtPos(int X, int Y, TsgcNavigationPart &aPart);
TRect __fastcall ItemRect(int aIndex);
void __fastcall ScrollIntoView(int aIndex);
int __fastcall CommandCount();
bool __fastcall GetCommand(int aIndex, TsgcUICommandInfo &aInfo);
bool __fastcall GetCommandImage(int aIndex, TsgcUIImage &aImage);
bool __fastcall ExecuteCommand(int aIndex);
void __fastcall UpdateCommands();
void __fastcall RegisterChanges(TsgcVCLNavigationBarChangeLink * aLink);
void __fastcall UnRegisterChanges(TsgcVCLNavigationBarChangeLink * aLink);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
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
function ItemAtPos(X, Y: Integer): Integer;
function ItemAtPos(X, Y: Integer; out aPart: TsgcNavigationPart): Integer;
```

```cpp
int __fastcall ItemAtPos(int X, int Y);
int __fastcall ItemAtPos(int X, int Y, TsgcNavigationPart &aPart);
```

**Returns:** Integer

### ItemRect

The row of an item in control coordinates, scrolled, or an empty rectangle when the item is not shown.

```pascal
function ItemRect(aIndex: Integer): TRect;
```

```cpp
TRect __fastcall ItemRect(int aIndex);
```

**Returns:** TRect

### ScrollIntoView

Scrolls the bar so the row of the item is visible.

```pascal
procedure ScrollIntoView(aIndex: Integer);
```

```cpp
void __fastcall ScrollIntoView(int aIndex);
```

