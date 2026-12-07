# TsgcAvaloniaAuditTrail

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Avalonia
host: Avalonia
delphi: TsgcVCLAuditTrail, TsgcFMXAuditTrail (unit sgcDashboard_Activity_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboard_Activity_VCL. **Package:** sgcDashboard (runtime), on the **SGC Dashboard** palette page. .NET: TsgcWinFormsAuditTrail, TsgcWpfAuditTrail and TsgcAvaloniaAuditTrail.

The VCL audit trail, Windows only: the items of a TsgcDashboardActivityModel as table rows, newest first, under a sticky column header, striped, and each row expandable to list its changed fields with the old and the new value. It reads the same model as the activity feed, so one model can feed both.

The audit trail is in every edition of sgcDashboard, Community included.

The control descends from TsgcVCLCustomActivityView like the feed and has every member of TsgcVCLActivityFeed: Model, Title, Images, Compact, GroupByDay, TimeStyle, TimeFormat, DayFormat, RelativeDays, the four filters, AutoLoadOlder, ShowNewItemsHint, AnnounceNew, EmptyText (the localized default is "No audit entries"), Theme, View, SelectedItem, the methods and the click events. It adds the members below.

### Accessibility

Each row is a list item whose accessible text is the actor, the verb, the object and the time, followed by "1 changed field" or "N changed fields". Each change line reads "Field changed from old to new".

### .NET

The .NET classes are **TsgcWinFormsAuditTrail**, **TsgcWpfAuditTrail** and **TsgcAvaloniaAuditTrail**, in the esegece.sgcDashboard namespace. In .NET TsgcDashboardAuditColumns is a [Flags] enumeration. See .NET Classes.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaAuditTrail x:Name="AvaloniaAuditTrail1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AnnounceNewProperty` | `bool` | `TsgcAvaloniaCustomActivityView` |
| `AutoLoadOlderProperty` | `bool` | `TsgcAvaloniaCustomActivityView` |
| `ColumnsProperty` | `TsgcDashboardAuditColumns` | `TsgcAvaloniaAuditTrail` |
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
| `StripedProperty` | `bool` | `TsgcAvaloniaAuditTrail` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaCustomActivityView` |
| `TimeFormatProperty` | `string` | `TsgcAvaloniaCustomActivityView` |
| `TimeStyleProperty` | `TsgcDashboardActivityTimeStyle` | `TsgcAvaloniaCustomActivityView` |
| `TitleProperty` | `string` | `TsgcAvaloniaCustomActivityView` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool AnnounceNew { get; set; }` | `bool` | |
| `bool AutoLoadOlder { get; set; }` | `bool` | |
| `TsgcDashboardAuditColumns Columns { get; set; }` | [TsgcDashboardAuditColumns](../types/TsgcDashboardAuditColumns.md) | The columns shown, a set of dacTime, dacActor, dacVerb, dacObject, dacSource, dacOutcome and dacDetails. Default all of them. The localized headers are Time, User, Action, Object, Source, Result and Details. |
| `bool Compact { get; set; }` | `bool` | |
| `string DayFormat { get; set; }` | `string` | |
| `string EmptyText { get; set; }` | `string` | |
| `string FilterActorId { get; set; }` | `string` | |
| `string FilterObjectType { get; set; }` | `string` | |
| `string FilterText { get; set; }` | `string` | |
| `string FilterVerbs { get; set; }` | `string` | |
| `uint FrameCount { get; }` | `uint` | |
| `bool GroupByDay { get; set; }` | `bool` | |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` | |
| `int MaxFPS { get; set; }` | `int` | |
| `TsgcDashboardActivityModel Model { get; set; }` | `TsgcDashboardActivityModel` | |
| `TsgcDashboardActivityItemEvent OnActorClick { get; set; }` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | |
| `TsgcDashboardActivityItemEvent OnExpandChange { get; set; }` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | |
| `TsgcDashboardActivityFilterEvent OnFilterItem { get; set; }` | [TsgcDashboardActivityFilterEvent](../types/TsgcDashboardActivityFilterEvent.md) | |
| `TsgcDashboardActivityItemEvent OnItemClick { get; set; }` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | |
| `TsgcDashboardActivityItemEvent OnItemDblClick { get; set; }` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | |
| `TsgcDashboardActivityItemEvent OnObjectClick { get; set; }` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `int RelativeDays { get; set; }` | `int` | |
| `TsgcDashboardActivity SelectedItem { get; set; }` | [TsgcDashboardActivity](../types/TsgcDashboardActivity.md) | |
| `bool ShowHint { get; set; }` | `bool` | |
| `bool ShowNewItemsHint { get; set; }` | `bool` | |
| `bool Striped { get; set; }` | `bool` | Alternate rows get a tinted background. Default True. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | |
| `string TimeFormat { get; set; }` | `string` | |
| `TsgcDashboardActivityTimeStyle TimeStyle { get; set; }` | [TsgcDashboardActivityTimeStyle](../types/TsgcDashboardActivityTimeStyle.md) | |
| `string Title { get; set; }` | `string` | |
| `TsgcDashboardActivityViewCore View { get; }` | [TsgcDashboardActivityViewCore](../types/TsgcDashboardActivityViewCore.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void CollapseAll()` | `void` | |
| `void ContentChanged()` | `void` | |
| `void CopyToClipboard()` | `void` | |
| `void ExpandAll()` | `void` | |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool HitTest(Point point)` | `bool` | |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Refresh()` | `void` | |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `void ScrollToItem(TsgcDashboardActivity aItem)` | `void` | |
| `void ScrollToNewest()` | `void` | |

