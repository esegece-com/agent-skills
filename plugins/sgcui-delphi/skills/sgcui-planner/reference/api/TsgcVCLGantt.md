# TsgcVCLGantt

unit: sgcPlanner_Gantt_VCL

Add `sgcPlanner_Gantt_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlanner_Gantt_VCL

**TsgcVCLGantt** is the VCL Gantt chart, Windows only. It shows the items of a TsgcPlannerData as a tree of tasks with WBS numbers and columns, and a bar chart on a two tier time scale: bars with their progress, diamonds for milestones, brackets for summaries, non working time shaded and a line at today. The user moves a bar, which keeps its working duration, resizes it, drags its progress, drags from the end of a bar to another bar to create a link, and opens and closes the summaries. A move sets a start no earlier than constraint unless the task is Manual, and the summaries follow their children. In the Registered edition the links are drawn as arrows, and the Gantt can schedule the project, show the critical path and compare the plan with a baseline. Ctrl and the mouse wheel zoom the time scale. It inherits from TsgcUIVCLControl and publishes Align, Anchors, Constraints, DragCursor, Enabled, PopupMenu, ShowHint, ParentShowHint, TabOrder, TabStop and Visible.

### Resource histogram

ShowHistogram adds a pane under the chart with the load of the resources per minor tick of the time scale: the load of HistogramResourceId, or of every resource stacked when it is empty. A load above 100% is painted in the critical colour, so overallocated periods stand out. HistogramHeight sets the height of the pane. See Resource Histogram.

### In place editing

With InplaceEdit set to True, F2 on the selected item, or an item just created by a drag, opens an editor over its title. OnBeginEdit can refuse the edit and OnEndEdit can change or reject the new title. See In Place Editing.

### Example: WBS columns, auto-scheduling and the critical path

```pascal
uses
  SysUtils, Classes, Dialogs,
  sgcPlanner_Data, sgcPlanner_TimeScale, sgcPlanner_Gantt,
  sgcPlanner_Gantt_VCL;

type
  TGanttEvents = class
  public
    procedure LinkCreating(Sender: TObject; aFrom, aTo: TsgcPlannerItem;
      var aKind: TsgcPlannerDependencyKind; var aAccept: Boolean);
    procedure ScheduleError(Sender: TObject; const aError: string;
      aCycleIds: TStrings);
  end;

procedure TGanttEvents.LinkCreating(Sender: TObject;
  aFrom, aTo: TsgcPlannerItem; var aKind: TsgcPlannerDependencyKind;
  var aAccept: Boolean);
begin
  // a milestone only takes finish to start links
  if aTo.Milestone then
    aKind := pdkFS;
  // no links into finished work
  aAccept := aTo.Progress < 100;
end;

procedure TGanttEvents.ScheduleError(Sender: TObject; const aError: string;
  aCycleIds: TStrings);
begin
  ShowMessage(aError + sLineBreak + aCycleIds.CommaText);
end;

