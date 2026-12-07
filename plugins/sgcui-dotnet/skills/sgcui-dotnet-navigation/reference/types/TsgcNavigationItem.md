# TsgcNavigationItem

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Overview

**Unit:** sgcNavigation_Model

**TsgcNavigationItem** is one row of a navigation bar: a page of the application, or a group header when IsGroup is True. Items live in the Items collection of the bar.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string Badge { get; set; }` | `string` | A short text drawn as an accent pill at the right of the row, a dot on the icon in the rail. Empty (default) draws no badge. See Badges. |
| `TsgcUIRect BoundsRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | The row of the last layout in device pixels, content coordinates before scrolling. |
| `string Caption { get; set; }` | `string` | The text of the row. It is hidden in the collapsed icon rail. |
| `TsgcNavigationItems Collection { get; }` | [TsgcNavigationItems](TsgcNavigationItems.md) | |
| `ICommand Command { get; set; }` | `ICommand` | |
| `object CommandParameter { get; set; }` | `object` | |
| `int Depth { get; set; }` | `int` | |
| `bool Enabled { get; set; }` | `bool` | A disabled item is painted muted and cannot be selected or clicked. Default True. |
| `bool Expanded { get; set; }` | `bool` | Whether the items of a group header are shown in accordion mode. Default True. |
| `string Glyph { get; set; }` | `string` | A short text or symbol, for example a letter, drawn centred in the icon slot when the item has no image. |
| `string Hint { get; set; }` | `string` | The hint of the row. In the collapsed rail an item without a Hint shows its Caption as hint. |
| `int ImageIndex { get; set; }` | `int` | Index of the image in the Images of the bar. Default -1, no image. |
| `int Index { get; }` | `int` | |
| `bool IsGroup { get; set; }` | `bool` | Makes the item a group header. A header is never selected. In accordion mode it expands and collapses the items below it until the next header. Default False. |
| `int Level { get; }` | `int` | The indent level of the row, 1 for the items of an accordion group. |
| `TsgcUINotifyEvent OnClick { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | The item was activated. Sender is the item. |
| `TsgcNavigationItemPlacement Placement { get; set; }` | `TsgcNavigationItemPlacement` | nipTop (default) or nipFooter. nipFooter pins a top level item at the bottom of the bar, after a divider, with its children and, for a group header, its items. A child item ignores it. See Footer and Menu Button. |
| `bool Separator { get; }` | `bool` | Whether the row is a separator line of a group in the rail. |
| `bool Shown { get; }` | `bool` | Whether the last layout gave the item a row. |
| `long Tag { get; set; }` | `long` | A free value for the application, Integer before XE2. |
| `bool Visible { get; set; }` | `bool` | A hidden item gets no row. Default True. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object Source)` | `void` | |
| `void Click()` | `void` | Runs the item: its OnClick when assigned, else its Action, executed with aComponent as the ActionComponent. The bar calls it after OnItemClick. |
| `string ToString()` | `string` | |

