# TsgcLayoutItem

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Overview

**Unit:** sgcEditors_Layout. Every edition, every platform, Linux64 included.

TsgcLayoutItem is one item of the tree of a TsgcLayoutModel: a group, a tabbed group, a splitter, a label, an empty space, a separator or a label and control item. It is a TCollectionItem, so a form file stores the tree of a layout control. Sizes are Integer DIPs, and 0 means automatic or no limit.

The hosts add the control: TsgcVCLLayoutItem and TsgcFMXLayoutItem publish **Control** (TControl of their framework). On a set, an item with no Name takes the Name of the control. Every level of the tree uses the item class of the host, so a nested item is also a TsgcVCLLayoutItem or a TsgcFMXLayoutItem.

### TsgcLayoutItems

The collection of the items of a group, a tabbed group or the root (a TOwnedCollection).

| Method | Returns | Description |
| --- | --- | --- |
| Add | TsgcLayoutItem | A new elkItem with no name. |
| AddGroup(aCaption) | TsgcLayoutItem | A new group with a caption and a unique name. |
| AddTabs | TsgcLayoutItem | A new tabbed group. Its child groups are the pages. |
| AddLabel(aCaption) | TsgcLayoutItem | A new label. |
| AddSpace, AddSeparator | TsgcLayoutItem | A new empty space or separator. |
| ParentItem | TsgcLayoutItem | The item that owns the collection, nil for the root. |
| Model | TsgcLayoutModel | The model of the tree. |
| Items[Index] | TsgcLayoutItem | The items, the default property. |

A splitter has no helper: add an item and set its Kind to elkSplitter, and give it a Name so the JSON keeps it.

### TsgcLayoutResponsive

A value per breakpoint above Xs, for ColumnsAt and ColumnSpanAt (a TPersistent). A value applies from its breakpoint up, and 0 takes the value of the next smaller breakpoint, as in Bootstrap 5. See Layout.

| Member | Returns | Description |
| --- | --- | --- |
| Sm, Md, Lg, Xl, Xxl | Integer | Published. The value from that breakpoint up. Default 0. A negative value is stored as 0. |
| ValueAt(aBreakpoint, aBase) | Integer | The value of aBreakpoint when it is above 0, else the value of the next smaller breakpoint above 0, else aBase. elbXs always gives aBase. |
| Values[aBreakpoint] | Integer | The value of one breakpoint. elbXs reads 0, and a write to elbXs is ignored. |
| IsEmpty | Boolean | True when every value is 0. |
| Clear |  | Sets every value to 0. |
| Assign(Source) |  | Copies the values. |

### TsgcLayoutResponsiveValue

A value per breakpoint above Xs where 0 is a real value, for OffsetAt and OrderAt (a TPersistent). -1 means inherit: the value of the next smaller breakpoint, down to the base property.

| Member | Returns | Description |
| --- | --- | --- |
| Sm, Md, Lg, Xl, Xxl | Integer | Published. The value from that breakpoint up. Default -1. A value below -1 is stored as -1. |
| ValueAt(aBreakpoint, aBase) | Integer | The value of aBreakpoint when it is 0 or more, else the value of the next smaller breakpoint that is 0 or more, else aBase. elbXs always gives aBase. |
| Values[aBreakpoint] | Integer | The value of one breakpoint. elbXs reads -1, and a write to elbXs is ignored. |
| IsEmpty, Clear, Assign(Source) |  | IsEmpty is True when every value is -1, Clear sets every value to -1 and Assign copies the values. |

### TsgcLayoutResponsiveCaption

A caption position per breakpoint above Xs, for CaptionPositionAt of an item and of the model (a TPersistent). elcDefault means inherit.

| Member | Returns | Description |
| --- | --- | --- |
| Sm, Md, Lg, Xl, Xxl | TsgcLayoutCaptionPosition | Published. The caption position from that breakpoint up. Default elcDefault. |
| ValueAt(aBreakpoint, aBase) | TsgcLayoutCaptionPosition | The value of aBreakpoint when it is not elcDefault, else the value of the next smaller breakpoint that has one, else aBase. elbXs always gives aBase. |
| Values[aBreakpoint] | TsgcLayoutCaptionPosition | The value of one breakpoint. elbXs reads elcDefault, and a write to elbXs is ignored. |
| IsEmpty, Clear, Assign(Source) |  | IsEmpty is True when every value is elcDefault, Clear sets every value to elcDefault and Assign copies the values. |

**TsgcLayoutBreakpointSet** is a set of TsgcLayoutBreakpoint, the type of HiddenAt.

### JSON

SaveToJSON of the model writes these item keys only when they are not the default:

| Key | Property | Value |
| --- | --- | --- |
| custom | Custom | `true`, right after kind. |
| captionPosition | CaptionPosition | left, top or none. |
| captionPositionAt | CaptionPositionAt | An object with the keys sm, md, lg, xl and xxl, each default, left, top or none. |
| offset, order | Offset, Order | A number above 0. |
| offsetAt, orderAt | OffsetAt, OrderAt | An object with the keys sm, md, lg, xl and xxl, -1 for inherit, such as `"offsetAt":{"sm":-1,"md":2,"lg":-1,"xl":-1,"xxl":-1}`. |
| hiddenAt | HiddenAt | An array of breakpoints in breakpoint order, such as `"hiddenAt":["xs","sm"]`. |