procedure SetupGantt(aGantt: TsgcVCLGantt; aEvents: TGanttEvents);
begin
  aGantt.Columns.Clear;
  aGantt.Columns.AddColumn(pgcWBS, 50);
  aGantt.Columns.AddColumn(pgcTitle, 200);
  aGantt.Columns.AddColumn(pgcResources, 120);
  aGantt.Columns.AddColumn(pgcDuration, 70, taRightJustify);
  aGantt.TreeWidth := 440;
  aGantt.BarColorMode := pbcStatus;
  aGantt.TimeScale.Zoom := pzWeeks;
  aGantt.OnLinkCreating := aEvents.LinkCreating;
  aGantt.OnScheduleError := aEvents.ScheduleError;
  // Registered edition: schedule on every edit, show the critical path
  aGantt.AutoSchedule := True;
  aGantt.ShowCriticalPath := True;
  aGantt.ShowBaseline := True;
  aGantt.Schedule;
  aGantt.SetBaseline;
  aGantt.ExpandAll;
  aGantt.ZoomToFit;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `GanttView: TsgcPlannerGanttView (read-only)` | [TsgcPlannerGanttView](../types/TsgcPlannerGanttView.md) | `__property TsgcPlannerGanttView * GanttView /* read-only */;` | Public, read only. The view model, with the rows, the bar geometry and the links. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `BorderStyle: TBorderStyle` | `TBorderStyle` | `__property TBorderStyle BorderStyle;` | bsSingle (default) draws a 1 px frame in the Border colour of the theme (in high contrast the window text colour), not the Windows 3D edge. bsNone draws no frame. |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | The highest number of frames per second the control draws. |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` | The data the control shows. Several controls can share one data object. When it is nil the control uses an internal data object of its own. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight, utDark or utCustom. utCustom starts from the light colours. |
| `Colors: TsgcPlannerViewColors` | [TsgcPlannerViewColors](../types/TsgcPlannerViewColors.md) | `__property TsgcPlannerViewColors * Colors;` | Overrides of the theme colours: Background, Surface, Border, Grid, HeaderBackground, HeaderText, Text, TextMuted, Accent, Selection, NonWorking, NowLine, Critical and Ghost. 0 (default) keeps the colour of the theme. |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` | Turns off every drag and the Delete key. Default False. |
| `InplaceEdit: Boolean` | `Boolean` | `__property bool InplaceEdit;` | F2 on the selected item, or an item just created by a drag, opens an editor over the title of the item. Enter accepts and Esc cancels. Default False. See In Place Editing. |
| `DragOptions: TsgcPlannerDragOptions` | `TsgcPlannerDragOptions` | `__property TsgcPlannerDragOptions DragOptions;` | The drags the user may do: pdoCreate, pdoMove, pdoResize, pdoProgress, pdoLink and pdoReorder. Default all of them. |
| `SyncSelection: Boolean` | `Boolean` | `__property bool SyncSelection;` | Shares the selection with the other views of the same data, through SelectedId of the data. Default True. |
| `Columns: TsgcPlannerGanttColumns` | [TsgcPlannerGanttColumns](../types/TsgcPlannerGanttColumns.md) | `__property TsgcPlannerGanttColumns * Columns;` | The columns of the task tree. Each one has a Field (pgcId, pgcWBS, pgcTitle, pgcStart, pgcFinish, pgcDuration, pgcProgress, pgcStatus, pgcResources), a Caption (empty uses the default caption), Width, Visible and Alignment. The default columns are ID, task name, start, finish, duration and progress. AddColumn(aField, aWidth = 100, aAlignment = taLeftJustify) and SetDefaults. |
| `TreeWidth: Integer` | `Integer` | `__property int TreeWidth;` | The width of the task tree in DIPs. Default 550. The user drags the splitter to change it. |
| `RowHeight: Integer` | `Integer` | `__property int RowHeight;` | The height of a row in DIPs. Default 28. |
| `TimeScale: TsgcPlannerTimeScale` | [TsgcPlannerTimeScale](../types/TsgcPlannerTimeScale.md) | `__property TsgcPlannerTimeScale * TimeScale;` | The time axis: Zoom (pz5Minutes, pz15Minutes, pzHours, pzDays default, pzWeeks, pzMonths, pzQuarters, pzYears), TickWidth (0 uses the default of the zoom), Origin, Snap (psNone, psTick default, ps5Min, ps15Min, psHour, psDay), ShowNonWorking (True), MajorFormat and MinorFormat (the labels of the major and minor tiers of the header), TopFormat (the labels of the top tier) and TierCount (2, the default, shows the major and minor tiers, 3 adds the top tier above them). An empty format uses the default of the zoom. See Time Scale and Zoom. |
| `DurationUnit: TsgcPlannerDurationUnit` | [TsgcPlannerDurationUnit](../types/TsgcPlannerDurationUnit.md) | `__property TsgcPlannerDurationUnit DurationUnit;` | The unit of the duration column: pduMinutes, pduHours, pduDays (default) or pduWeeks, counted in working time. The decimal separator is the one of the Planner locale. |
| `BarColorMode: TsgcPlannerBarColorMode` | [TsgcPlannerBarColorMode](../types/TsgcPlannerBarColorMode.md) | `__property TsgcPlannerBarColorMode BarColorMode;` | pbcItem (default) colours a bar like the item, pbcStatus by its status and pbcResource by its first resource. |
| `ShowProgress: Boolean` | `Boolean` | `__property bool ShowProgress;` | Draw the progress inside the bars and a line at today. Default True. |
| `ShowToday: Boolean` | `Boolean` | `__property bool ShowToday;` | Draw the progress inside the bars and a line at today. Default True. |
| `MirrorTimeline: Boolean` | `Boolean` | `__property bool MirrorTimeline;` |  |
| `ShowDependencies: Boolean` | `Boolean` | `__property bool ShowDependencies;` | Draws the links as elbow arrows. Default True. Registered edition. |
| `ShowCriticalPath: Boolean` | `Boolean` | `__property bool ShowCriticalPath;` | Draw the critical tasks and links in the critical colour, and the baseline under each bar. Default False. Registered edition. |
| `ShowBaseline: Boolean` | `Boolean` | `__property bool ShowBaseline;` | Draw the critical tasks and links in the critical colour, and the baseline under each bar. Default False. Registered edition. |
| `AutoSchedule: Boolean` | `Boolean` | `__property bool AutoSchedule;` | Schedules the project again after every edit made in the chart. Default False. Registered edition. |
| `ShowHistogram: Boolean` | `Boolean` | `__property bool ShowHistogram;` | Shows the resource histogram pane under the chart. Default False. See Resource Histogram. |
| `HistogramHeight: Integer` | `Integer` | `__property int HistogramHeight;` | The height of the histogram pane. Default 120. |
| `HistogramResourceId: string` | `string` | `__property UnicodeString HistogramResourceId;` | The resource whose load the histogram shows per minor tick. Empty (default) stacks the load of every resource. The load over 100% is painted in the critical colour. |
| `SmartPasteBusy: Boolean (read-only)` | `Boolean` | `__property bool SmartPasteBusy /* read-only */;` |  |
| `SmartPasteLastError: string (read-only)` | `string` | `__property UnicodeString SmartPasteLastError /* read-only */;` |  |
| `View: TsgcPlannerView (read-only)` | [TsgcPlannerView](../types/TsgcPlannerView.md) | `__property TsgcPlannerView * View /* read-only */;` | Public, read only. The view model the control hosts. |
| `Editor: TEdit (read-only)` | `TEdit` | `__property TEdit * Editor /* read-only */;` |  |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | `__property TsgcUIPageSettings * PrintSettings;` | The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `AIProvider: TsgcUIAIProvider` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) | `__property TsgcUIAIProvider * AIProvider;` |  |
| `SmartPasteShortcut: Boolean` | `Boolean` | `__property bool SmartPasteShortcut;` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnItemClick: TsgcPlannerItemEvent` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) | `__property TsgcPlannerItemEvent OnItemClick;` | A click or a double click on an item: aItem. |
| `OnItemDblClick: TsgcPlannerItemEvent` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) | `__property TsgcPlannerItemEvent OnItemDblClick;` | A click or a double click on an item: aItem. |
| `OnBeginEdit: TsgcPlannerItemBeginEditEvent` | [TsgcPlannerItemBeginEditEvent](../types/TsgcPlannerItemBeginEditEvent.md) | `__property TsgcPlannerItemBeginEditEvent OnBeginEdit;` | The in place editor is about to open on aItem. Set var aAllow to False to refuse the edit. |
| `OnEndEdit: TsgcPlannerItemEndEditEvent` | [TsgcPlannerItemEndEditEvent](../types/TsgcPlannerItemEndEditEvent.md) | `__property TsgcPlannerItemEndEditEvent OnEndEdit;` | The in place edit of aItem was accepted: var aText is the new title and can be changed, set var aAccept to False to keep the old title. |
| `OnItemDelete: TsgcPlannerItemAcceptEvent` | [TsgcPlannerItemAcceptEvent](../types/TsgcPlannerItemAcceptEvent.md) | `__property TsgcPlannerItemAcceptEvent OnItemDelete;` | The Delete key on the selected item: aItem and var aAccept. Set aAccept to False to keep the item. A deleted item takes its links with it, and its children move to its parent. |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` | The selected item changed, in this control or, with SyncSelection, in another view of the same data. |
| `OnLinkCreating: TsgcPlannerGanttLinkCreatingEvent` | [TsgcPlannerGanttLinkCreatingEvent](../types/TsgcPlannerGanttLinkCreatingEvent.md) | `__property TsgcPlannerGanttLinkCreatingEvent OnLinkCreating;` | A drag from the end of a bar to another bar: aFrom, aTo, var aKind (from the ends picked) and var aAccept. Links to the item itself, to an ancestor or a descendant and duplicates are refused before the event. Registered edition. |
| `OnScheduleError: TsgcPlannerGanttScheduleErrorEvent` | [TsgcPlannerGanttScheduleErrorEvent](../types/TsgcPlannerGanttScheduleErrorEvent.md) | `__property TsgcPlannerGanttScheduleErrorEvent OnScheduleError;` | The engine found a cycle: aError and aCycleIds, the Ids of the items in the cycle. Their dates are kept. |
| `OnExpandChange: TsgcPlannerGanttExpandEvent` | [TsgcPlannerGanttExpandEvent](../types/TsgcPlannerGanttExpandEvent.md) | `__property TsgcPlannerGanttExpandEvent OnExpandChange;` | A summary was opened or closed: aItem and aExpanded. ExpandAll and CollapseAll raise it once, with aItem nil. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` | `__property TKeyPressEvent OnKeyPress;` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |
| `OnSmartPaste: TsgcPlannerSmartPasteEvent` | [TsgcPlannerSmartPasteEvent](../types/TsgcPlannerSmartPasteEvent.md) | `__property TsgcPlannerSmartPasteEvent OnSmartPaste;` |  |

## Methods

Delphi

```pascal
function Expand(const aId: string): Boolean;
function Collapse(const aId: string): Boolean;
procedure ExpandAll;
procedure CollapseAll;
function ZoomIn: Boolean;
function ZoomOut: Boolean;
function ZoomToFit: Boolean;
procedure ScrollToTime(const aTime: TDateTime);
function Schedule: Boolean;
procedure SetBaseline;
procedure UpdateScrollBars;
function ItemAt(X, Y: Integer): TsgcPlannerItem;
function ScrollToItem(const aId: string): Boolean;
procedure SaveToPNG(aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 0);
procedure SaveToPNG(const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 0);
procedure SaveToSVG(aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 0);
procedure SaveToSVG(const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 0);
function CreatePrintSource: TsgcUIPageSource;
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
procedure ExportToPDF(const aFileName: string);
procedure ExportToPDF(aStream: TStream);
function SmartPaste(const aText: string; aTarget: TsgcPlannerSmartPasteTarget = pspAuto): Boolean;
function SmartPasteAsync(const aText: string; aTarget: TsgcPlannerSmartPasteTarget = pspAuto): Boolean;
procedure SmartPasteUndo;
function SmartPasteCanUndo: Boolean;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
bool __fastcall Expand(const UnicodeString aId);
bool __fastcall Collapse(const UnicodeString aId);
void __fastcall ExpandAll();
void __fastcall CollapseAll();
bool __fastcall ZoomIn();
bool __fastcall ZoomOut();
bool __fastcall ZoomToFit();
void __fastcall ScrollToTime(const System::TDateTime aTime);
bool __fastcall Schedule();
void __fastcall SetBaseline();
void __fastcall UpdateScrollBars();
TsgcPlannerItem * __fastcall ItemAt(int X, int Y);
bool __fastcall ScrollToItem(const UnicodeString aId);
void __fastcall SaveToPNG(TStream * aStream, int aWidth = 0, int aHeight = 0, double aScale = 0);
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth = 0, int aHeight = 0, double aScale = 0);
void __fastcall SaveToSVG(TStream * aStream, int aWidth = 0, int aHeight = 0, double aScale = 0);
void __fastcall SaveToSVG(const UnicodeString aFileName, int aWidth = 0, int aHeight = 0, double aScale = 0);
TsgcUIPageSource * __fastcall CreatePrintSource();
void __fastcall Print(bool aShowDialog = True);
bool __fastcall ShowPrintPreview();
void __fastcall ExportToPDF(const UnicodeString aFileName);
void __fastcall ExportToPDF(TStream * aStream);
bool __fastcall SmartPaste(const UnicodeString aText, TsgcPlannerSmartPasteTarget aTarget = pspAuto);
bool __fastcall SmartPasteAsync(const UnicodeString aText, TsgcPlannerSmartPasteTarget aTarget = pspAuto);
void __fastcall SmartPasteUndo();
bool __fastcall SmartPasteCanUndo();
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `Expand` | Opens or closes a summary item. |
| `Collapse` | Opens or closes a summary item. |
| `ExpandAll` | Opens or closes every summary item. |
| `CollapseAll` | Opens or closes every summary item. |
| `ZoomIn` | One zoom level finer or coarser, around the centre of the chart. False at the last level. |
| `ZoomOut` | One zoom level finer or coarser, around the centre of the chart. False at the last level. |
| `ZoomToFit` | Picks the finest zoom level that shows every row and scrolls to the first start. False without rows. |
| `ScrollToTime` | Scrolls the chart so that aTime is at its left edge. |
| `Schedule` | Runs the scheduling engine on the data: tasks after their predecessors, from ProjectStart, on the working calendar, with the slack and the critical path. A cycle in the links raises OnScheduleError, and the tasks of the cycle keep their dates. In Community it raises EsgcPlannerError. |
| `SetBaseline` | Copies Start and Finish of every task to BaselineStart and BaselineFinish. In Community it raises EsgcPlannerError. |
| `ItemAt` | The item under a point of the control, nil when there is none. |
| `ScrollToItem` | Scrolls until the item is visible. False when the item is not shown. |
| `SaveToPNG` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `SaveToSVG` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `CreatePrintSource` | Returns a new page source (TsgcPlannerPrintSource) with the current content of the Gantt chart, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `Print` | Prints the Gantt chart. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing. |
| `ShowPrintPreview` | Shows the modal print preview of the Gantt chart and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview. |
| `ExportToPDF` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |

