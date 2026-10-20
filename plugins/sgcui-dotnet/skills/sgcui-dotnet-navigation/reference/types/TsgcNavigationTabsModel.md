# TsgcNavigationTabsModel

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `int ActiveIndex { get; set; }` | `int` |
| `TsgcNavigationTabCloseButtons CloseButtons { get; set; }` | [TsgcNavigationTabCloseButtons](TsgcNavigationTabCloseButtons.md) |
| `int DragIndex { get; }` | `int` |
| `int FocusedIndex { get; set; }` | `int` |
| `int HotIndex { get; }` | `int` |
| `TsgcNavigationTabHitKind HotKind { get; }` | [TsgcNavigationTabHitKind](TsgcNavigationTabHitKind.md) |
| `int InsertIndex { get; }` | `int` |
| `int LayoutHeight { get; }` | `int` |
| `double LayoutScale { get; }` | `double` |
| `int LayoutWidth { get; }` | `int` |
| `TsgcUIRect ListRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUIRect NewRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnNewTab { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnTabChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcNavigationTabCloseEvent OnTabClose { get; set; }` | [TsgcNavigationTabCloseEvent](TsgcNavigationTabCloseEvent.md) |
| `TsgcNavigationTabMovedEvent OnTabMoved { get; set; }` | [TsgcNavigationTabMovedEvent](TsgcNavigationTabMovedEvent.md) |
| `TsgcNavigationTabTearOffEvent OnTabTearOff { get; set; }` | [TsgcNavigationTabTearOffEvent](TsgcNavigationTabTearOffEvent.md) |
| `bool Overflow { get; }` | `bool` |
| `int PressedIndex { get; }` | `int` |
| `TsgcNavigationTabHitKind PressedKind { get; }` | [TsgcNavigationTabHitKind](TsgcNavigationTabHitKind.md) |
| `TsgcUIRect ScrollLeftRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `double ScrollOffset { get; set; }` | `double` |
| `TsgcUIRect ScrollRightRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `bool ShowFocus { get; set; }` | `bool` |
| `bool ShowListButton { get; set; }` | `bool` |
| `bool ShowNewButton { get; set; }` | `bool` |
| `int TabMaxWidth { get; set; }` | `int` |
| `int TabMinWidth { get; set; }` | `int` |
| `TsgcNavigationTabSizing TabSizing { get; set; }` | [TsgcNavigationTabSizing](TsgcNavigationTabSizing.md) |
| `TsgcNavigationTabs Tabs { get; set; }` | [TsgcNavigationTabs](TsgcNavigationTabs.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `double ViewLeft { get; }` | `double` |
| `double ViewRight { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcNavigationTab ActiveTab()` | [TsgcNavigationTab](TsgcNavigationTab.md) |
| `void Assign(TsgcNavigationTabsModel Source)` | `void` |
| `bool CloseTab(int aIndex)` | `bool` |
| `bool EnsureVisible(int aIndex)` | `bool` |
| `uint GetAccent()` | `uint` |
| `TsgcNavigationTabHit HitTest(double aX, double aY)` | [TsgcNavigationTabHit](TsgcNavigationTabHit.md) |
| `double InsertionX()` | `double` |
| `bool IsCloseVisible(int aIndex)` | `bool` |
| `bool IsTabSelectable(int aIndex)` | `bool` |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcUICanvas aCanvas)` | `void` |
| `bool LoadLayout(string aJSON)` | `bool` |
| `double MaxScrollOffset()` | `double` |
| `bool MoveTab(int aFrom, int aTo)` | `bool` |
| `void NewTab()` | `void` |
| `int NextTab(int aIndex, bool aWrap)` | `int` |
| `int PinnedCount()` | `int` |
| `int PrevTab(int aIndex, bool aWrap)` | `int` |
| `string SaveLayout()` | `string` |
| `bool ScrollBy(int aSteps)` | `bool` |
| `bool SelectTab(int aIndex)` | `bool` |
| `void SetDrag(int aDragIndex, int aInsertIndex)` | `void` |
| `void SetHot(int aIndex, TsgcNavigationTabHitKind aKind)` | `void` |
| `void SetPressed(int aIndex, TsgcNavigationTabHitKind aKind)` | `void` |
| `void TearOff(int aIndex, double aX, double aY)` | `void` |
| `int VisibleCount()` | `int` |

