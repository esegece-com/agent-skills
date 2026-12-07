# TsgcAvaloniaActivityFeed

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Avalonia
host: Avalonia
delphi: TsgcVCLActivityFeed, TsgcFMXActivityFeed (unit sgcDashboard_Activity_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboard_Activity_VCL. **Package:** sgcDashboard (runtime), on the **SGC Dashboard** palette page. .NET: TsgcWinFormsActivityFeed, TsgcWpfActivityFeed and TsgcAvaloniaActivityFeed.

The VCL activity feed, Windows only: the items of a TsgcDashboardActivityModel, newest first, grouped by day, each with the avatar of its actor, the verb, the object and a relative time. The list is virtualized: only the visible lines are painted, and a live item is appended without rebuilding the list. See Activity Feed and Audit Trail for day groups, times, filters, paging and accessibility.

The activity feed is in every edition of sgcDashboard, Community included.

The control descends from TsgcVCLCustomActivityView, shared with TsgcVCLAuditTrail. It hosts a framework neutral TsgcDashboardActivityViewCore, which keeps the line index, the scroll position and the selection and paints; the control owns the window, the native vertical scroll bar, a timer for the animated scrolls, the relative times and the automatic paging, and the input. It publishes the properties and events of the tables below plus Align, Anchors, Constraints, Enabled, ParentShowHint, PopupMenu, ShowHint, TabOrder, TabStop (True by default), Visible and the usual click, key, mouse and focus events.

### Mouse and keyboard

A click on an item, its actor or its object selects the item and raises OnItemClick, OnActorClick or OnObjectClick. A click on the "load older" row loads older items, a click on the new items pill scrolls to the newest. Up, Down, PageUp, PageDown, Home and End move the selection, Enter raises OnItemClick and Ctrl+C copies the selected item. With an empty Hint and ShowHint True the tooltip is the text of the item and its details. Right to left layouts are mirrored by the base control.

### .NET

The .NET classes are **TsgcWinFormsActivityFeed**, **TsgcWpfActivityFeed** and **TsgcAvaloniaActivityFeed**, with the base classes TsgcWinFormsCustomActivityView, TsgcWpfCustomActivityView and TsgcAvaloniaCustomActivityView, in the esegece.sgcDashboard namespace. See .NET Classes.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaActivityFeed x:Name="AvaloniaActivityFeed1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AnnounceNewProperty` | `bool` | `TsgcAvaloniaCustomActivityView` |
| `AutoLoadOlderProperty` | `bool` | `TsgcAvaloniaCustomActivityView` |
| `CompactProperty` | `bool` | `TsgcAvaloniaCustomActivityView` |
| `DayFormatProperty` | `string` | `TsgcAvaloniaCustomActivityView` |
| `EmptyTextProperty` | `string` | `TsgcAvaloniaCustomActivityView` |
| `FilterActorIdProperty` | `string` | `TsgcAvaloniaCustomActivityView` |
| `FilterObjectTypeProperty` | `string` | `TsgcAvaloniaCustomActivityView` |
| `FilterTextProperty` | `string` | `TsgcAvaloniaCustomActivityView` |
| `FilterVerbsProperty` | `string` | `TsgcAvaloniaCustomActivityView` |
| `GroupByDayProperty` | `bool` | `TsgcAvaloniaCustomActivityView` |
| `RelativeDaysProperty` | `int` | `TsgcAvaloniaCustomActivityView` |
| `ShowHintProperty` | `bool` | `TsgcAvaloniaCustomActivityView` |
| `ShowNewItemsHintProperty` | `bool` | `TsgcAvaloniaCustomActivityView` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaCustomActivityView` |
| `TimeFormatProperty` | `string` | `TsgcAvaloniaCustomActivityView` |
| `TimeStyleProperty` | `TsgcDashboardActivityTimeStyle` | `TsgcAvaloniaCustomActivityView` |
| `TitleProperty` | `string` | `TsgcAvaloniaCustomActivityView` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool AnnounceNew { get; set; }` | `bool` | A screen reader reads a new item aloud, politely and at most once every 2 seconds. Default False. |
| `bool AutoLoadOlder { get; set; }` | `bool` | Calls Model.RequestOlder when the "load older" row comes within one view height of the visible area. Default True. |
| `bool Compact { get; set; }` | `bool` | Smaller lines. Default False. |
| `string DayFormat { get; set; }` | `string` | The format of a day header. Empty is the long date format. |
| `string EmptyText { get; set; }` | `string` | The text of an empty list. Empty uses the localized "No activity yet", or "No activity matches the filter" when a filter hides every item. |
| `string FilterActorId { get; set; }` | `string` | Only the items of this actor. Empty shows every actor. |
| `string FilterObjectType { get; set; }` | `string` | Only the items with this ObjectType. |
| `string FilterText { get; set; }` | `string` | A substring, without case, of the actor name, the verb caption, the object name, the details, the source, the outcome or a changed value. |
| `string FilterVerbs { get; set; }` | `string` | Comma separated verb keys, without case. Empty shows every verb. |
| `uint FrameCount { get; }` | `uint` | |
| `bool GroupByDay { get; set; }` | `bool` | A header line per local day (Today, Yesterday, then the date). Default True. |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` | The icons of IconIndex of an item or of its verb. Without an icon a dot in the verb colour is painted. |
| `int MaxFPS { get; set; }` | `int` | |
| `TsgcDashboardActivityModel Model { get; set; }` | `TsgcDashboardActivityModel` | The items shown. Several views share one model. |
| `TsgcDashboardActivityItemEvent OnActorClick { get; set; }` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | TsgcDashboardActivityItemEvent. A click on the avatar or name of the actor, or on the object name. |
| `TsgcDashboardActivityFilterEvent OnFilterItem { get; set; }` | [TsgcDashboardActivityFilterEvent](../types/TsgcDashboardActivityFilterEvent.md) | TsgcDashboardActivityFilterEvent(Sender, aItem, var aAccept). Runs after the filter properties for every item they accept; set aAccept to False to hide it. |
| `TsgcDashboardActivityItemEvent OnItemClick { get; set; }` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | TsgcDashboardActivityItemEvent(Sender, aItem). A click on an item, or Enter on the selected item. |
| `TsgcDashboardActivityItemEvent OnItemDblClick { get; set; }` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | TsgcDashboardActivityItemEvent(Sender, aItem). A click on an item, or Enter on the selected item. |
| `TsgcDashboardActivityItemEvent OnObjectClick { get; set; }` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | TsgcDashboardActivityItemEvent. A click on the avatar or name of the actor, or on the object name. |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | TNotifyEvent. The selected item changed. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `int RelativeDays { get; set; }` | `int` | Items older than this many days show the absolute time. 0 is always relative. Default 7. |
| `TsgcDashboardActivity SelectedItem { get; set; }` | [TsgcDashboardActivity](../types/TsgcDashboardActivity.md) | Public. The selected item, nil when none. |
| `bool ShowHint { get; set; }` | `bool` | |
| `bool ShowNewItemsHint { get; set; }` | `bool` | While the user is scrolled down, live items show an "N new items" pill that scrolls to the newest. Default True. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault by default, the application theme. |
| `string TimeFormat { get; set; }` | `string` | The format of an absolute time. Empty is the short time format inside a day group, and the short date and time without day groups. |
| `TsgcDashboardActivityTimeStyle TimeStyle { get; set; }` | [TsgcDashboardActivityTimeStyle](../types/TsgcDashboardActivityTimeStyle.md) | dtsRelative (default, "5 minutes ago"), dtsAbsolute or dtsBoth. |
| `string Title { get; set; }` | `string` | The accessible name of the list and the print title. |
| `TsgcDashboardActivityViewCore View { get; }` | [TsgcDashboardActivityViewCore](../types/TsgcDashboardActivityViewCore.md) | Public, read only. The view core: line index, scrolling, painting, hit test and ItemText(aItem). |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void CollapseAll()` | `void` | Shows or hides the changed fields of the rows of an audit trail. |
| `void ContentChanged()` | `void` | |
| `void CopyToClipboard()` | `void` | Copies the accessible text of the selected item, as Ctrl+C does. |
| `void ExpandAll()` | `void` | Shows or hides the changed fields of the rows of an audit trail. |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool HitTest(Point point)` | `bool` | |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Refresh()` | `void` | Rebuilds the line index and the scroll bar and repaints. |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `void ScrollToItem(TsgcDashboardActivity aItem)` | `void` | The least scroll that shows the whole item. |
| `void ScrollToNewest()` | `void` | Scrolls to the top, where the newest item is. |