## Method details

### Expand

Opens or closes a summary item.

```pascal
function Expand(const aId: string): Boolean;
```

```cpp
bool __fastcall Expand(const UnicodeString aId);
```

**Returns:** Boolean

### Collapse

Opens or closes a summary item.

```pascal
function Collapse(const aId: string): Boolean;
```

```cpp
bool __fastcall Collapse(const UnicodeString aId);
```

**Returns:** Boolean

### ExpandAll

Opens or closes every summary item.

```pascal
procedure ExpandAll;
```

```cpp
void __fastcall ExpandAll();
```

### CollapseAll

Opens or closes every summary item.

```pascal
procedure CollapseAll;
```

```cpp
void __fastcall CollapseAll();
```

### ZoomIn

One zoom level finer or coarser, around the centre of the chart. False at the last level.

```pascal
function ZoomIn: Boolean;
```

```cpp
bool __fastcall ZoomIn();
```

**Returns:** Boolean

### ZoomOut

One zoom level finer or coarser, around the centre of the chart. False at the last level.

```pascal
function ZoomOut: Boolean;
```

```cpp
bool __fastcall ZoomOut();
```

**Returns:** Boolean

### ZoomToFit

Picks the finest zoom level that shows every row and scrolls to the first start. False without rows.

```pascal
function ZoomToFit: Boolean;
```

