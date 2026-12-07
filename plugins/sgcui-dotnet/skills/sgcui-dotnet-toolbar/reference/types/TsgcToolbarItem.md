# TsgcToolbarItem

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

## Overview

**Unit:** sgcToolbar_Model

**TsgcToolbarItem** is one item of a toolbar, a TCollectionItem of TsgcToolbarItems. The same class is used by the VCL and the FMX toolbars.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string Badge { get; set; }` | `string` | Short text drawn as a pill at the top right of the icon, for example a count. Empty, the default, draws no badge. See Badges. |
| `uint BadgeColor { get; set; }` | `uint` | Fill colour of the badge. 0, the default, uses the accent colour of the theme. |
| `TsgcUIRect BoundsRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | The rectangle of the last layout, in device pixels. |
| `string Caption { get; set; }` | `string` | The text of the item. |
| `TsgcToolbarItems Collection { get; }` | [TsgcToolbarItems](TsgcToolbarItems.md) | |
| `ICommand Command { get; set; }` | `ICommand` | |
| `object CommandParameter { get; set; }` | `object` | |
| `bool Down { get; set; }` | `bool` | The state of a tikToggle item. With GroupIndex above 0, setting Down clears the other items of the same group. Default False. |
| `object DropdownMenu { get; set; }` | `object` | The popup menu of a tikDropdown item: a VCL TPopupMenu on TsgcVCLToolbar, a FireMonkey TPopupMenu on TsgcFMXToolbar. The bar clears the reference when the menu is freed. See Dropdown menus. |
| `bool Enabled { get; set; }` | `bool` | A disabled item is drawn muted and ignores the mouse and the keyboard. Default True. |
| `string Glyph { get; set; }` | `string` | A short text drawn in the icon slot when the item has no image, for example B for Bold. |
| `int GroupIndex { get; set; }` | `int` | Toggles with the same GroupIndex above 0 form a radio group. Default 0. See Toggles and radio groups. |
| `string Hint { get; set; }` | `string` | The hint of the item. When it is empty and the captions are hidden, the Caption is the hint. |
| `int ImageIndex { get; set; }` | `int` | Index in the Images of the bar, -1 (default) for none. |
| `bool InOverflow { get; }` | `bool` | True when the last layout moved the item into the overflow list. |
| `int Index { get; }` | `int` | |
| `TsgcToolbarItemKind Kind { get; set; }` | `TsgcToolbarItemKind` | tikButton (default), tikToggle, tikDropdown, tikSeparator, tikSpacer or tikLabel. See Item kinds. |
| `bool MirrorGlyph { get; set; }` | `bool` | |
| `TsgcUINotifyEvent OnClick { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | The item was activated. Sender is the item. It runs after OnItemClick of the bar. |
| `bool Shown { get; }` | `bool` | True when the last layout placed the item on the bar. |
| `int Tag { get; set; }` | `int` | A free value for your code. |
| `bool Visible { get; set; }` | `bool` | A hidden item takes no space. Default True. |
| `int Width { get; set; }` | `int` | Width in logical pixels, 0 (default) for automatic. For a spacer it is the minimum width. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object Source)` | `void` | |
| `void Click()` | `void` | Runs OnClick when it is assigned, else the linked Action with aComponent as its ActionComponent. It does not flip a toggle or fire OnItemClick, use ClickItem of the bar for that. |
| `bool IsButton()` | `bool` | True for the kinds that can be clicked: tikButton, tikToggle and tikDropdown. |
| `string ToString()` | `string` | |

