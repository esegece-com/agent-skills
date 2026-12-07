# TsgcGridFilterBuilderView

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Overview

**Class:** TsgcGridFilterBuilderView (unit sgcGrid_FilterBuilder_View, every edition, Linux64 safe). Its accessibility provider is **TsgcGridFilterBuilderAccProvider** (unit sgcGrid_FilterBuilder_Access).

The framework neutral view of the filter builder. TsgcVCLFilterBuilder and TsgcFMXFilterBuilder host it, and the .NET builders host its C# twin. It owns a **TsgcUIFilter** (see Filter Conditions) and shows its tree as rows, one row per node in tree order, the root group first. It lays out, paints, hit tests and handles the keys; the in place editors belong to the host. Use it directly to write your own host, or through the View property of a builder.

### Layout

- Logical pixels at 96 dpi, left to right: rows 32 high, 24 of indent per level with tree lines, pills 24 high. Paint takes the scale of the device.
- A group row has its operator pill (not on an empty root), the add condition and add group links and the remove button (not on the root). A condition row has the field, operator and value pills, a second value for Between and NotBetween, one pill with the joined list for In and NotIn, and the remove button on the hot or focused row.
- An empty root shows EmptyText below its row. Invalid parts get an error frame, the focused part a focus ring and the hot row a hover fill. A painted scroll bar appears when the rows do not fit.
- In right to left the host mirrors the canvas before Paint and passes Left and Right through VisualKey. RightToLeft only sets the base direction of the texts.

### Accessibility provider