```cpp
bool __fastcall ZoomToFit();
```

**Returns:** Boolean

### ScrollToTime

Scrolls the chart so that aTime is at its left edge.

```pascal
procedure ScrollToTime(const aTime: TDateTime);
```

```cpp
void __fastcall ScrollToTime(const System::TDateTime aTime);
```

### Schedule

Runs the scheduling engine on the data: tasks after their predecessors, from ProjectStart, on the working calendar, with the slack and the critical path. A cycle in the links raises OnScheduleError, and the tasks of the cycle keep their dates. In Community it raises EsgcPlannerError.

```pascal
function Schedule: Boolean;
```

```cpp
bool __fastcall Schedule();
```

**Returns:** Boolean

### SetBaseline

Copies Start and Finish of every task to BaselineStart and BaselineFinish. In Community it raises EsgcPlannerError.

```pascal
procedure SetBaseline;
```

```cpp
void __fastcall SetBaseline();
```

### ItemAt

The item under a point of the control, nil when there is none.

```pascal
function ItemAt(X, Y: Integer): TsgcPlannerItem;
```

```cpp
TsgcPlannerItem * __fastcall ItemAt(int X, int Y);
```

**Returns:** TsgcPlannerItem

### ScrollToItem

Scrolls until the item is visible. False when the item is not shown.

