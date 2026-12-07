# TsgcNavigationTabsModel

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Overview

**Unit:** sgcNavigation_Tabs

**TsgcNavigationTabsModel** is the framework neutral tab strip: the tabs, the sizing, the layout, the hit test and the tab actions with their events. **TsgcNavigationTabsController** in the same unit holds the mouse and keyboard rules of every host, the drag reorder and the tear-off. The VCL, FireMonkey, WinForms, WPF and Avalonia strips own one model each and only forward input and paint, so the rules are the same everywhere. sgcNavigation_Tabs_Render paints a model on any sgcUICore canvas and sgcNavigation_Tabs_Access exposes it to screen readers. The model is used from the main thread.

### Controller

**TsgcNavigationTabsController**.Create(aModel, aHost) takes an IsgcNavigationTabsHost (ShowList, Invalidate, NotifyAcc, CaptureMouse, TearOff), or nil for no visual requests. MouseDown, MouseMove, MouseUp and MouseLeave take device pixels, KeyDown(aKey, aShift, aRightToLeft) takes a TsgcNavigationTabKey, CancelDrag ends a drag without moving, and HandleCloseShortcuts turns on Ctrl+W and Ctrl+F4. A drag starts after the pointer moved 4 logical pixels, and a tab dragged 24 logical pixels above or below the strip is torn off.

### Example