TsgcGridFilterBuilderAccProvider.Create(aHost, aView) gives UI Automation a tree named by AccessibleName, one tree item per row, with combo boxes for the field, operator and group operator, edits for the values and buttons for add and remove. The keys are sgcUIAccKey(Ord(part), node Id, 0). The provider does not hook the view: the host calls **NotifyFocus** from OnFocusChange and **NotifyStructure** from OnStructureChange. KeyOf(aNode, aPart) and FocusedKey return the key of a part.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `CultureInfo Culture { get; set; }` | `CultureInfo` | |
| `bool EditDropDown { get; }` | `bool` | Read only. True between BeginEdit and EndEdit; EditDropDown is True inside OnEditRequest when Alt+Down started it. |
| `bool Editing { get; }` | `bool` | Read only. True between BeginEdit and EndEdit; EditDropDown is True inside OnEditRequest when Alt+Down started it. |
| `string EmptyText { get; set; }` | `string` | The hint of an empty filter. |
| `TsgcUIFilterFields Fields { get; set; }` | [TsgcUIFilterFields](TsgcUIFilterFields.md) | The field list of the filter, not owned. |
| `TsgcUIFilter Filter { get; }` | [TsgcUIFilter](TsgcUIFilter.md) | Read only, owned. The view handles Filter.OnChange: it rebuilds the rows and keeps the focus by node Id. |
| `TsgcUIFilterNode FocusedNode { get; set; }` | [TsgcUIFilterNode](TsgcUIFilterNode.md) | The focused row and part. |
| `TsgcGridFilterBuilderPart FocusedPart { get; set; }` | [TsgcGridFilterBuilderPart](TsgcGridFilterBuilderPart.md) | The focused row and part. |
| `bool ReadOnly { get; set; }` | `bool` | The text direction, and no editing, adding or removing. |
| `bool RightToLeft { get; set; }` | `bool` | The text direction, and no editing, adding or removing. |
| `double ScrollY { get; set; }` | `double` | The vertical scroll position, logical pixels. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) | The colours of the rows and pills. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `CancelEdit` | `EventHandler` | |
| `EditRequest` | `EventHandler<TsgcGridFilterBuilderEditEventArgs>` | |
| `FocusChange` | `EventHandler` | |
| `Invalidate` | `EventHandler` | |
| `StructureChange` | `EventHandler` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcUIFilterCondition AddCondition()` | [TsgcUIFilterCondition](TsgcUIFilterCondition.md) | Edit the tree at the focused node. AddCondition and AddGroup return nil while ReadOnly. |
| `TsgcUIFilterGroup AddGroup()` | [TsgcUIFilterGroup](TsgcUIFilterGroup.md) | Edit the tree at the focused node. AddCondition and AddGroup return nil while ReadOnly. |
| `void BeginEdit()` | `void` | The host calls them around its editor. |
| `double ContentHeight()` | `double` | The rows and scrolling. |
| `void EndEdit()` | `void` | The host calls them around its editor. |
| `void EnsureVisible(TsgcUIFilterNode aNode)` | `void` | The rows and scrolling. |
| `void GetChoices(TsgcUIFilterNode aNode, TsgcGridFilterBuilderPart aPart, IList<string> aItems, out int aIndex)` | `void` | The items of a choice part (visible field captions, the operators of the field type, the group operators, True and False, or the Values of the field) and the pick of the user. On a list part SelectChoice adds or removes the item. |
| `bool KeyDown(int aKey, TsgcGridFilterBuilderShiftState aShift)` | `bool` | The keys of the keyboard table, with the neutral key codes CS_FB_KEY_*. Tab and Shift+Tab return False at the ends so the host moves the focus out. Ctrl+Enter is left to the host. |
| `bool KeyPress(char aChar)` | `bool` | The keys of the keyboard table, with the neutral key codes CS_FB_KEY_*. Tab and Shift+Tab return False at the ends so the host moves the focus out. Ctrl+Enter is left to the host. |
| `void MouseDown(double aX, double aY, TsgcGridFilterBuilderShiftState aShift)` | `void` | The mouse in logical coordinates. |
| `void MouseLeave()` | `void` | The mouse in logical coordinates. |
| `void MouseMove(double aX, double aY)` | `void` | The mouse in logical coordinates. |
| `void MouseUp(double aX, double aY)` | `void` | The mouse in logical coordinates. |
| `void MouseWheel(int aDelta)` | `void` | The mouse in logical coordinates. |
| `bool MoveFocused(int aDelta)` | `bool` | Edit the tree at the focused node. AddCondition and AddGroup return nil while ReadOnly. |
| `void Paint(TsgcUICanvas aCanvas, double aScale)` | `void` | Paints the view on a TsgcUICanvas at aScale device pixels per logical pixel. |
| `bool PartAt(double aX, double aY, out TsgcUIFilterNode aNode, out TsgcGridFilterBuilderPart aPart)` | `bool` | The part under a logical, scrolled point. fbpRow on a row outside its parts, fbpScroll on the scroll bar, False outside the rows. |
| `TsgcGridFilterBuilderEditKind PartEditKind(TsgcUIFilterNode aNode, TsgcGridFilterBuilderPart aPart)` | [TsgcGridFilterBuilderEditKind](TsgcGridFilterBuilderEditKind.md) | The editor kind of a part and its display text. |
| `TsgcUIRect PartRect(TsgcUIFilterNode aNode, TsgcGridFilterBuilderPart aPart)` | [TsgcUIRect](TsgcUIRect.md) | The rectangle of a part, empty when the row has no such part. The host opens its editor over it. |
| `string PartText(TsgcUIFilterNode aNode, TsgcGridFilterBuilderPart aPart)` | `string` | The editor kind of a part and its display text. |
| `bool RemoveFocused()` | `bool` | Edit the tree at the focused node. AddCondition and AddGroup return nil while ReadOnly. |
| `int RowCount()` | `int` | The rows and scrolling. |
| `TsgcUIFilterNode RowNode(int aRow)` | [TsgcUIFilterNode](TsgcUIFilterNode.md) | The rows and scrolling. |
| `int RowOf(TsgcUIFilterNode aNode)` | `int` | The rows and scrolling. |
| `void SelectChoice(TsgcUIFilterNode aNode, TsgcGridFilterBuilderPart aPart, int aIndex)` | `void` | The items of a choice part (visible field captions, the operators of the field type, the group operators, True and False, or the Values of the field) and the pick of the user. On a list part SelectChoice adds or removes the item. |
| `void SetBounds(double aWidth, double aHeight)` | `void` | The size of the view, logical pixels. |
| `bool SetPartText(TsgcUIFilterNode aNode, TsgcGridFilterBuilderPart aPart, string aText)` | `bool` | Writes a typed display text as the invariant value. False keeps the editor open with the error. A list is split on commas. |

