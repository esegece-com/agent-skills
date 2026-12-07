# TsgcLayoutModel

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Overview

**Unit:** sgcEditors_Layout. Every edition, every platform, Linux64 included.

TsgcLayoutModel holds the tree of TsgcLayoutItem of a layout control and its layout properties, and saves and loads the layout as JSON. It has no user interface: the VCL and FireMonkey layout controls publish its properties, and the .NET controls use the same model in C#. The JSON a Delphi application writes loads in a .NET application and the other way round.

`constructor Create(aOwner: TPersistent; aItemClass: TsgcLayoutItemClass = nil)`: aOwner owns the model and the root collection (the host control, or nil), and aItemClass is the item class of every level, nil for TsgcLayoutItem.

### TsgcLayoutBreakpoints

The minimum width in DIPs of each breakpoint above Xs (a TPersistent). The width compared is the width of the layout control, so one breakpoint applies to the whole layout. TsgcLayoutBreakpoint is elbXs, elbSm, elbMd, elbLg, elbXl or elbXxl. See Layout.

| Member | Returns | Description |
| --- | --- | --- |
| Sm, Md, Lg, Xl, Xxl | Integer | Published. The width where the breakpoint starts: 576, 768, 992, 1200 and 1400 by default. A negative value is stored as 0, and 0 disables the breakpoint. |
| BreakpointOf(aWidth: Double) | TsgcLayoutBreakpoint | The largest breakpoint whose width is above 0 and at most aWidth, elbXs when there is none. |
| WidthOf(aBreakpoint) | Integer | The width of aBreakpoint, 0 for elbXs. |
| Assign(Source) |  | Copies the widths. |

### JSON

The root has the keys format (always sgcLayout), version (1), responsive (always true), direction, columns, columnsAt, captionPosition, captionPositionAt, items and hidden. An item has name (always) and kind, custom, caption, captionPosition, captionPositionAt, visible, direction, columns, columnsAt, span, spanAt, offset, offsetAt, order, orderAt, hiddenAt, width, height, activeTab and items, in this order. A key with its default value is left out. The text values are group, tabs, item, label, space, separator and splitter for kind, vertical and horizontal for direction, and default, left, top and none for captionPosition.

LoadFromJSON matches the items by name. A matched item moves to the parent and the index it has in the JSON and takes its keys, and a missing key resets the property to its default. A JSON item whose name is empty, unknown, already used or of another kind is skipped with its children. Items missing from the JSON stay, after the placed items of their old parent. A load never touches the control of an item. hidden lists the names hidden by the user, every other item is shown.

Custom items are the only items a load creates or frees. A JSON item with `"custom":true` whose name is not in the model is created with AddCustomItem, under its JSON name, when its kind is not item. A custom JSON item of kind item is skipped like any unknown name. After the load every model item with Custom True whose name is not in the JSON is removed: its children move to its parent in its place, in their order, and then it is freed. Items with Custom False are never created or freed by a load, so undo and redo of the customizer, which restore a saved text, add and remove the groups of the user correctly.

The root key columnsAt and the item keys columnsAt and spanAt hold ColumnsAt and ColumnSpanAt: an object with the keys sm, md, lg, xl and xxl, such as `"spanAt":{"sm":0,"md":6,"lg":4,"xl":0,"xxl":0}`. They are written only when a value is set. See TsgcLayoutItem for captionPositionAt, offset, offsetAt, order, orderAt, hiddenAt and custom.

The root key **responsive** tells how a load treats the responsive keys that are missing: columnsAt, spanAt, offsetAt, orderAt, captionPositionAt, offset, order, hiddenAt and the item key captionPosition. With `"responsive":true`, as SaveToJSON always writes, a missing key means the default value: no value per breakpoint, offset 0, order 0, no hiddenAt and elcDefault. A text without the responsive key, saved by an older build, keeps the current values of these properties, so it keeps the values of the design. Breakpoints and PreviewBreakpoint are not saved, because they are settings of the application.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool AlignCaptions { get; set; }` | `bool` | One caption width per group column, so the controls line up. Default True. |
| `TsgcLayoutCaptionPosition CaptionPosition { get; set; }` | [TsgcLayoutCaptionPosition](TsgcLayoutCaptionPosition.md) | The position of the captions whose item says elcDefault. Default elcLeft. |
| `int CaptionSpacing { get; set; }` | `int` | The space in DIPs between a caption and its control. Default 6. |
| `int CaptionWidth { get; set; }` | `int` | A fixed caption width in DIPs. 0 (default) measures the captions. |
| `int Columns { get; set; }` | `int` | The columns of the root. Default 1. |
| `TsgcLayoutDirection Direction { get; set; }` | [TsgcLayoutDirection](TsgcLayoutDirection.md) | eldVertical (default) or eldHorizontal for the root. |
| `IList<string> HiddenItems { get; }` | `IList<string>` | Public, read only. The names of the items hidden by the user, depth first. |
| `int ItemSpacing { get; set; }` | `int` | The space in DIPs between two items. Default 6. |
| `TsgcLayoutItems Items { get; }` | [TsgcLayoutItems](TsgcLayoutItems.md) | The items of the root. |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | Any change of an item or of a property, once per BeginUpdate and EndUpdate pair, and once per LoadFromJSON. The layout controls use it to arrange and to fire their OnLayoutChange. |
| `object Owner { get; }` | `object` | |
| `int Padding { get; set; }` | `int` | The space in DIPs inside the layout and inside a framed group. Default 8. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(TsgcLayoutModel aSource)` | `void` | Copies the properties and the items of another model. |
| `void BeginUpdate()` | `void` | Groups changes into one OnChange. |
| `void Changed()` | `void` | Fires OnChange, or marks a change while an update is open. |
| `void EndUpdate()` | `void` | Groups changes into one OnChange. |
| `TsgcLayoutItem FindItem(string aName)` | [TsgcLayoutItem](TsgcLayoutItem.md) | Depth first, not case sensitive. nil when there is none. |
| `void HideItem(string aName)` | `void` | Sets or clears UserHidden of the item. |
| `bool LoadFromJSON(string aJSON)` | `bool` | Applies a saved layout. The text is checked in full first: invalid JSON, another format or a newer version return False and change nothing. |
| `bool MoveItem(TsgcLayoutItem aItem, TsgcLayoutItem aNewParent, int aIndex)` | `bool` | Moves aItem into aNewParent (nil is the root) at aIndex, clamped. False for a nil item, a parent that is not a container or a parent inside aItem. |
| `string SaveToJSON()` | `string` | The layout as JSON. Default values are left out. |
| `void ShowItem(string aName)` | `void` | Sets or clears UserHidden of the item. |

