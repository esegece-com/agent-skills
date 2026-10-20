# TsgcAvaloniaGantt

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner.Avalonia
host: Avalonia
delphi: TsgcVCLGantt, TsgcFMXGantt (unit sgcPlanner_Gantt_VCL)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaGantt x:Name="AvaloniaGantt1" />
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
| `bool AutoSchedule { get; set; }` | `bool` |
| `TsgcPlannerBarColorMode BarColorMode { get; set; }` | [TsgcPlannerBarColorMode](../types/TsgcPlannerBarColorMode.md) |
| `bool ClockRunning { get; }` | `bool` |
| `TsgcPlannerViewColors Colors { get; set; }` | [TsgcPlannerViewColors](../types/TsgcPlannerViewColors.md) |
| `TsgcPlannerGanttColumns Columns { get; set; }` | [TsgcPlannerGanttColumns](../types/TsgcPlannerGanttColumns.md) |
| `TsgcPlannerCursor CursorKind { get; }` | [TsgcPlannerCursor](../types/TsgcPlannerCursor.md) |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` |
| `IEnumerable DependenciesSource { get; set; }` | `IEnumerable` |
| `TsgcPlannerSourceDependencyFields DependencyFields { get; set; }` | [TsgcPlannerSourceDependencyFields](../types/TsgcPlannerSourceDependencyFields.md) |
| `TsgcPlannerDragOptions DragOptions { get; set; }` | [TsgcPlannerDragOptions](../types/TsgcPlannerDragOptions.md) |
| `TsgcPlannerDurationUnit DurationUnit { get; set; }` | [TsgcPlannerDurationUnit](../types/TsgcPlannerDurationUnit.md) |
| `TextBox Editor { get; }` | `TextBox` |
| `uint FrameCount { get; }` | `uint` |
| `TsgcPlannerGanttView GanttView { get; }` | [TsgcPlannerGanttView](../types/TsgcPlannerGanttView.md) |
| `int HistogramHeight { get; set; }` | `int` |
| `string HistogramResourceId { get; set; }` | `string` |
| `bool InplaceEdit { get; set; }` | `bool` |
| `TsgcPlannerSourceItemFields ItemFields { get; set; }` | [TsgcPlannerSourceItemFields](../types/TsgcPlannerSourceItemFields.md) |
| `TsgcPlannerSource_Items ItemsBinding { get; }` | [TsgcPlannerSource_Items](../types/TsgcPlannerSource_Items.md) |
| `IEnumerable ItemsSource { get; set; }` | `IEnumerable` |
| `bool ItemsWriteBack { get; set; }` | `bool` |
| `int MaxFPS { get; set; }` | `int` |
| `bool MirrorTimeline { get; set; }` | `bool` |
| `TsgcPlannerItemBeginEditEvent OnBeginEdit { get; set; }` | [TsgcPlannerItemBeginEditEvent](../types/TsgcPlannerItemBeginEditEvent.md) |
| `TsgcPlannerItemEndEditEvent OnEndEdit { get; set; }` | [TsgcPlannerItemEndEditEvent](../types/TsgcPlannerItemEndEditEvent.md) |
| `TsgcPlannerGanttExpandEvent OnExpandChange { get; set; }` | [TsgcPlannerGanttExpandEvent](../types/TsgcPlannerGanttExpandEvent.md) |
| `TsgcPlannerItemEvent OnItemClick { get; set; }` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) |
| `TsgcPlannerItemEvent OnItemDblClick { get; set; }` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) |
| `TsgcPlannerItemAcceptEvent OnItemDelete { get; set; }` | [TsgcPlannerItemAcceptEvent](../types/TsgcPlannerItemAcceptEvent.md) |
| `TsgcPlannerGanttLinkCreatingEvent OnLinkCreating { get; set; }` | [TsgcPlannerGanttLinkCreatingEvent](../types/TsgcPlannerGanttLinkCreatingEvent.md) |
| `TsgcPlannerGanttScheduleErrorEvent OnScheduleError { get; set; }` | [TsgcPlannerGanttScheduleErrorEvent](../types/TsgcPlannerGanttScheduleErrorEvent.md) |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `TsgcPlannerSourceResourceFields ResourceFields { get; set; }` | [TsgcPlannerSourceResourceFields](../types/TsgcPlannerSourceResourceFields.md) |
| `IEnumerable ResourcesSource { get; set; }` | `IEnumerable` |
| `int RowHeight { get; set; }` | `int` |
| `object SelectedItem { get; set; }` | `object` |
| `bool ShowBaseline { get; set; }` | `bool` |
| `bool ShowCriticalPath { get; set; }` | `bool` |
| `bool ShowDependencies { get; set; }` | `bool` |
| `bool ShowHistogram { get; set; }` | `bool` |
| `bool ShowProgress { get; set; }` | `bool` |
| `bool ShowToday { get; set; }` | `bool` |
| `bool SmartPasteBusy { get; }` | `bool` |
| `bool SmartPasteCanUndo { get; }` | `bool` |
| `string SmartPasteLastError { get; }` | `string` |
| `bool SmartPasteShortcut { get; set; }` | `bool` |
| `bool SyncSelection { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcPlannerTimeScale TimeScale { get; set; }` | [TsgcPlannerTimeScale](../types/TsgcPlannerTimeScale.md) |
| `int TreeWidth { get; set; }` | `int` |
| `TsgcPlannerView View { get; }` | [TsgcPlannerView](../types/TsgcPlannerView.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnSmartPaste` | [TsgcPlannerSmartPasteEvent](../types/TsgcPlannerSmartPasteEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `bool Collapse(string aId)` | `bool` |
| `void CollapseAll()` | `void` |
| `void ContentChanged()` | `void` |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) |
| `void Dispose()` | `void` |
| `bool Expand(string aId)` | `bool` |
| `void ExpandAll()` | `void` |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool HitTest(Point point)` | `bool` |
| `TsgcPlannerItem ItemAt(double aX, double aY)` | [TsgcPlannerItem](../types/TsgcPlannerItem.md) |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `bool Schedule()` | `bool` |
| `bool ScrollToItem(string aId)` | `bool` |
| `void ScrollToTime(DateTime aTime)` | `void` |
| `void SetBaseline()` | `void` |
| `bool ShowPrintPreview()` | `bool` |
| `bool SmartPaste(string aText, TsgcPlannerSmartPasteTarget aTarget)` | `bool` |
| `Task<bool> SmartPasteAsync(string aText, TsgcPlannerSmartPasteTarget aTarget, CancellationToken aToken)` | `Task<bool>` |
| `void SmartPasteUndo()` | `void` |
| `void UpdateScrollBars()` | `void` |
| `bool ZoomIn()` | `bool` |
| `bool ZoomOut()` | `bool` |
| `bool ZoomToFit()` | `bool` |

