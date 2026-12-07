# TsgcNavigationModel

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Overview

**Unit:** sgcNavigation_Model

**TsgcNavigationModel** is the framework neutral model of a navigation bar. Every bar owns one, published through its **Model** property, and a model can also be created on its own, with no control, to render a bar as an image or to test the layout. It has no VCL or FMX dependency and builds on every platform. It is meant to be used from the main thread.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | |
| `bool AllowMultiExpand { get; set; }` | `bool` | |
| `bool Collapsed { get; set; }` | `bool` | |
| `int CollapsedWidth { get; set; }` | `int` | |
| `IsgcUICommandSource CommandSource { get; }` | [IsgcUICommandSource](IsgcUICommandSource.md) | |
| `int ExpandedWidth { get; set; }` | `int` | |
| `string Filter { get; set; }` | `string` | |
| `TsgcNavigationFilterMode FilterMode { get; set; }` | [TsgcNavigationFilterMode](TsgcNavigationFilterMode.md) | |
| `int FocusedIndex { get; set; }` | `int` | The item with the keyboard focus, -1 when none. |
| `int GroupHeight { get; set; }` | `int` | |
| `int HotIndex { get; set; }` | `int` | The item under the mouse, -1 when none. |
| `int Indent { get; set; }` | `int` | |
| `int ItemHeight { get; set; }` | `int` | |
| `TsgcNavigationItems Items { get; }` | [TsgcNavigationItems](TsgcNavigationItems.md) | |
| `double LayoutScale { get; }` | `double` | The scale of the last Layout. |
| `int LayoutWidth { get; }` | `int` | The width of the last Layout, device pixels. |
| `TsgcNavigationMode Mode { get; set; }` | [TsgcNavigationMode](TsgcNavigationMode.md) | |
| `TsgcNavigationActivateEvent OnActivateItem { get; set; }` | [TsgcNavigationActivateEvent](TsgcNavigationActivateEvent.md) | |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | The model changed and needs a repaint. The bar assigns it, so use it only on a model created on its own. |
| `int PressedIndex { get; set; }` | `int` | The item being pressed, -1 when none. |
| `string SearchPlaceholder { get; set; }` | `string` | |
| `int SelectedIndex { get; set; }` | `int` | |
| `bool ShowFocus { get; set; }` | `bool` | Paints the focus rectangle. The control sets it while the keyboard is used. |
| `bool ShowMenuButton { get; set; }` | `bool` | |
| `bool ShowSearch { get; set; }` | `bool` | |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ActivateItem(int aIndex, TsgcNavigationPart aPart)` | `void` | |
| `void Assign(object Source)` | `void` | |
| `void Collapse(int aIndex)` | `void` | |
| `void CollapseAll()` | `void` | |
| `double ContentHeight()` | `double` | Height of the rows plus the padding of the last Layout, device pixels. |
| `int CurrentWidth()` | `int` | The logical width for the current Collapsed state, ExpandedWidth or CollapsedWidth. |
| `void DefaultActivateItem(int aIndex, TsgcNavigationPart aPart)` | `void` | |
| `void Expand(int aIndex, bool aRecursive)` | `void` | |
| `void ExpandAll()` | `void` | |
| `TsgcUIRect FooterRect()` | [TsgcUIRect](TsgcUIRect.md) | |
| `uint GetAccent()` | `uint` | The accent colour in use: AccentColor, or the accent of the theme when it is 0. |
| `int GroupOf(int aIndex)` | `int` | The group header an item belongs to, -1 when the item is a group or no group precedes it. |
| `bool HandleChar(char aChar)` | `bool` | |
| `bool HandleKey(TsgcNavigationKey aKey, bool aRightToLeft)` | `bool` | |
| `bool HasChildren(int aIndex)` | `bool` | |
| `int HitTest(double aX, double aY, out TsgcNavigationPart aPart)` | `int` | The item at a point in content coordinates of the last Layout, -1 when none. aPart is npItem, or npExpander on the expander of an accordion group. An overload has no aPart. Disabled items are reported, a rail separator is not. |
| `int HitTest(double aX, double aY)` | `int` | The item at a point in content coordinates of the last Layout, -1 when none. aPart is npItem, or npExpander on the expander of an accordion group. An overload has no aPart. Disabled items are reported, a rail separator is not. |
| `bool IsFooterItem(int aIndex)` | `bool` | |
| `bool IsItemExpanded(int aIndex)` | `bool` | |
| `bool IsItemFocusable(int aIndex)` | `bool` | Whether the keyboard can stop on the item: shown, enabled, and not a group header, except in the expanded accordion. |
| `bool IsItemShown(int aIndex)` | `bool` | Whether the item gets a row with the current Mode, Collapsed and group state. |
| `string ItemPath(int aIndex)` | `string` | |
| `void Layout(int aWidth, double aScale, double aHeight, double aScrollY)` | `void` | Computes the rows for a bar aWidth device pixels wide. aScale multiplies every logical size. |
| `int[] MatchPositions(int aIndex)` | `int[]` | |
| `TsgcUIRect MenuRect()` | [TsgcUIRect](TsgcUIRect.md) | |
| `int NextVisible(int aIndex)` | `int` | The next focusable item, -1 when none. NextVisible(-1) is the first one. |
| `int ParentOf(int aIndex)` | `int` | |
| `int PrevVisible(int aIndex)` | `int` | The previous focusable item, -1 when none. PrevVisible(Items.Count) is the last one. |
| `void ResetTypeAhead()` | `void` | |
| `TsgcUIRect SearchRect()` | [TsgcUIRect](TsgcUIRect.md) | |
| `void ToggleGroup(int aIndex)` | `void` | Expands or collapses a group header. Expanding collapses the other groups when AllowMultiExpand is False. |

