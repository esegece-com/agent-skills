# TsgcFMXScheduler

unit: sgcPlanner_Scheduler_FMX

Add `sgcPlanner_Scheduler_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlanner_Scheduler_FMX

**TsgcFMXScheduler** is the FireMonkey Scheduler, from Delphi XE6 on (SGC_PLANNER_FMX). It has the same views, properties, methods and events as TsgcVCLScheduler. It draws its own scroll bars and takes touch input as mouse input. It inherits from TsgcUIFMXControl and publishes the usual FireMonkey layout properties and events.

### Year view

View psvYear paints every day of the year of Date as twelve mini month grids, laid out in the number of columns that gives the largest day cells. The colour of each day cell grows with the number of occurrences on that day. Next and Prior move by one year, and a double click on a day opens it in the day view. The year view has no drag. See Year View.

### In place editing

With InplaceEdit set to True, F2 on the selected item, or an item just created by a drag, opens an editor over its title. OnBeginEdit can refuse the edit and OnEndEdit can change or reject the new title. See In Place Editing.

### Example: The resource Timeline saved as a PNG

```pascal
uses
  System.SysUtils, System.Classes, FMX.Types, FMX.Controls,
  sgcPlanner_Data, sgcPlanner_TimeScale, sgcPlanner_Scheduler,
  sgcPlanner_Scheduler_FMX;

procedure ShowTimeline(aScheduler: TsgcFMXScheduler; aData: TsgcPlannerData);
begin
  aScheduler.Align := TAlignLayout.Client;
  aScheduler.Data := aData;
  // one row per resource, four weeks at the day zoom
  aScheduler.View := psvTimeline;
  aScheduler.TimeScale.Zoom := pzDays;
  aScheduler.Options.ResourceRowHeight := 48;
  aScheduler.Date := Date;
  // the same picture as a file, at twice the size
  aScheduler.SaveToPNG('timeline.png', 0, 0, 2);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `SchedulerView: TsgcPlannerSchedulerView (read-only)` | [TsgcPlannerSchedulerView](../types/TsgcPlannerSchedulerView.md) | `__property TsgcPlannerSchedulerView * SchedulerView /* read-only */;` | Public, read only. The view model, with the layout of the days, columns and entries. |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | The highest number of frames per second the control draws. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `CanFocus` |  | `__property CanFocus;` |  |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |  |