See TsgcLayoutModel for the other keys and the load rules.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int ActiveTab { get; set; }` | `int` | Of a tabbed group: the index of the page shown. A hidden or missing page falls back to the first page shown. Default 0. |
| `string Badge { get; set; }` | `string` | Public. A small pill after the caption, such as AI. |
| `TsgcUIRect Bounds { get; set; }` | [TsgcUIRect](TsgcUIRect.md) | Public. Set by the engine in DIPs: the box of the item, its caption, its control and, for a group or a tab page, its header. |
| `string Caption { get; set; }` | `string` | The caption of the item, the header of a group or the text of a tab page. An & marks the mnemonic, && is one &. |
| `TsgcLayoutCaptionPosition CaptionPosition { get; set; }` | [TsgcLayoutCaptionPosition](TsgcLayoutCaptionPosition.md) | elcDefault (default) takes the position of the parent group or of the model. elcLeft, elcTop or elcNone set it for this item and, for a group, for its items. |
| `TsgcUIRect CaptionRect { get; set; }` | [TsgcUIRect](TsgcUIRect.md) | Public. Set by the engine in DIPs: the box of the item, its caption, its control and, for a group or a tab page, its header. |
| `TsgcLayoutItems Collection { get; set; }` | [TsgcLayoutItems](TsgcLayoutItems.md) | |
| `int ColumnSpan { get; set; }` | `int` | The columns of the parent group the item takes. Default 1, at least 1. |
| `int Columns { get; set; }` | `int` | Of a group: the columns its items flow in. Default 1, at least 1. |
| `TsgcUIRect ControlRect { get; set; }` | [TsgcUIRect](TsgcUIRect.md) | Public. Set by the engine in DIPs: the box of the item, its caption, its control and, for a group or a tab page, its header. |
| `TsgcLayoutDirection Direction { get; set; }` | [TsgcLayoutDirection](TsgcLayoutDirection.md) | Of a group: eldVertical (default) or eldHorizontal. |
| `string DisplayName { get; }` | `string` | |
| `TsgcLayoutHAlign HAlign { get; set; }` | [TsgcLayoutHAlign](TsgcLayoutHAlign.md) | elhStretch (default), elhLeft, elhCenter or elhRight: the control in its cell. |
| `TsgcUIRect HeaderRect { get; set; }` | [TsgcUIRect](TsgcUIRect.md) | Public. Set by the engine in DIPs: the box of the item, its caption, its control and, for a group or a tab page, its header. |
| `int Height { get; set; }` | `int` | A fixed size in DIPs. 0 (default) uses the size of the control. A splitter changes them. |
| `int Index { get; set; }` | `int` | |
| `bool IsShown { get; set; }` | `bool` | Public. Set by the engine: True when the item is on screen after the last arrange. |
| `TsgcLayoutItems Items { get; }` | [TsgcLayoutItems](TsgcLayoutItems.md) | The child items of a group or a tabbed group. |
| `TsgcLayoutItemKind Kind { get; set; }` | [TsgcLayoutItemKind](TsgcLayoutItemKind.md) | elkItem (default), elkGroup, elkTabs, elkLabel, elkSpace, elkSeparator or elkSplitter. |
| `int MaxHeight { get; set; }` | `int` | The limits in DIPs. 0 (default) is no limit. |
| `int MaxWidth { get; set; }` | `int` | The limits in DIPs. 0 (default) is no limit. |
| `int MinHeight { get; set; }` | `int` | The limits in DIPs. 0 (default) is no limit. |
| `int MinWidth { get; set; }` | `int` | The limits in DIPs. 0 (default) is no limit. |
| `TsgcLayoutModel Model { get; }` | [TsgcLayoutModel](TsgcLayoutModel.md) | The model of the tree. |
| `string Name { get; set; }` | `string` | The key of the item in the JSON and in FindItem, HideItem and ShowItem. The Add helpers give unique names such as Group1, Tabs1, Label1, Space1 and Separator1. |
| `TsgcLayoutItem Parent { get; }` | [TsgcLayoutItem](TsgcLayoutItem.md) | Public, read only. The group or tabbed group that holds the item, nil at the root. |
| `bool Required { get; set; }` | `bool` | Public. Adds an asterisk to the caption. |
| `bool ShowBorder { get; set; }` | `bool` | Of a group with a Caption: the header and the frame. Default True. |
| `bool UserHidden { get; set; }` | `bool` | Public. Hidden by the user through HideItem, saved in the hidden list of the JSON. |
| `TsgcLayoutVAlign VAlign { get; set; }` | [TsgcLayoutVAlign](TsgcLayoutVAlign.md) | elvTop (default), elvCenter, elvBottom or elvStretch: the control in a higher row. |
| `bool Visible { get; set; }` | `bool` | False takes the item out of the layout and hides its control. Default True. |
| `int Width { get; set; }` | `int` | A fixed size in DIPs. 0 (default) uses the size of the control. A splitter changes them. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(TsgcLayoutItem aSource)` | `void` | Copies the properties and the child items. |
| `void DoMeasureControl(out double aWidth, out double aHeight)` | `void` | Virtual. The natural size of the control in DIPs, for the engine. |
| `bool HasControl()` | `bool` | Virtual. True when the host item holds a control. |
| `bool IsContainer()` | `bool` | True for a group and a tabbed group. |
| `string ToString()` | `string` | |

