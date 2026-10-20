# TsgcAvaloniaScheduler

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner.Avalonia
host: Avalonia
delphi: TsgcVCLScheduler, TsgcFMXScheduler (unit sgcPlanner_Scheduler_VCL)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaScheduler x:Name="AvaloniaScheduler1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `DependenciesSourceProperty` | `IEnumerable` | `TsgcPlannerAvaloniaView` |
| `ItemsSourceProperty` | `IEnumerable` | `TsgcPlannerAvaloniaView` |
| `ItemsWriteBackProperty` | `bool` | `TsgcPlannerAvaloniaView` |
| `ResourcesSourceProperty` | `IEnumerable` | `TsgcPlannerAvaloniaView` |
| `SelectedItemProperty` | `object` | `TsgcPlannerAvaloniaView` |

## Properties

| Property | Type |
| --- | --- |
| `TsgcUIAIProvider AIProvider { get; set; }` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) |
| `bool ClockRunning { get; }` | `bool` |
| `TsgcPlannerViewColors Colors { get; set; }` | [TsgcPlannerViewColors](../types/TsgcPlannerViewColors.md) |
| `TsgcPlannerCursor CursorKind { get; }` | [TsgcPlannerCursor](../types/TsgcPlannerCursor.md) |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` |
| `DateTime Date { get; set; }` | `DateTime` |
| `IEnumerable DependenciesSource { get; set; }` | `IEnumerable` |
| `TsgcPlannerSourceDependencyFields DependencyFields { get; set; }` | [TsgcPlannerSourceDependencyFields](../types/TsgcPlannerSourceDependencyFields.md) |
| `TsgcPlannerDragOptions DragOptions { get; set; }` | [TsgcPlannerDragOptions](../types/TsgcPlannerDragOptions.md) |
| `TextBox Editor { get; }` | `TextBox` |
| `uint FrameCount { get; }` | `uint` |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` |
| `bool InplaceEdit { get; set; }` | `bool` |
| `TsgcPlannerSourceItemFields ItemFields { get; set; }` | [TsgcPlannerSourceItemFields](../types/TsgcPlannerSourceItemFields.md) |
| `TsgcPlannerSource_Items ItemsBinding { get; }` | [TsgcPlannerSource_Items](../types/TsgcPlannerSource_Items.md) |
| `IEnumerable ItemsSource { get; set; }` | `IEnumerable` |
| `bool ItemsWriteBack { get; set; }` | `bool` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcPlannerAfterDrawItemEvent OnAfterDrawItem { get; set; }` | [TsgcPlannerAfterDrawItemEvent](../types/TsgcPlannerAfterDrawItemEvent.md) |
| `TsgcPlannerItemBeginEditEvent OnBeginEdit { get; set; }` | [TsgcPlannerItemBeginEditEvent](../types/TsgcPlannerItemBeginEditEvent.md) |
| `TsgcUINotifyEvent OnDateChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcPlannerDrawItemEvent OnDrawItem { get; set; }` | [TsgcPlannerDrawItemEvent](../types/TsgcPlannerDrawItemEvent.md) |
| `TsgcPlannerItemEndEditEvent OnEndEdit { get; set; }` | [TsgcPlannerItemEndEditEvent](../types/TsgcPlannerItemEndEditEvent.md) |
| `TsgcPlannerItemEvent OnItemClick { get; set; }` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) |
| `TsgcPlannerSchedulerItemCreateEvent OnItemCreate { get; set; }` | [TsgcPlannerSchedulerItemCreateEvent](../types/TsgcPlannerSchedulerItemCreateEvent.md) |
| `TsgcPlannerItemEvent OnItemDblClick { get; set; }` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) |
| `TsgcPlannerItemAcceptEvent OnItemDelete { get; set; }` | [TsgcPlannerItemAcceptEvent](../types/TsgcPlannerItemAcceptEvent.md) |
| `TsgcPlannerRecurrenceEditEvent OnRecurrenceDelete { get; set; }` | [TsgcPlannerRecurrenceEditEvent](../types/TsgcPlannerRecurrenceEditEvent.md) |
| `TsgcPlannerRecurrenceEditEvent OnRecurrenceEdit { get; set; }` | [TsgcPlannerRecurrenceEditEvent](../types/TsgcPlannerRecurrenceEditEvent.md) |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnViewChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcPlannerSchedulerOptions Options { get; set; }` | [TsgcPlannerSchedulerOptions](../types/TsgcPlannerSchedulerOptions.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `TsgcPlannerSourceResourceFields ResourceFields { get; set; }` | [TsgcPlannerSourceResourceFields](../types/TsgcPlannerSourceResourceFields.md) |
| `IEnumerable ResourcesSource { get; set; }` | `IEnumerable` |
| `TsgcPlannerSchedulerView SchedulerView { get; }` | [TsgcPlannerSchedulerView](../types/TsgcPlannerSchedulerView.md) |
| `object SelectedItem { get; set; }` | `object` |
| `bool SmartPasteBusy { get; }` | `bool` |
| `bool SmartPasteCanUndo { get; }` | `bool` |
| `string SmartPasteLastError { get; }` | `string` |
| `bool SmartPasteShortcut { get; set; }` | `bool` |
| `bool SyncSelection { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcPlannerTimeScale TimeScale { get; set; }` | [TsgcPlannerTimeScale](../types/TsgcPlannerTimeScale.md) |
| `TsgcPlannerSchedulerViewKind View { get; set; }` | [TsgcPlannerSchedulerViewKind](../types/TsgcPlannerSchedulerViewKind.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnSmartPaste` | [TsgcPlannerSmartPasteEvent](../types/TsgcPlannerSmartPasteEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) |
| `void Dispose()` | `void` |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `void GoToday()` | `void` |
| `bool HitTest(Point point)` | `bool` |
| `TsgcPlannerItem ItemAt(double aX, double aY)` | [TsgcPlannerItem](../types/TsgcPlannerItem.md) |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void Next()` | `void` |
| `void OverlayChanged()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `void Prior()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `bool ScrollToItem(string aId)` | `bool` |
| `void ScrollToTime(DateTime aTime)` | `void` |
| `bool ShowPrintPreview()` | `bool` |
| `bool SmartPaste(string aText, TsgcPlannerSmartPasteTarget aTarget)` | `bool` |
| `Task<bool> SmartPasteAsync(string aText, TsgcPlannerSmartPasteTarget aTarget, CancellationToken aToken)` | `Task<bool>` |
| `void SmartPasteUndo()` | `void` |
| `void UpdateScrollBars()` | `void` |
| `void VisibleRange(out DateTime aStart, out DateTime aFinish)` | `void` |