| `ClipParent: Boolean` | `Boolean` | `__property bool ClipParent;` |  |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |  |
| `Height` |  | `__property Height;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Padding` |  | `__property Padding;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `Margins` |  | `__property Margins;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` | The data the control shows. Several controls can share one data object. When it is nil the control uses an internal data object of its own. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight, utDark or utCustom. utCustom starts from the light colours. |
| `Colors: TsgcPlannerViewColors` | [TsgcPlannerViewColors](../types/TsgcPlannerViewColors.md) | `__property TsgcPlannerViewColors * Colors;` | Overrides of the theme colours: Background, Surface, Border, Grid, HeaderBackground, HeaderText, Text, TextMuted, Accent, Selection, NonWorking, NowLine, Critical and Ghost. 0 (default) keeps the colour of the theme. |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` | Turns off every drag and the Delete key. Default False. |
| `InplaceEdit: Boolean` | `Boolean` | `__property bool InplaceEdit;` | F2 on the selected item, or an item just created by a drag, opens an editor over the title of the item. Enter accepts and Esc cancels. Default False. See In Place Editing. |
| `DragOptions: TsgcPlannerDragOptions` | `TsgcPlannerDragOptions` | `__property TsgcPlannerDragOptions DragOptions;` | The drags the user may do: pdoCreate, pdoMove, pdoResize, pdoProgress, pdoLink and pdoReorder. Default all of them. |
| `SyncSelection: Boolean` | `Boolean` | `__property bool SyncSelection;` | Shares the selection with the other views of the same data, through SelectedId of the data. Default True. |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | The FMX TCustomImageList that holds the icons of the tiles, picked by the ImageIndex of an item or of its status. Needs Delphi XE8 or later. See Tile appearance. |
| `View: TsgcPlannerSchedulerViewKind` | [TsgcPlannerSchedulerViewKind](../types/TsgcPlannerSchedulerViewKind.md) | `__property TsgcPlannerSchedulerViewKind View;` | psvDay, psvWorkWeek (the work days of the calendar), psvWeek (default), psvMonth (six weeks), psvAgenda (a list of AgendaDays days), psvTimeline (one row per resource, Registered edition) or psvYear (the whole year of Date as twelve mini month grids, see Year View). |
| `Date: TDateTime` | `TDateTime` | `__property System::TDateTime Date;` | The date the view shows. 0 (default) follows the clock. |
| `Options: TsgcPlannerSchedulerOptions` | [TsgcPlannerSchedulerOptions](../types/TsgcPlannerSchedulerOptions.md) | `__property TsgcPlannerSchedulerOptions * Options;` | DayStartHour and DayEndHour (defaults 0 and 24), SlotMinutes (30), SlotHeight (20 DIPs), ShowAllDayBand (True), ShowCurrentTime (True), GroupByResource (False), MonthMaxItems (0, as many as fit), AgendaDays (7), ResourceRowHeight (40 DIPs, Timeline), TitleLines (1), ShowHolidayNames (True) and ShowContinuation (True). TitleLines, ShowHolidayNames and ShowContinuation set the look of the tiles. See Tile appearance. |
| `TimeScale: TsgcPlannerTimeScale` | [TsgcPlannerTimeScale](../types/TsgcPlannerTimeScale.md) | `__property TsgcPlannerTimeScale * TimeScale;` | The time axis of the Timeline: Zoom (pz5Minutes to pzYears, default pzDays), TickWidth, Origin, Snap, ShowNonWorking, MajorFormat and MinorFormat. The zoom also sets the period of the Timeline: a day up to pzHours, 4 weeks at pzDays, 3 months at pzWeeks and a year at pzMonths. |
| `SmartPasteBusy: Boolean (read-only)` | `Boolean` | `__property bool SmartPasteBusy /* read-only */;` |  |
| `SmartPasteLastError: string (read-only)` | `string` | `__property UnicodeString SmartPasteLastError /* read-only */;` |  |
| `BarVisibleV: Boolean (read-only)` | `Boolean` | `__property bool BarVisibleV /* read-only */;` |  |
| `BarVisibleH: Boolean (read-only)` | `Boolean` | `__property bool BarVisibleH /* read-only */;` |  |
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
| `OnItemCreate: TsgcPlannerSchedulerItemCreateEvent` | [TsgcPlannerSchedulerItemCreateEvent](../types/TsgcPlannerSchedulerItemCreateEvent.md) | `__property TsgcPlannerSchedulerItemCreateEvent OnItemCreate;` | A drag over free space: aStart, aFinish, aResourceId (the column when grouped by resource), var aTitle (default "New event") and var aAccept (default True). The new item is selected. |
| `OnRecurrenceEdit: TsgcPlannerRecurrenceEditEvent` | [TsgcPlannerRecurrenceEditEvent](../types/TsgcPlannerRecurrenceEditEvent.md) | `__property TsgcPlannerRecurrenceEditEvent OnRecurrenceEdit;` | A drop on an occurrence of a recurring series: aItem (the series), aOccurrence and var aScope. prsOccurrence (default) creates a modified occurrence, prsSeries shifts the whole series and prsCancel undoes the drop. Registered edition. |
| `OnRecurrenceDelete: TsgcPlannerRecurrenceEditEvent` | [TsgcPlannerRecurrenceEditEvent](../types/TsgcPlannerRecurrenceEditEvent.md) | `__property TsgcPlannerRecurrenceEditEvent OnRecurrenceDelete;` | The Delete key on an occurrence of a recurring series, before anything is deleted. prsOccurrence (default) adds the occurrence to the exceptions of the series, prsSeries deletes the series after OnItemDelete, prsCancel deletes nothing. Registered edition. |
| `OnDateChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDateChange;` | Date or View changed, also from a click on "+N more" in the month view, which opens that day. |
| `OnViewChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnViewChange;` | Date or View changed, also from a click on "+N more" in the month view, which opens that day. |
| `OnDrawItem: TsgcPlannerDrawItemEvent` | [TsgcPlannerDrawItemEvent](../types/TsgcPlannerDrawItemEvent.md) | `__property TsgcPlannerDrawItemEvent OnDrawItem;` | Runs before the default drawing of a tile. Set aDefaultDraw to False to draw the tile yourself. The coordinates are canvas device pixels. See Tile appearance. |
| `OnAfterDrawItem: TsgcPlannerAfterDrawItemEvent` | [TsgcPlannerAfterDrawItemEvent](../types/TsgcPlannerAfterDrawItemEvent.md) | `__property TsgcPlannerAfterDrawItemEvent OnAfterDrawItem;` | Runs after the tile is drawn, for overlays such as badges. The coordinates are canvas device pixels. See Tile appearance. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |  |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |  |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |  |
| `OnPainting` |  | `__property OnPainting;` |  |
| `OnPaint` |  | `__property OnPaint;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |
| `OnResized` |  | `__property OnResized;` |  |
| `OnSmartPaste: TsgcPlannerSmartPasteEvent` | [TsgcPlannerSmartPasteEvent](../types/TsgcPlannerSmartPasteEvent.md) | `__property TsgcPlannerSmartPasteEvent OnSmartPaste;` |  |

## Methods

Delphi

```pascal
procedure GoToday;
procedure Next;
procedure Prior;
procedure ScrollToTime(const aTime: TDateTime);
procedure VisibleRange(out aStart, aFinish: TDateTime);
procedure UpdateScrollBars;
function BarRect(aVertical: Boolean): TRectF;
function ThumbRect(aVertical: Boolean): TRectF;
function BarPartAt(X, Y: Single): TsgcPlannerBarPart;
function ItemAt(X, Y: Single): TsgcPlannerItem;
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
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall GoToday();
void __fastcall Next();
void __fastcall Prior();
void __fastcall ScrollToTime(const System::TDateTime aTime);
void __fastcall VisibleRange(System::TDateTime &aStart, System::TDateTime &aFinish);
void __fastcall UpdateScrollBars();
TRectF __fastcall BarRect(bool aVertical);
TRectF __fastcall ThumbRect(bool aVertical);
TsgcPlannerBarPart __fastcall BarPartAt(float X, float Y);
TsgcPlannerItem * __fastcall ItemAt(float X, float Y);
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
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `GoToday` | Sets Date to today. |
| `Next` | Moves Date to the next or the previous period of the view. |
| `Prior` | Moves Date to the next or the previous period of the view. |
| `ScrollToTime` | Shows the day of aTime and scrolls the time grid to its time. |
| `VisibleRange` | The period the view shows. |
| `ItemAt` | The item under a point of the control, nil when there is none. |
| `ScrollToItem` | Scrolls until the item is visible. False when the item is not shown. |
| `SaveToPNG` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `SaveToSVG` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `CreatePrintSource` | Returns a new page source (TsgcPlannerPrintSource) with the current content of the view, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `Print` | Prints the view on Windows and macOS. True shows the print dialog first, False prints on the active printer. Raises EsgcUIPrint on iOS and Android. See Printing. |
| `ShowPrintPreview` | Shows the print preview of the view: modal on Windows and macOS, not modal on iOS and Android. Returns True. On Windows and macOS, page setup changes made in it are kept in PrintSettings. See Print Preview. |
| `ExportToPDF` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |

