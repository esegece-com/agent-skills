# TsgcWpfCustomActivityView

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Wpf
host: Wpf

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfCustomActivityView x:Name="WpfCustomActivityView1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AnnounceNewProperty` | `bool` | `TsgcWpfCustomActivityView` |
| `AutoLoadOlderProperty` | `bool` | `TsgcWpfCustomActivityView` |
| `CompactProperty` | `bool` | `TsgcWpfCustomActivityView` |
| `DayFormatProperty` | `string` | `TsgcWpfCustomActivityView` |
| `EmptyTextProperty` | `string` | `TsgcWpfCustomActivityView` |
| `FilterActorIdProperty` | `string` | `TsgcWpfCustomActivityView` |
| `FilterObjectTypeProperty` | `string` | `TsgcWpfCustomActivityView` |
| `FilterTextProperty` | `string` | `TsgcWpfCustomActivityView` |
| `FilterVerbsProperty` | `string` | `TsgcWpfCustomActivityView` |
| `GroupByDayProperty` | `bool` | `TsgcWpfCustomActivityView` |
| `RelativeDaysProperty` | `int` | `TsgcWpfCustomActivityView` |
| `ShowHintProperty` | `bool` | `TsgcWpfCustomActivityView` |
| `ShowNewItemsHintProperty` | `bool` | `TsgcWpfCustomActivityView` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcWpfCustomActivityView` |
| `TimeFormatProperty` | `string` | `TsgcWpfCustomActivityView` |
| `TimeStyleProperty` | `TsgcDashboardActivityTimeStyle` | `TsgcWpfCustomActivityView` |
| `TitleProperty` | `string` | `TsgcWpfCustomActivityView` |

## Properties

| Property | Type |
| --- | --- |
| `bool AnnounceNew { get; set; }` | `bool` |
| `bool AutoLoadOlder { get; set; }` | `bool` |
| `bool Compact { get; set; }` | `bool` |
| `string DayFormat { get; set; }` | `string` |
| `string EmptyText { get; set; }` | `string` |
| `string FilterActorId { get; set; }` | `string` |
| `string FilterObjectType { get; set; }` | `string` |
| `string FilterText { get; set; }` | `string` |
| `string FilterVerbs { get; set; }` | `string` |
| `uint FrameCount { get; }` | `uint` |
| `bool GroupByDay { get; set; }` | `bool` |
| `IList<ImageSource> Images { get; set; }` | `IList<ImageSource>` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcDashboardActivityModel Model { get; set; }` | `TsgcDashboardActivityModel` |
| `TsgcDashboardActivityItemEvent OnActorClick { get; set; }` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) |
| `TsgcDashboardActivityFilterEvent OnFilterItem { get; set; }` | [TsgcDashboardActivityFilterEvent](../types/TsgcDashboardActivityFilterEvent.md) |
| `TsgcDashboardActivityItemEvent OnItemClick { get; set; }` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) |
| `TsgcDashboardActivityItemEvent OnItemDblClick { get; set; }` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) |
| `TsgcDashboardActivityItemEvent OnObjectClick { get; set; }` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `int RelativeDays { get; set; }` | `int` |
| `TsgcDashboardActivity SelectedItem { get; set; }` | [TsgcDashboardActivity](../types/TsgcDashboardActivity.md) |
| `bool ShowHint { get; set; }` | `bool` |
| `bool ShowNewItemsHint { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `string TimeFormat { get; set; }` | `string` |
| `TsgcDashboardActivityTimeStyle TimeStyle { get; set; }` | [TsgcDashboardActivityTimeStyle](../types/TsgcDashboardActivityTimeStyle.md) |
| `string Title { get; set; }` | `string` |
| `TsgcDashboardActivityViewCore View { get; }` | [TsgcDashboardActivityViewCore](../types/TsgcDashboardActivityViewCore.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void CollapseAll()` | `void` |
| `void ContentChanged()` | `void` |
| `void CopyToClipboard()` | `void` |
| `void ExpandAll()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Refresh()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void ScrollToItem(TsgcDashboardActivity aItem)` | `void` |
| `void ScrollToNewest()` | `void` |

