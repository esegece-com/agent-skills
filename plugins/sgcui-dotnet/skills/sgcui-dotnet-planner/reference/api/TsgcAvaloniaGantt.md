# TsgcAvaloniaGantt

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner.Avalonia
host: Avalonia
delphi: TsgcVCLGantt, TsgcFMXGantt (unit sgcPlanner_Gantt_VCL)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlanner_Gantt_VCL

**TsgcVCLGantt** is the VCL Gantt chart, Windows only. It shows the items of a TsgcPlannerData as a tree of tasks with WBS numbers and columns, and a bar chart on a two tier time scale: bars with their progress, diamonds for milestones, brackets for summaries, non working time shaded and a line at today. The user moves a bar, which keeps its working duration, resizes it, drags its progress, drags from the end of a bar to another bar to create a link, and opens and closes the summaries. A move sets a start no earlier than constraint unless the task is Manual, and the summaries follow their children. In the Registered edition the links are drawn as arrows, and the Gantt can schedule the project, show the critical path and compare the plan with a baseline. Ctrl and the mouse wheel zoom the time scale. It inherits from TsgcUIVCLControl and publishes Align, Anchors, Constraints, DragCursor, Enabled, PopupMenu, ShowHint, ParentShowHint, TabOrder, TabStop and Visible.

### Resource histogram

ShowHistogram adds a pane under the chart with the load of the resources per minor tick of the time scale: the load of HistogramResourceId, or of every resource stacked when it is empty. A load above 100% is painted in the critical colour, so overallocated periods stand out. HistogramHeight sets the height of the pane. See Resource Histogram.

### In place editing

With InplaceEdit set to True, F2 on the selected item, or an item just created by a drag, opens an editor over its title. OnBeginEdit can refuse the edit and OnEndEdit can change or reject the new title. See In Place Editing.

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

