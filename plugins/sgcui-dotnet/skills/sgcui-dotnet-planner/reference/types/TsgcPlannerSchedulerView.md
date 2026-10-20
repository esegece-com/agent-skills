# TsgcPlannerSchedulerView

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

## Properties

| Property | Type |
| --- | --- |
| `TsgcPlannerData ActiveData { get; }` | `TsgcPlannerData` |
| `int BandRowCount { get; }` | `int` |
| `int BandTop { get; }` | `int` |
| `int ClientHeight { get; }` | `int` |
| `int ClientWidth { get; }` | `int` |
| `TsgcPlannerViewColors Colors { get; set; }` | [TsgcPlannerViewColors](TsgcPlannerViewColors.md) |
| `long CurrentDate { get; set; }` | `long` |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` |
| `DateTime Date { get; set; }` | `DateTime` |
| `long DayHeight { get; }` | `long` |
| `TsgcPlannerDragKind DragKind { get; }` | [TsgcPlannerDragKind](TsgcPlannerDragKind.md) |
| `TsgcPlannerDragOptions DragOptions { get; set; }` | [TsgcPlannerDragOptions](TsgcPlannerDragOptions.md) |
| `TsgcPlannerDragState DragState { get; }` | [TsgcPlannerDragState](TsgcPlannerDragState.md) |
| `TsgcPlannerItem EditItem { get; }` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `string EditText { get; set; }` | `string` |
| `object EventSender { get; set; }` | `object` |
| `long ExtentBottom { get; }` | `long` |
| `long ExtentLeft { get; }` | `long` |
| `long ExtentRight { get; }` | `long` |
| `long ExtentTop { get; }` | `long` |
| `TsgcPlannerGhost Ghost { get; }` | [TsgcPlannerGhost](TsgcPlannerGhost.md) |
| `bool Grouped { get; }` | `bool` |
| `bool InplaceEdit { get; set; }` | `bool` |
| `bool IsDateStored { get; }` | `bool` |
| `int LayoutCount { get; }` | `int` |
| `int MonthCapacity { get; }` | `int` |
| `int MouseX { get; }` | `int` |
| `int MouseY { get; }` | `int` |
| `TsgcPlannerAfterDrawItemEvent OnAfterDrawItem { get; set; }` | [TsgcPlannerAfterDrawItemEvent](TsgcPlannerAfterDrawItemEvent.md) |
| `TsgcPlannerItemBeginEditEvent OnBeginEdit { get; set; }` | [TsgcPlannerItemBeginEditEvent](TsgcPlannerItemBeginEditEvent.md) |
| `TsgcUINotifyEvent OnDateChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcPlannerDrawItemEvent OnDrawItem { get; set; }` | [TsgcPlannerDrawItemEvent](TsgcPlannerDrawItemEvent.md) |
| `TsgcUINotifyEvent OnEditStateChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcPlannerItemEndEditEvent OnEndEdit { get; set; }` | [TsgcPlannerItemEndEditEvent](TsgcPlannerItemEndEditEvent.md) |
| `TsgcPlannerItemImageEvent OnGetItemImage { get; set; }` | [TsgcPlannerItemImageEvent](TsgcPlannerItemImageEvent.md) |
| `TsgcPlannerViewChangeEvent OnInvalidate { get; set; }` | [TsgcPlannerViewChangeEvent](TsgcPlannerViewChangeEvent.md) |
| `TsgcPlannerItemEvent OnItemClick { get; set; }` | [TsgcPlannerItemEvent](TsgcPlannerItemEvent.md) |
| `TsgcPlannerSchedulerItemCreateEvent OnItemCreate { get; set; }` | [TsgcPlannerSchedulerItemCreateEvent](TsgcPlannerSchedulerItemCreateEvent.md) |
| `TsgcPlannerItemEvent OnItemDblClick { get; set; }` | [TsgcPlannerItemEvent](TsgcPlannerItemEvent.md) |
| `TsgcPlannerItemAcceptEvent OnItemDelete { get; set; }` | [TsgcPlannerItemAcceptEvent](TsgcPlannerItemAcceptEvent.md) |
| `TsgcPlannerRecurrenceEditEvent OnRecurrenceEdit { get; set; }` | [TsgcPlannerRecurrenceEditEvent](TsgcPlannerRecurrenceEditEvent.md) |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnViewChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcPlannerSchedulerOptions Options { get; set; }` | [TsgcPlannerSchedulerOptions](TsgcPlannerSchedulerOptions.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `long ScrollX { get; set; }` | `long` |
| `long ScrollY { get; set; }` | `long` |
| `string SelectedId { get; set; }` | `string` |
| `TsgcPlannerItem SelectedItem { get; }` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `bool SyncSelection { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `TsgcPlannerThemeColors ThemeColors { get; }` | [TsgcPlannerThemeColors](TsgcPlannerThemeColors.md) |
| `TsgcPlannerTimeScale TimeScale { get; set; }` | [TsgcPlannerTimeScale](TsgcPlannerTimeScale.md) |
| `TsgcPlannerSchedulerViewKind View { get; set; }` | [TsgcPlannerSchedulerViewKind](TsgcPlannerSchedulerViewKind.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int AgendaGroupCount()` | `int` |
| `TsgcPlannerSchedulerAgendaGroup AgendaGroups(int aIndex)` | [TsgcPlannerSchedulerAgendaGroup](TsgcPlannerSchedulerAgendaGroup.md) |
| `bool AutoScroll()` | `bool` |
| `bool AutoScrollDelta(int aX, int aY, out int aDX, out int aDY)` | `bool` |
| `bool BeginEdit(TsgcPlannerItem aItem)` | `bool` |
| `bool CanScrollX()` | `bool` |
| `bool CanScrollY()` | `bool` |
| `bool CancelDrag()` | `bool` |
| `long ClientToContentX(int aX)` | `long` |
| `long ClientToContentY(int aY)` | `long` |
| `void ClockTick()` | `void` |
| `int ColumnCount()` | `int` |
| `TsgcPlannerSchedulerColumn Columns(int aIndex)` | [TsgcPlannerSchedulerColumn](TsgcPlannerSchedulerColumn.md) |
| `long ContentToClientX(long aX)` | `long` |
| `long ContentToClientY(long aY)` | `long` |
| `bool CurrentTimeY(out int aDayIndex, out long aY)` | `bool` |
| `TsgcPlannerCursor CursorAt(int aX, int aY)` | [TsgcPlannerCursor](TsgcPlannerCursor.md) |
| `int DayCount()` | `int` |
| `int DayIndex(long aDay)` | `int` |
| `long Days(int aIndex)` | `long` |
| `void DblClick(int aX, int aY)` | `void` |
| `bool DeleteSelected()` | `bool` |
| `void Dispose()` | `void` |
| `long DragContentDX()` | `long` |
| `long DragContentDY()` | `long` |
| `bool Dragging()` | `bool` |
| `bool EndEdit(bool aAccept)` | `bool` |
| `bool EnsureVisible(long aLeft, long aTop, long aRight, long aBottom)` | `bool` |
| `TsgcPlannerSchedulerEntry Entries(int aIndex)` | [TsgcPlannerSchedulerEntry](TsgcPlannerSchedulerEntry.md) |
| `int EntryCount()` | `int` |
| `void ExportImage(Stream aStream, bool aSVG, int aWidth, int aHeight, double aScale)` | `void` |
| `int FindEntry(string aId)` | `int` |
| `int FixedLeft()` | `int` |
| `int FixedTop()` | `int` |
| `bool GetEditRect(TsgcPlannerItem aItem, out TsgcUIRect aRect)` | `bool` |
| `void GoToday()` | `void` |
| `int GroupCount()` | `int` |
| `TsgcPlannerSchedulerGroup Groups(int aIndex)` | [TsgcPlannerSchedulerGroup](TsgcPlannerSchedulerGroup.md) |
| `TsgcPlannerHit HitTest(int aX, int aY)` | [TsgcPlannerHit](TsgcPlannerHit.md) |
| `void InvalidateLayout(bool aStructure)` | `void` |
| `bool IsEditing()` | `bool` |
| `TsgcPlannerItem ItemAt(int aX, int aY)` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `uint ItemColor(TsgcPlannerItem aItem)` | `uint` |
| `bool KeyDown(ushort aKey, TsgcPlannerShiftState aShift)` | `bool` |
| `int LineStepX()` | `int` |
| `int LineStepY()` | `int` |
| `long MaxScrollX()` | `long` |
| `long MaxScrollY()` | `long` |
| `long MinScrollX()` | `long` |
| `long MinScrollY()` | `long` |
| `long MinuteToY(int aMinute)` | `long` |
| `void MonthCellBounds(int aIndex, out long aLeft, out long aTop, out int aWidth, out int aHeight)` | `void` |
| `int MonthItemCount(int aIndex)` | `int` |
| `int MonthMoreCount(int aIndex)` | `int` |
| `int MonthVisibleRows(int aWeek)` | `int` |
| `void MouseDown(TsgcPlannerMouseButton aButton, TsgcPlannerShiftState aShift, int aX, int aY)` | `void` |
| `void MouseMove(TsgcPlannerShiftState aShift, int aX, int aY)` | `void` |
| `void MouseUp(TsgcPlannerMouseButton aButton, TsgcPlannerShiftState aShift, int aX, int aY)` | `void` |
| `bool MouseWheel(TsgcPlannerShiftState aShift, int aWheelDelta, int aX, int aY)` | `bool` |
| `void Next()` | `void` |
| `long PeriodFinish()` | `long` |
| `long PeriodStart()` | `long` |
| `void Prior()` | `void` |
| `void RenderContent(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, double aScale)` | `void` |
| `void ScrollBy(long aDX, long aDY)` | `void` |
| `void ScrollTo(long aX, long aY)` | `void` |
| `bool ScrollToItem(string aId)` | `bool` |
| `void ScrollToTime(DateTime aTime)` | `void` |
| `void SetClientSize(int aWidth, int aHeight)` | `void` |
| `long SnapTime(long aTime)` | `long` |
| `int TimedEntryCount()` | `int` |
| `bool TimelineAvailable()` | `bool` |
| `int TodayIndex()` | `int` |
| `bool UpdateLayout()` | `bool` |
| `int ViewportHeight()` | `int` |
| `int ViewportWidth()` | `int` |
| `void VisibleRange(out DateTime aStart, out DateTime aFinish)` | `void` |
| `int YToMinute(long aY)` | `int` |
| `bool YearCellBounds(int aIndex, out long aLeft, out long aTop, out int aWidth, out int aHeight)` | `bool` |
| `int YearItemCount(int aIndex)` | `int` |
| `int YearMaxItemCount()` | `int` |
| `bool YearMonthBounds(int aMonth, out long aLeft, out long aTop, out int aWidth, out int aHeight)` | `bool` |

