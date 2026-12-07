# TsgcAvaloniaScheduler

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner.Avalonia
host: Avalonia
delphi: TsgcVCLScheduler, TsgcFMXScheduler (unit sgcPlanner_Scheduler_VCL)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlanner_Scheduler_VCL

**TsgcVCLScheduler** is the VCL Scheduler, Windows only. It shows the items of a TsgcPlannerData in a day, work week, week, month or agenda view, with an all-day band, a line at the current time, overlapping events side by side and, with Options.GroupByResource, one column per resource. In the Registered edition it also has the resource Timeline: one row per resource on a time scale. The user creates an event by dragging over free space, moves it and resizes it, and the drop snaps to SlotMinutes. A move to the column of another resource changes the resource. Ctrl and the mouse wheel change the slot height in the day views. It inherits from TsgcUIVCLControl and publishes Align, Anchors, Constraints, DragCursor, Enabled, PopupMenu, ShowHint, ParentShowHint, TabOrder, TabStop and Visible.

### Year view

View psvYear paints every day of the year of Date as twelve mini month grids, laid out in the number of columns that gives the largest day cells. The colour of each day cell grows with the number of occurrences on that day. Next and Prior move by one year, and a double click on a day opens it in the day view. The year view has no drag. See Year View.

### In place editing

With InplaceEdit set to True, F2 on the selected item, or an item just created by a drag, opens an editor over its title. OnBeginEdit can refuse the edit and OnEndEdit can change or reject the new title. See In Place Editing.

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

