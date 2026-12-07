# TsgcToolbarItem

kind: class
unit: sgcToolbar_Model

## Overview

**Unit:** sgcToolbar_Model

**TsgcToolbarItem** is one item of a toolbar, a TCollectionItem of TsgcToolbarItems. The same class is used by the VCL and the FMX toolbars.

### Example

The example is a method of a VCL form with a **Toolbar** (TsgcVCLToolbar), a **StatusBar** (TsgcVCLStatusBar) and a **Memo** (TMemo).

```pascal
var
  oItem: TsgcToolbarItem;
begin
  oItem := Toolbar.Items.Add;          // tikButton is the default kind
  oItem.Caption := 'Save';
  oItem.Glyph := 'S';

  oItem := Toolbar.Items.Add;
  oItem.Kind := tikToggle;             // stays down until clicked again
  oItem.Caption := 'Bold';
  oItem.Glyph := 'B';

  oItem := Toolbar.Items.Add;
  oItem.Kind := tikDropdown;           // shows its DropdownMenu
  oItem.Caption := 'Zoom';

  Toolbar.Items.Add.Kind := tikSeparator;  // a vertical line

  oItem := Toolbar.Items.Add;
  oItem.Kind := tikLabel;              // text only, never clicked
  oItem.Caption := 'Find:';

  oItem := Toolbar.Items.Add;
  oItem.Kind := tikSpacer;             // shares the free width
  oItem.Width := 16;                   // minimum width, logical pixels
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `BoundsRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | The rectangle of the last layout, in device pixels. |
| `Shown: Boolean (read-only)` | `Boolean` | True when the last layout placed the item on the bar. |
| `InOverflow: Boolean (read-only)` | `Boolean` | True when the last layout moved the item into the overflow list. |
| `Kind: TsgcToolbarItemKind` | [TsgcToolbarItemKind](./TsgcToolbarItemKind.md) | tikButton (default), tikToggle, tikDropdown, tikSeparator, tikSpacer or tikLabel. See Item kinds. |
| `Caption: string` | `string` | The text of the item. |
| `Glyph: string` | `string` | A short text drawn in the icon slot when the item has no image, for example B for Bold. |
| `MirrorGlyph: Boolean` | `Boolean` |  |
| `ImageIndex: Integer` | `Integer` | Index in the Images of the bar, -1 (default) for none. |
| `Hint: string` | `string` | The hint of the item. When it is empty and the captions are hidden, the Caption is the hint. |
| `Enabled: Boolean` | `Boolean` | A disabled item is drawn muted and ignores the mouse and the keyboard. Default True. |
| `Visible: Boolean` | `Boolean` | A hidden item takes no space. Default True. |
| `Down: Boolean` | `Boolean` | The state of a tikToggle item. With GroupIndex above 0, setting Down clears the other items of the same group. Default False. |
| `GroupIndex: Integer` | `Integer` | Toggles with the same GroupIndex above 0 form a radio group. Default 0. See Toggles and radio groups. |
| `Width: Integer` | `Integer` | Width in logical pixels, 0 (default) for automatic. For a spacer it is the minimum width. |
| `Badge: string` | `string` | Short text drawn as a pill at the top right of the icon, for example a count. Empty, the default, draws no badge. See Badges. |
| `BadgeColor: TsgcUIColor` | `TsgcUIColor` | Fill colour of the badge. 0, the default, uses the accent colour of the theme. |
| `Tag: Integer` | `Integer` | A free value for your code. |
| `DropdownMenu: TComponent` | `TComponent` | The popup menu of a tikDropdown item: a VCL TPopupMenu on TsgcVCLToolbar, a FireMonkey TPopupMenu on TsgcFMXToolbar. The bar clears the reference when the menu is freed. See Dropdown menus. |
| `Action: TBasicAction` | `TBasicAction` | A linked action. Caption, Enabled, Visible, Hint, ImageIndex and Checked (Down of a toggle) follow it, and a click executes it unless OnClick is assigned. Not in the Community edition. See Action links. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | The item was activated. Sender is the item. It runs after OnItemClick of the bar. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure Click(aComponent: TComponent = nil);
procedure InitiateAction;
function IsButton: Boolean;
```

| Methods | Description |
| --- | --- |
| `Click` | Runs OnClick when it is assigned, else the linked Action with aComponent as its ActionComponent. It does not flip a toggle or fire OnItemClick, use ClickItem of the bar for that. |
| `InitiateAction` | Lets the linked Action update itself. No-op without an Action. |
| `IsButton` | True for the kinds that can be clicked: tikButton, tikToggle and tikDropdown. |

## Method details

### Click

Runs OnClick when it is assigned, else the linked Action with aComponent as its ActionComponent. It does not flip a toggle or fire OnItemClick, use ClickItem of the bar for that.

```pascal
procedure Click(aComponent: TComponent = nil);
```

```cpp
void __fastcall Click(TComponent * aComponent = nil);
```

### InitiateAction

Lets the linked Action update itself. No-op without an Action.

```pascal
procedure InitiateAction;
```

```cpp
void __fastcall InitiateAction();
```

### IsButton

True for the kinds that can be clicked: tikButton, tikToggle and tikDropdown.

```pascal
function IsButton: Boolean;
```

```cpp
bool __fastcall IsButton();
```

**Returns:** Boolean

