# TsgcAvaloniaCustomActivityView

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Avalonia
host: Avalonia

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaCustomActivityView x:Name="AvaloniaCustomActivityView1" />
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
| `IList<IImage> Images { get; set; }` | `IList<IImage>` |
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
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Refresh()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void ScrollToItem(TsgcDashboardActivity aItem)` | `void` |
| `void ScrollToNewest()` | `void` |