| Property | Type | Description |
| --- | --- | --- |
| `TsgcUIAIProvider AIProvider { get; set; }` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) | |
| `bool ClockRunning { get; }` | `bool` | |
| `TsgcPlannerViewColors Colors { get; set; }` | [TsgcPlannerViewColors](../types/TsgcPlannerViewColors.md) | Overrides of the theme colours: Background, Surface, Border, Grid, HeaderBackground, HeaderText, Text, TextMuted, Accent, Selection, NonWorking, NowLine, Critical and Ghost. 0 (default) keeps the colour of the theme. |
| `TsgcPlannerCursor CursorKind { get; }` | [TsgcPlannerCursor](../types/TsgcPlannerCursor.md) | |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` | The data the control shows. Several controls can share one data object. When it is nil the control uses an internal data object of its own. |
| `DateTime Date { get; set; }` | `DateTime` | The date the view shows. 0 (default) follows the clock. |
| `IEnumerable DependenciesSource { get; set; }` | `IEnumerable` | |
| `TsgcPlannerSourceDependencyFields DependencyFields { get; set; }` | [TsgcPlannerSourceDependencyFields](../types/TsgcPlannerSourceDependencyFields.md) | |
| `TsgcPlannerDragOptions DragOptions { get; set; }` | [TsgcPlannerDragOptions](../types/TsgcPlannerDragOptions.md) | The drags the user may do: pdoCreate, pdoMove, pdoResize, pdoProgress, pdoLink and pdoReorder. Default all of them. |
| `TextBox Editor { get; }` | `TextBox` | |
| `uint FrameCount { get; }` | `uint` | |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` | The TCustomImageList that holds the icons of the tiles, picked by the ImageIndex of an item or of its status. A TVirtualImageList (Delphi 10.3 or later) is drawn at the exact pixel size. See Tile appearance. |
| `bool InplaceEdit { get; set; }` | `bool` | F2 on the selected item, or an item just created by a drag, opens an editor over the title of the item. Enter accepts and Esc cancels. Default False. See In Place Editing. |
| `TsgcPlannerSourceItemFields ItemFields { get; set; }` | [TsgcPlannerSourceItemFields](../types/TsgcPlannerSourceItemFields.md) | |
| `TsgcPlannerSource_Items ItemsBinding { get; }` | [TsgcPlannerSource_Items](../types/TsgcPlannerSource_Items.md) | |
| `IEnumerable ItemsSource { get; set; }` | `IEnumerable` | |
| `bool ItemsWriteBack { get; set; }` | `bool` | |
| `int MaxFPS { get; set; }` | `int` | The highest number of frames per second the control draws. |
| `TsgcPlannerAfterDrawItemEvent OnAfterDrawItem { get; set; }` | [TsgcPlannerAfterDrawItemEvent](../types/TsgcPlannerAfterDrawItemEvent.md) | Runs after the tile is drawn, for overlays such as badges. The coordinates are canvas device pixels. See Tile appearance. |
| `TsgcPlannerItemBeginEditEvent OnBeginEdit { get; set; }` | [TsgcPlannerItemBeginEditEvent](../types/TsgcPlannerItemBeginEditEvent.md) | The in place editor is about to open on aItem. Set var aAllow to False to refuse the edit. |
| `TsgcUINotifyEvent OnDateChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | Date or View changed, also from a click on "+N more" in the month view, which opens that day. |
| `TsgcPlannerDrawItemEvent OnDrawItem { get; set; }` | [TsgcPlannerDrawItemEvent](../types/TsgcPlannerDrawItemEvent.md) | Runs before the default drawing of a tile. Set aDefaultDraw to False to draw the tile yourself. The coordinates are canvas device pixels. See Tile appearance. |
| `TsgcPlannerItemEndEditEvent OnEndEdit { get; set; }` | [TsgcPlannerItemEndEditEvent](../types/TsgcPlannerItemEndEditEvent.md) | The in place edit of aItem was accepted: var aText is the new title and can be changed, set var aAccept to False to keep the old title. |
| `TsgcPlannerItemEvent OnItemClick { get; set; }` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) | A click or a double click on an item: aItem. |
| `TsgcPlannerSchedulerItemCreateEvent OnItemCreate { get; set; }` | [TsgcPlannerSchedulerItemCreateEvent](../types/TsgcPlannerSchedulerItemCreateEvent.md) | A drag over free space: aStart, aFinish, aResourceId (the column when grouped by resource), var aTitle (default "New event") and var aAccept (default True). The new item is selected. |
| `TsgcPlannerItemEvent OnItemDblClick { get; set; }` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) | A click or a double click on an item: aItem. |
| `TsgcPlannerItemAcceptEvent OnItemDelete { get; set; }` | [TsgcPlannerItemAcceptEvent](../types/TsgcPlannerItemAcceptEvent.md) | The Delete key on the selected item: aItem and var aAccept. Set aAccept to False to keep the item. A deleted item takes its links with it, and its children move to its parent. |
| `TsgcPlannerRecurrenceEditEvent OnRecurrenceDelete { get; set; }` | [TsgcPlannerRecurrenceEditEvent](../types/TsgcPlannerRecurrenceEditEvent.md) | The Delete key on an occurrence of a recurring series, before anything is deleted. prsOccurrence (default) adds the occurrence to the exceptions of the series, prsSeries deletes the series after OnItemDelete, prsCancel deletes nothing. Registered edition. |
| `TsgcPlannerRecurrenceEditEvent OnRecurrenceEdit { get; set; }` | [TsgcPlannerRecurrenceEditEvent](../types/TsgcPlannerRecurrenceEditEvent.md) | A drop on an occurrence of a recurring series: aItem (the series), aOccurrence and var aScope. prsOccurrence (default) creates a modified occurrence, prsSeries shifts the whole series and prsCancel undoes the drop. Registered edition. |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The selected item changed, in this control or, with SyncSelection, in another view of the same data. |
| `TsgcUINotifyEvent OnViewChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | Date or View changed, also from a click on "+N more" in the month view, which opens that day. |
| `TsgcPlannerSchedulerOptions Options { get; set; }` | [TsgcPlannerSchedulerOptions](../types/TsgcPlannerSchedulerOptions.md) | DayStartHour and DayEndHour (defaults 0 and 24), SlotMinutes (30), SlotHeight (20 DIPs), ShowAllDayBand (True), ShowCurrentTime (True), GroupByResource (False), MonthMaxItems (0, as many as fit), AgendaDays (7), ResourceRowHeight (40 DIPs, Timeline), TitleLines (1), ShowHolidayNames (True) and ShowContinuation (True). TitleLines, ShowHolidayNames and ShowContinuation set the look of the tiles. See Tile appearance. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `bool ReadOnly { get; set; }` | `bool` | Turns off every drag and the Delete key. Default False. |
| `TsgcPlannerSourceResourceFields ResourceFields { get; set; }` | [TsgcPlannerSourceResourceFields](../types/TsgcPlannerSourceResourceFields.md) | |
| `IEnumerable ResourcesSource { get; set; }` | `IEnumerable` | |
| `TsgcPlannerSchedulerView SchedulerView { get; }` | [TsgcPlannerSchedulerView](../types/TsgcPlannerSchedulerView.md) | Public, read only. The view model, with the layout of the days, columns and entries. |
| `object SelectedItem { get; set; }` | `object` | |
| `bool SmartPasteBusy { get; }` | `bool` | |
| `bool SmartPasteCanUndo { get; }` | `bool` | |
| `string SmartPasteLastError { get; }` | `string` | |
| `bool SmartPasteShortcut { get; set; }` | `bool` | |
| `bool SyncSelection { get; set; }` | `bool` | Shares the selection with the other views of the same data, through SelectedId of the data. Default True. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark or utCustom. utCustom starts from the light colours. |
| `TsgcPlannerTimeScale TimeScale { get; set; }` | [TsgcPlannerTimeScale](../types/TsgcPlannerTimeScale.md) | The time axis of the Timeline: Zoom (pz5Minutes to pzYears, default pzDays), TickWidth, Origin, Snap, ShowNonWorking, MajorFormat and MinorFormat. The zoom also sets the period of the Timeline: a day up to pzHours, 4 weeks at pzDays, 3 months at pzWeeks and a year at pzMonths. |
| `TsgcPlannerSchedulerViewKind View { get; set; }` | [TsgcPlannerSchedulerViewKind](../types/TsgcPlannerSchedulerViewKind.md) | psvDay, psvWorkWeek (the work days of the calendar), psvWeek (default), psvMonth (six weeks), psvAgenda (a list of AgendaDays days), psvTimeline (one row per resource, Registered edition) or psvYear (the whole year of Date as twelve mini month grids, see Year View). |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnSmartPaste` | [TsgcPlannerSmartPasteEvent](../types/TsgcPlannerSmartPasteEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ContentChanged()` | `void` | |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) | Returns a new page source (TsgcPlannerPrintSource) with the current content of the view, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `void Dispose()` | `void` | |
| `void ExportToPDF(string aFileName)` | `void` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `void ExportToPDF(Stream aStream)` | `void` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `void GoToday()` | `void` | Sets Date to today. |
| `bool HitTest(Point point)` | `bool` | |
| `TsgcPlannerItem ItemAt(double aX, double aY)` | [TsgcPlannerItem](../types/TsgcPlannerItem.md) | The item under a point of the control, nil when there is none. |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void Next()` | `void` | Moves Date to the next or the previous period of the view. |
| `void OverlayChanged()` | `void` | |
| `void Print(bool aShowDialog)` | `void` | Prints the view. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing. |
| `void Prior()` | `void` | Moves Date to the next or the previous period of the view. |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `void SaveToPNG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `void SaveToPNG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `bool ScrollToItem(string aId)` | `bool` | Scrolls until the item is visible. False when the item is not shown. |
| `void ScrollToTime(DateTime aTime)` | `void` | Shows the day of aTime and scrolls the time grid to its time. |
| `bool ShowPrintPreview()` | `bool` | Shows the modal print preview of the view and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview. |
| `bool SmartPaste(string aText, TsgcPlannerSmartPasteTarget aTarget)` | `bool` | |
| `Task<bool> SmartPasteAsync(string aText, TsgcPlannerSmartPasteTarget aTarget, CancellationToken aToken)` | `Task<bool>` | |
| `void SmartPasteUndo()` | `void` | |
| `void UpdateScrollBars()` | `void` | |
| `void VisibleRange(out DateTime aStart, out DateTime aFinish)` | `void` | The period the view shows. |