| Property | Type | Description |
| --- | --- | --- |
| `TsgcUIAIProvider AIProvider { get; set; }` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) | |
| `bool AutoSchedule { get; set; }` | `bool` | Schedules the project again after every edit made in the chart. Default False. Registered edition. |
| `TsgcPlannerBarColorMode BarColorMode { get; set; }` | [TsgcPlannerBarColorMode](../types/TsgcPlannerBarColorMode.md) | pbcItem (default) colours a bar like the item, pbcStatus by its status and pbcResource by its first resource. |
| `bool ClockRunning { get; }` | `bool` | |
| `TsgcPlannerViewColors Colors { get; set; }` | [TsgcPlannerViewColors](../types/TsgcPlannerViewColors.md) | Overrides of the theme colours: Background, Surface, Border, Grid, HeaderBackground, HeaderText, Text, TextMuted, Accent, Selection, NonWorking, NowLine, Critical and Ghost. 0 (default) keeps the colour of the theme. |
| `TsgcPlannerGanttColumns Columns { get; set; }` | [TsgcPlannerGanttColumns](../types/TsgcPlannerGanttColumns.md) | The columns of the task tree. Each one has a Field (pgcId, pgcWBS, pgcTitle, pgcStart, pgcFinish, pgcDuration, pgcProgress, pgcStatus, pgcResources), a Caption (empty uses the default caption), Width, Visible and Alignment. The default columns are ID, task name, start, finish, duration and progress. AddColumn(aField, aWidth = 100, aAlignment = taLeftJustify) and SetDefaults. |
| `TsgcPlannerCursor CursorKind { get; }` | [TsgcPlannerCursor](../types/TsgcPlannerCursor.md) | |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` | The data the control shows. Several controls can share one data object. When it is nil the control uses an internal data object of its own. |
| `IEnumerable DependenciesSource { get; set; }` | `IEnumerable` | |
| `TsgcPlannerSourceDependencyFields DependencyFields { get; set; }` | [TsgcPlannerSourceDependencyFields](../types/TsgcPlannerSourceDependencyFields.md) | |
| `TsgcPlannerDragOptions DragOptions { get; set; }` | [TsgcPlannerDragOptions](../types/TsgcPlannerDragOptions.md) | The drags the user may do: pdoCreate, pdoMove, pdoResize, pdoProgress, pdoLink and pdoReorder. Default all of them. |
| `TsgcPlannerDurationUnit DurationUnit { get; set; }` | [TsgcPlannerDurationUnit](../types/TsgcPlannerDurationUnit.md) | The unit of the duration column: pduMinutes, pduHours, pduDays (default) or pduWeeks, counted in working time. The decimal separator is the one of the Planner locale. |
| `TextBox Editor { get; }` | `TextBox` | |
| `uint FrameCount { get; }` | `uint` | |
| `TsgcPlannerGanttView GanttView { get; }` | [TsgcPlannerGanttView](../types/TsgcPlannerGanttView.md) | Public, read only. The view model, with the rows, the bar geometry and the links. |
| `int HistogramHeight { get; set; }` | `int` | The height of the histogram pane. Default 120. |
| `string HistogramResourceId { get; set; }` | `string` | The resource whose load the histogram shows per minor tick. Empty (default) stacks the load of every resource. The load over 100% is painted in the critical colour. |
| `bool InplaceEdit { get; set; }` | `bool` | F2 on the selected item, or an item just created by a drag, opens an editor over the title of the item. Enter accepts and Esc cancels. Default False. See In Place Editing. |
| `TsgcPlannerSourceItemFields ItemFields { get; set; }` | [TsgcPlannerSourceItemFields](../types/TsgcPlannerSourceItemFields.md) | |
| `TsgcPlannerSource_Items ItemsBinding { get; }` | [TsgcPlannerSource_Items](../types/TsgcPlannerSource_Items.md) | |
| `IEnumerable ItemsSource { get; set; }` | `IEnumerable` | |
| `bool ItemsWriteBack { get; set; }` | `bool` | |
| `int MaxFPS { get; set; }` | `int` | The highest number of frames per second the control draws. |
| `bool MirrorTimeline { get; set; }` | `bool` | |
| `TsgcPlannerItemBeginEditEvent OnBeginEdit { get; set; }` | [TsgcPlannerItemBeginEditEvent](../types/TsgcPlannerItemBeginEditEvent.md) | The in place editor is about to open on aItem. Set var aAllow to False to refuse the edit. |
| `TsgcPlannerItemEndEditEvent OnEndEdit { get; set; }` | [TsgcPlannerItemEndEditEvent](../types/TsgcPlannerItemEndEditEvent.md) | The in place edit of aItem was accepted: var aText is the new title and can be changed, set var aAccept to False to keep the old title. |
| `TsgcPlannerGanttExpandEvent OnExpandChange { get; set; }` | [TsgcPlannerGanttExpandEvent](../types/TsgcPlannerGanttExpandEvent.md) | A summary was opened or closed: aItem and aExpanded. ExpandAll and CollapseAll raise it once, with aItem nil. |
| `TsgcPlannerItemEvent OnItemClick { get; set; }` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) | A click or a double click on an item: aItem. |
| `TsgcPlannerItemEvent OnItemDblClick { get; set; }` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) | A click or a double click on an item: aItem. |
| `TsgcPlannerItemAcceptEvent OnItemDelete { get; set; }` | [TsgcPlannerItemAcceptEvent](../types/TsgcPlannerItemAcceptEvent.md) | The Delete key on the selected item: aItem and var aAccept. Set aAccept to False to keep the item. A deleted item takes its links with it, and its children move to its parent. |
| `TsgcPlannerGanttLinkCreatingEvent OnLinkCreating { get; set; }` | [TsgcPlannerGanttLinkCreatingEvent](../types/TsgcPlannerGanttLinkCreatingEvent.md) | A drag from the end of a bar to another bar: aFrom, aTo, var aKind (from the ends picked) and var aAccept. Links to the item itself, to an ancestor or a descendant and duplicates are refused before the event. Registered edition. |
| `TsgcPlannerGanttScheduleErrorEvent OnScheduleError { get; set; }` | [TsgcPlannerGanttScheduleErrorEvent](../types/TsgcPlannerGanttScheduleErrorEvent.md) | The engine found a cycle: aError and aCycleIds, the Ids of the items in the cycle. Their dates are kept. |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The selected item changed, in this control or, with SyncSelection, in another view of the same data. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `bool ReadOnly { get; set; }` | `bool` | Turns off every drag and the Delete key. Default False. |
| `TsgcPlannerSourceResourceFields ResourceFields { get; set; }` | [TsgcPlannerSourceResourceFields](../types/TsgcPlannerSourceResourceFields.md) | |
| `IEnumerable ResourcesSource { get; set; }` | `IEnumerable` | |
| `int RowHeight { get; set; }` | `int` | The height of a row in DIPs. Default 28. |
| `object SelectedItem { get; set; }` | `object` | |
| `bool ShowBaseline { get; set; }` | `bool` | Draw the critical tasks and links in the critical colour, and the baseline under each bar. Default False. Registered edition. |
| `bool ShowCriticalPath { get; set; }` | `bool` | Draw the critical tasks and links in the critical colour, and the baseline under each bar. Default False. Registered edition. |
| `bool ShowDependencies { get; set; }` | `bool` | Draws the links as elbow arrows. Default True. Registered edition. |
| `bool ShowHistogram { get; set; }` | `bool` | Shows the resource histogram pane under the chart. Default False. See Resource Histogram. |
| `bool ShowProgress { get; set; }` | `bool` | Draw the progress inside the bars and a line at today. Default True. |
| `bool ShowToday { get; set; }` | `bool` | Draw the progress inside the bars and a line at today. Default True. |
| `bool SmartPasteBusy { get; }` | `bool` | |
| `bool SmartPasteCanUndo { get; }` | `bool` | |
| `string SmartPasteLastError { get; }` | `string` | |
| `bool SmartPasteShortcut { get; set; }` | `bool` | |
| `bool SyncSelection { get; set; }` | `bool` | Shares the selection with the other views of the same data, through SelectedId of the data. Default True. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark or utCustom. utCustom starts from the light colours. |
| `TsgcPlannerTimeScale TimeScale { get; set; }` | [TsgcPlannerTimeScale](../types/TsgcPlannerTimeScale.md) | The time axis: Zoom (pz5Minutes, pz15Minutes, pzHours, pzDays default, pzWeeks, pzMonths, pzQuarters, pzYears), TickWidth (0 uses the default of the zoom), Origin, Snap (psNone, psTick default, ps5Min, ps15Min, psHour, psDay), ShowNonWorking (True), MajorFormat and MinorFormat (the labels of the major and minor tiers of the header), TopFormat (the labels of the top tier) and TierCount (2, the default, shows the major and minor tiers, 3 adds the top tier above them). An empty format uses the default of the zoom. See Time Scale and Zoom. |
| `int TreeWidth { get; set; }` | `int` | The width of the task tree in DIPs. Default 550. The user drags the splitter to change it. |
| `TsgcPlannerView View { get; }` | [TsgcPlannerView](../types/TsgcPlannerView.md) | Public, read only. The view model the control hosts. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnSmartPaste` | [TsgcPlannerSmartPasteEvent](../types/TsgcPlannerSmartPasteEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `bool Collapse(string aId)` | `bool` | Opens or closes a summary item. |
| `void CollapseAll()` | `void` | Opens or closes every summary item. |
| `void ContentChanged()` | `void` | |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) | Returns a new page source (TsgcPlannerPrintSource) with the current content of the Gantt chart, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `void Dispose()` | `void` | |
| `bool Expand(string aId)` | `bool` | Opens or closes a summary item. |
| `void ExpandAll()` | `void` | Opens or closes every summary item. |
| `void ExportToPDF(string aFileName)` | `void` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `void ExportToPDF(Stream aStream)` | `void` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool HitTest(Point point)` | `bool` | |
| `TsgcPlannerItem ItemAt(double aX, double aY)` | [TsgcPlannerItem](../types/TsgcPlannerItem.md) | The item under a point of the control, nil when there is none. |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Print(bool aShowDialog)` | `void` | Prints the Gantt chart. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing. |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `void SaveToPNG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `void SaveToPNG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `bool Schedule()` | `bool` | Runs the scheduling engine on the data: tasks after their predecessors, from ProjectStart, on the working calendar, with the slack and the critical path. A cycle in the links raises OnScheduleError, and the tasks of the cycle keep their dates. In Community it raises EsgcPlannerError. |
| `bool ScrollToItem(string aId)` | `bool` | Scrolls until the item is visible. False when the item is not shown. |
| `void ScrollToTime(DateTime aTime)` | `void` | Scrolls the chart so that aTime is at its left edge. |
| `void SetBaseline()` | `void` | Copies Start and Finish of every task to BaselineStart and BaselineFinish. In Community it raises EsgcPlannerError. |
| `bool ShowPrintPreview()` | `bool` | Shows the modal print preview of the Gantt chart and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview. |
| `bool SmartPaste(string aText, TsgcPlannerSmartPasteTarget aTarget)` | `bool` | |
| `Task<bool> SmartPasteAsync(string aText, TsgcPlannerSmartPasteTarget aTarget, CancellationToken aToken)` | `Task<bool>` | |
| `void SmartPasteUndo()` | `void` | |
| `void UpdateScrollBars()` | `void` | |
| `bool ZoomIn()` | `bool` | One zoom level finer or coarser, around the centre of the chart. False at the last level. |
| `bool ZoomOut()` | `bool` | One zoom level finer or coarser, around the centre of the chart. False at the last level. |
| `bool ZoomToFit()` | `bool` | Picks the finest zoom level that shows every row and scrolls to the first start. False without rows. |

