# TsgcNavigationBreadcrumbModel

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Overview

**Unit:** sgcNavigation_Breadcrumb

**TsgcNavigationBreadcrumbModel** is the framework neutral breadcrumb bar: the segments, Path, the link to a navigation model, the layout, the hit test and the segment actions with their events. **TsgcNavigationBreadcrumbController** in the same unit holds the mouse and keyboard rules, the chevron and overflow lists and the edit mode. Every breadcrumb control owns one model and one controller. The model is used from the main thread.

### Layout

Every segment is a button with an optional icon and a caption, followed by a slot with the chevron when HasChildren is True, else a separator (not after the last segment). When the segments do not fit, the leading ones are folded into the overflow button ('...') at the left. The last segment always stays visible and its caption is shortened when even it does not fit. The free space after the last segment is the edit area.

### Controller

**TsgcNavigationBreadcrumbController**.Create(aModel, aHost) takes an IsgcNavigationBreadcrumbHost (Invalidate, ShowList, BeginEdit, EndEdit, NotifyAcc). KeyDown(aKey, aShift, aRightToLeft) moves the focus with Left, Right, Home and End, activates with Enter, opens the list of the focused chevron or overflow button with Down or Alt+Down, and begins the edit with F4 or Ctrl+L. OpenChildren, OpenOverflow, ListItemClick, BeginEdit, EndEdit and CancelEdit are the same actions in code. BeginEdit returns False without the Registered edition.

### Example

```csharp
using System;
using esegece.sgcNavigation;

internal static class BreadcrumbSample
{
    public static void Show(TsgcNavigationModel aTree)
    {
        TsgcNavigationBreadcrumbModel oModel = new TsgcNavigationBreadcrumbModel();
        oModel.PathDelimiter = " / ";
        oModel.NavigationModel = aTree;
        oModel.UpdateFromNavigation();
        Console.WriteLine(oModel.Path);
    }
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | Published, see TsgcVCLNavigationBreadcrumb. |
| `bool AutoTruncate { get; set; }` | `bool` | Published, see TsgcVCLNavigationBreadcrumb. |
| `bool EditReadOnly { get; set; }` | `bool` | |
| `int FocusedIndex { get; set; }` | `int` | The segment the keyboard is on, CS_NAVIGATION_BREADCRUMB_OVERFLOW (-2) for the overflow button, or -1. |
| `int HotIndex { get; }` | `int` | |
| `TsgcNavigationBreadcrumbHitKind HotKind { get; }` | [TsgcNavigationBreadcrumbHitKind](TsgcNavigationBreadcrumbHitKind.md) | |
| `int LayoutHeight { get; }` | `int` | |
| `double LayoutScale { get; }` | `double` | |
| `int LayoutWidth { get; }` | `int` | |
| `TsgcNavigationModel NavigationModel { get; set; }` | [TsgcNavigationModel](TsgcNavigationModel.md) | A TsgcNavigationModel, not owned. The segments follow its selected item and the ancestors of the item (ParentOf), and a segment lists the items one level below it. The host clears it before the navigation model is freed. Each segment then has the item in its ItemIndex. |
| `int OverflowCount { get; }` | `int` | The leading segments folded into the overflow button by the last Layout, and the button. |
| `TsgcUIRect OverflowRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | The leading segments folded into the overflow button by the last Layout, and the button. |
| `object Owner { get; }` | `object` | |
| `string Path { get; set; }` | `string` | The captions joined by PathDelimiter. Setting it splits the text into new segments. |
| `string PathDelimiter { get; set; }` | `string` | Published, see TsgcVCLNavigationBreadcrumb. |
| `int PressedIndex { get; }` | `int` | |
| `TsgcNavigationBreadcrumbHitKind PressedKind { get; }` | [TsgcNavigationBreadcrumbHitKind](TsgcNavigationBreadcrumbHitKind.md) | |
| `TsgcNavigationBreadcrumbSegments Segments { get; set; }` | [TsgcNavigationBreadcrumbSegments](TsgcNavigationBreadcrumbSegments.md) | Published, see TsgcVCLNavigationBreadcrumb. |
| `bool ShowFocus { get; set; }` | `bool` | |
| `bool ShowRootIcon { get; set; }` | `bool` | Published, see TsgcVCLNavigationBreadcrumb. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) | Published, see TsgcVCLNavigationBreadcrumb. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnChange` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | |
| `OnGetChildren` | [TsgcNavigationBreadcrumbChildrenEvent](TsgcNavigationBreadcrumbChildrenEvent.md) | |
| `OnListItemClick` | [TsgcNavigationBreadcrumbListItemEvent](TsgcNavigationBreadcrumbListItemEvent.md) | |
| `OnPathEdit` | [TsgcNavigationBreadcrumbPathEditEvent](TsgcNavigationBreadcrumbPathEditEvent.md) | |
| `OnSegmentClick` | [TsgcNavigationBreadcrumbSegmentEvent](TsgcNavigationBreadcrumbSegmentEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ApplyPath(string aPath)` | `void` | Sets Path and, when linked, selects the item with that path. |
| `void Assign(object Source)` | `void` | |
| `bool ClickSegment(int aIndex)` | `bool` | When linked, selects the item of the segment. Else with AutoTruncate removes the segments after it. Then fires OnSegmentClick. |
| `bool EditPath(string aText)` | `bool` | A committed edit: OnPathEdit, then ApplyPath. False when refused. |
| `int FirstFocusable()` | `int` | |
| `uint GetAccent()` | `uint` | |
| `void GetChildren(int aSegment, TsgcNavigationBreadcrumbList aList)` | `void` | The linked items one level below the segment (Objects[] is the item index), then OnGetChildren. |
| `void GetOverflowSegments(TsgcNavigationBreadcrumbList aList)` | `void` | The captions of the folded segments. |
| `TsgcNavigationBreadcrumbHit HitTest(double aX, double aY)` | [TsgcNavigationBreadcrumbHit](TsgcNavigationBreadcrumbHit.md) | Kind is bkNone, bkSegment, bkChevron, bkOverflow or bkEditArea, Index the segment. |
| `bool IsFocusable(int aIndex)` | `bool` | |
| `int LastFocusable()` | `int` | |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcUICanvas aCanvas)` | `void` | Syncs the segments with NavigationModel, then lays them out in device pixels. |
| `void ListItemClick(int aSegmentIndex, int aItemIndex, TsgcNavigationBreadcrumbList aItems)` | `void` | |
| `int NextFocusable(int aIndex)` | `int` | |
| `int PrevFocusable(int aIndex)` | `int` | |
| `void SetHot(int aIndex, TsgcNavigationBreadcrumbHitKind aKind)` | `void` | |
| `void SetPressed(int aIndex, TsgcNavigationBreadcrumbHitKind aKind)` | `void` | |
| `void UpdateFromNavigation()` | `void` | Rebuilds the segments from the linked model. The hosts call it on every change of the bar. |

