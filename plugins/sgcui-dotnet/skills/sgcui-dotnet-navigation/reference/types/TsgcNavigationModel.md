# TsgcNavigationModel

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AllowMultiExpand { get; set; }` | `bool` |
| `bool Collapsed { get; set; }` | `bool` |
| `int CollapsedWidth { get; set; }` | `int` |
| `IsgcUICommandSource CommandSource { get; }` | [IsgcUICommandSource](IsgcUICommandSource.md) |
| `int ExpandedWidth { get; set; }` | `int` |
| `string Filter { get; set; }` | `string` |
| `TsgcNavigationFilterMode FilterMode { get; set; }` | [TsgcNavigationFilterMode](TsgcNavigationFilterMode.md) |
| `int FocusedIndex { get; set; }` | `int` |
| `int GroupHeight { get; set; }` | `int` |
| `int HotIndex { get; set; }` | `int` |
| `int Indent { get; set; }` | `int` |
| `int ItemHeight { get; set; }` | `int` |
| `TsgcNavigationItems Items { get; }` | [TsgcNavigationItems](TsgcNavigationItems.md) |
| `double LayoutScale { get; }` | `double` |
| `int LayoutWidth { get; }` | `int` |
| `TsgcNavigationMode Mode { get; set; }` | [TsgcNavigationMode](TsgcNavigationMode.md) |
| `TsgcNavigationActivateEvent OnActivateItem { get; set; }` | [TsgcNavigationActivateEvent](TsgcNavigationActivateEvent.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `int PressedIndex { get; set; }` | `int` |
| `string SearchPlaceholder { get; set; }` | `string` |
| `int SelectedIndex { get; set; }` | `int` |
| `bool ShowFocus { get; set; }` | `bool` |
| `bool ShowMenuButton { get; set; }` | `bool` |
| `bool ShowSearch { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ActivateItem(int aIndex, TsgcNavigationPart aPart)` | `void` |
| `void Assign(object Source)` | `void` |
| `void Collapse(int aIndex)` | `void` |
| `void CollapseAll()` | `void` |
| `double ContentHeight()` | `double` |
| `int CurrentWidth()` | `int` |
| `void DefaultActivateItem(int aIndex, TsgcNavigationPart aPart)` | `void` |
| `void Expand(int aIndex, bool aRecursive)` | `void` |
| `void ExpandAll()` | `void` |
| `TsgcUIRect FooterRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `uint GetAccent()` | `uint` |
| `int GroupOf(int aIndex)` | `int` |
| `bool HandleChar(char aChar)` | `bool` |
| `bool HandleKey(TsgcNavigationKey aKey, bool aRightToLeft)` | `bool` |
| `bool HasChildren(int aIndex)` | `bool` |
| `int HitTest(double aX, double aY, out TsgcNavigationPart aPart)` | `int` |
| `int HitTest(double aX, double aY)` | `int` |
| `bool IsFooterItem(int aIndex)` | `bool` |
| `bool IsItemExpanded(int aIndex)` | `bool` |
| `bool IsItemFocusable(int aIndex)` | `bool` |
| `bool IsItemShown(int aIndex)` | `bool` |
| `string ItemPath(int aIndex)` | `string` |
| `void Layout(int aWidth, double aScale, double aHeight, double aScrollY)` | `void` |
| `int[] MatchPositions(int aIndex)` | `int[]` |
| `TsgcUIRect MenuRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `int NextVisible(int aIndex)` | `int` |
| `int ParentOf(int aIndex)` | `int` |
| `int PrevVisible(int aIndex)` | `int` |
| `void ResetTypeAhead()` | `void` |
| `TsgcUIRect SearchRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `void ToggleGroup(int aIndex)` | `void` |