## Method details

### GoToday

Sets Date to today.

```pascal
procedure GoToday;
```

```cpp
void __fastcall GoToday();
```

### Next

Moves Date to the next or the previous period of the view.

```pascal
procedure Next;
```

```cpp
void __fastcall Next();
```

### Prior

Moves Date to the next or the previous period of the view.

```pascal
procedure Prior;
```

```cpp
void __fastcall Prior();
```

### ScrollToTime

Shows the day of aTime and scrolls the time grid to its time.

```pascal
procedure ScrollToTime(const aTime: TDateTime);
```

```cpp
void __fastcall ScrollToTime(const System::TDateTime aTime);
```

### VisibleRange

The period the view shows.

```pascal
procedure VisibleRange(out aStart, aFinish: TDateTime);
```

```cpp
void __fastcall VisibleRange(System::TDateTime &aStart, System::TDateTime &aFinish);
```

### ItemAt

The item under a point of the control, nil when there is none.

```pascal
function ItemAt(X, Y: Single): TsgcPlannerItem;
```

```cpp
TsgcPlannerItem * __fastcall ItemAt(float X, float Y);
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

Returns a new page source (TsgcPlannerPrintSource) with the current content of the view, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it.

```pascal
function CreatePrintSource: TsgcUIPageSource;
```

```cpp
TsgcUIPageSource * __fastcall CreatePrintSource();
```

**Returns:** TsgcUIPageSource

### Print

Prints the view on Windows and macOS. True shows the print dialog first, False prints on the active printer. Raises EsgcUIPrint on iOS and Android. See Printing.

```pascal
procedure Print(aShowDialog: Boolean = True);
```

```cpp
void __fastcall Print(bool aShowDialog = True);
```

### ShowPrintPreview

Shows the print preview of the view: modal on Windows and macOS, not modal on iOS and Android. Returns True. On Windows and macOS, page setup changes made in it are kept in PrintSettings. See Print Preview.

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