```pascal
function ScrollToItem(const aId: string): Boolean;
```

```cpp
bool __fastcall ScrollToItem(const UnicodeString aId);
```

**Returns:** Boolean

### SaveToPNG

The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out.

```pascal
procedure SaveToPNG(aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 0);
procedure SaveToPNG(const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 0);
```

```cpp
void __fastcall SaveToPNG(TStream * aStream, int aWidth = 0, int aHeight = 0, double aScale = 0);
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth = 0, int aHeight = 0, double aScale = 0);
```

### SaveToSVG

The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out.

```pascal
procedure SaveToSVG(aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 0);
procedure SaveToSVG(const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 0);
```

```cpp
void __fastcall SaveToSVG(TStream * aStream, int aWidth = 0, int aHeight = 0, double aScale = 0);
void __fastcall SaveToSVG(const UnicodeString aFileName, int aWidth = 0, int aHeight = 0, double aScale = 0);
```

### CreatePrintSource

Returns a new page source (TsgcPlannerPrintSource) with the current content of the Gantt chart, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it.

```pascal
function CreatePrintSource: TsgcUIPageSource;
```

```cpp
TsgcUIPageSource * __fastcall CreatePrintSource();
```

**Returns:** TsgcUIPageSource

### Print

Prints the Gantt chart. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing.

```pascal
procedure Print(aShowDialog: Boolean = True);
```

```cpp
void __fastcall Print(bool aShowDialog = True);
```

### ShowPrintPreview

Shows the modal print preview of the Gantt chart and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview.

```pascal
function ShowPrintPreview: Boolean;
```

```cpp
bool __fastcall ShowPrintPreview();
```

**Returns:** Boolean

### ExportToPDF

Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export.

```pascal
procedure ExportToPDF(const aFileName: string);
procedure ExportToPDF(aStream: TStream);
```

```cpp
void __fastcall ExportToPDF(const UnicodeString aFileName);
void __fastcall ExportToPDF(TStream * aStream);
```