```csharp
using System;
using esegece.sgcNavigation;

internal static class Program
{
    private static void Main()
    {
        TsgcNavigationTabsModel oModel = new TsgcNavigationTabsModel();
        oModel.Tabs.AddTab("Orders", "O");
        oModel.Tabs.AddTab("Customers", "C");
        oModel.SelectTab(0);
        oModel.Layout(600, 36);
        TsgcNavigationTabHit vHit = oModel.HitTest(20, 18);
        if (vHit.Kind == TsgcNavigationTabHitKind.tkTab)
            Console.WriteLine("Tab " + oModel.Tabs[vHit.Index].Caption);
    }
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | Published, see TsgcVCLNavigationTabs. |
| `int ActiveIndex { get; set; }` | `int` | Published, see TsgcVCLNavigationTabs. |
| `TsgcNavigationTabCloseButtons CloseButtons { get; set; }` | [TsgcNavigationTabCloseButtons](TsgcNavigationTabCloseButtons.md) | Published, see TsgcVCLNavigationTabs. |
| `int DragIndex { get; }` | `int` | The interaction state set by the controller and painted by the renderer. |
| `int FocusedIndex { get; set; }` | `int` | The tab the keyboard is on. |
| `int HotIndex { get; }` | `int` | The interaction state set by the controller and painted by the renderer. |
| `TsgcNavigationTabHitKind HotKind { get; }` | [TsgcNavigationTabHitKind](TsgcNavigationTabHitKind.md) | The interaction state set by the controller and painted by the renderer. |
| `int InsertIndex { get; }` | `int` | The interaction state set by the controller and painted by the renderer. |
| `int LayoutHeight { get; }` | `int` | |
| `double LayoutScale { get; }` | `double` | |
| `int LayoutWidth { get; }` | `int` | |
| `TsgcUIRect ListRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | The buttons of the last Layout in device pixels, empty when not shown. |
| `TsgcUIRect NewRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | The buttons of the last Layout in device pixels, empty when not shown. |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | |
| `TsgcUINotifyEvent OnNewTab { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | |
| `TsgcUINotifyEvent OnTabChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | |
| `TsgcNavigationTabCloseEvent OnTabClose { get; set; }` | [TsgcNavigationTabCloseEvent](TsgcNavigationTabCloseEvent.md) | |
| `TsgcNavigationTabMovedEvent OnTabMoved { get; set; }` | [TsgcNavigationTabMovedEvent](TsgcNavigationTabMovedEvent.md) | |
| `TsgcNavigationTabTearOffEvent OnTabTearOff { get; set; }` | [TsgcNavigationTabTearOffEvent](TsgcNavigationTabTearOffEvent.md) | |
| `bool Overflow { get; }` | `bool` | The tabs did not fit the strip in the last Layout, so the scroll buttons are shown. |
| `int PressedIndex { get; }` | `int` | The interaction state set by the controller and painted by the renderer. |
| `TsgcNavigationTabHitKind PressedKind { get; }` | [TsgcNavigationTabHitKind](TsgcNavigationTabHitKind.md) | The interaction state set by the controller and painted by the renderer. |
| `TsgcUIRect ScrollLeftRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | The buttons of the last Layout in device pixels, empty when not shown. |
| `double ScrollOffset { get; set; }` | `double` | The scroll position of the unpinned tabs in logical pixels, clamped by Layout. |
| `TsgcUIRect ScrollRightRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | The buttons of the last Layout in device pixels, empty when not shown. |
| `bool ShowFocus { get; set; }` | `bool` | |
| `bool ShowListButton { get; set; }` | `bool` | Published, see TsgcVCLNavigationTabs. |
| `bool ShowNewButton { get; set; }` | `bool` | Published, see TsgcVCLNavigationTabs. |
| `int TabMaxWidth { get; set; }` | `int` | Published, see TsgcVCLNavigationTabs. |
| `int TabMinWidth { get; set; }` | `int` | Published, see TsgcVCLNavigationTabs. |
| `TsgcNavigationTabSizing TabSizing { get; set; }` | [TsgcNavigationTabSizing](TsgcNavigationTabSizing.md) | Published, see TsgcVCLNavigationTabs. |
| `TsgcNavigationTabs Tabs { get; set; }` | [TsgcNavigationTabs](TsgcNavigationTabs.md) | Published, see TsgcVCLNavigationTabs. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) | Published, see TsgcVCLNavigationTabs. |
| `double ViewLeft { get; }` | `double` | |
| `double ViewRight { get; }` | `double` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcNavigationTab ActiveTab()` | [TsgcNavigationTab](TsgcNavigationTab.md) | The active tab (nil when none), the number of pinned tabs and of visible tabs. |
| `void Assign(TsgcNavigationTabsModel Source)` | `void` | |
| `bool CloseTab(int aIndex)` | `bool` | Fires OnTabClose, deletes the tab, activates the next one (the previous one at the end) and fires OnTabChange. The Control is not freed. False when refused. |
| `bool EnsureVisible(int aIndex)` | `bool` | Scrolling of the unpinned tabs. |
| `uint GetAccent()` | `uint` | |
| `TsgcNavigationTabHit HitTest(double aX, double aY)` | [TsgcNavigationTabHit](TsgcNavigationTabHit.md) | The part under a point: Kind is tkNone, tkTab, tkClose, tkNew, tkList, tkScrollLeft or tkScrollRight, and Index the tab of tkTab and tkClose. |
| `double InsertionX()` | `double` | |
| `bool IsCloseVisible(int aIndex)` | `bool` | |
| `bool IsTabSelectable(int aIndex)` | `bool` | |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcUICanvas aCanvas)` | `void` | Computes the tabs and buttons of a strip in device pixels. aCanvas measures the captions, nil uses an internal canvas with the embedded font. |
| `bool LoadLayout(string aJSON)` | `bool` | The order, the pinned state and the active tab as JSON, by Name. Registered edition. |
| `double MaxScrollOffset()` | `double` | Scrolling of the unpinned tabs. |
| `bool MoveTab(int aFrom, int aTo)` | `bool` | Moves a tab inside its block, so pinned tabs stay first, and fires OnTabMoved. |
| `void NewTab()` | `void` | Fires OnNewTab. |
| `int NextTab(int aIndex, bool aWrap)` | `int` | The next or previous selectable tab, -1 when none. |
| `int PinnedCount()` | `int` | The active tab (nil when none), the number of pinned tabs and of visible tabs. |
| `int PrevTab(int aIndex, bool aWrap)` | `int` | The next or previous selectable tab, -1 when none. |
| `string SaveLayout()` | `string` | The order, the pinned state and the active tab as JSON, by Name. Registered edition. |
| `bool ScrollBy(int aSteps)` | `bool` | Scrolling of the unpinned tabs. |
| `bool SelectTab(int aIndex)` | `bool` | Activates a tab as a click does and fires OnTabChange when it changed. |
| `void SetDrag(int aDragIndex, int aInsertIndex)` | `void` | |
| `void SetHot(int aIndex, TsgcNavigationTabHitKind aKind)` | `void` | |
| `void SetPressed(int aIndex, TsgcNavigationTabHitKind aKind)` | `void` | |
| `void TearOff(int aIndex, double aX, double aY)` | `void` | Fires OnTabTearOff. Registered edition. |
| `int VisibleCount()` | `int` | The active tab (nil when none), the number of pinned tabs and of visible tabs. |

