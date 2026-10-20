# TsgcPlannerGanttView

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

## Properties

| Property | Type |
| --- | --- |
| `TsgcPlannerData ActiveData { get; }` | `TsgcPlannerData` |
| `bool AutoSchedule { get; set; }` | `bool` |
| `TsgcPlannerBarColorMode BarColorMode { get; set; }` | [TsgcPlannerBarColorMode](TsgcPlannerBarColorMode.md) |
| `int ClientHeight { get; }` | `int` |
| `int ClientWidth { get; }` | `int` |
| `TsgcPlannerViewColors Colors { get; set; }` | [TsgcPlannerViewColors](TsgcPlannerViewColors.md) |
| `TsgcPlannerGanttColumns Columns { get; set; }` | [TsgcPlannerGanttColumns](TsgcPlannerGanttColumns.md) |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` |
| `TsgcPlannerDragKind DragKind { get; }` | [TsgcPlannerDragKind](TsgcPlannerDragKind.md) |
| `TsgcPlannerDragOptions DragOptions { get; set; }` | [TsgcPlannerDragOptions](TsgcPlannerDragOptions.md) |
| `TsgcPlannerDragState DragState { get; }` | [TsgcPlannerDragState](TsgcPlannerDragState.md) |
| `TsgcPlannerDurationUnit DurationUnit { get; set; }` | [TsgcPlannerDurationUnit](TsgcPlannerDurationUnit.md) |
| `TsgcPlannerItem EditItem { get; }` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `string EditText { get; set; }` | `string` |
| `bool EffectiveAutoSchedule { get; }` | `bool` |
| `bool EffectiveShowBaseline { get; }` | `bool` |
| `bool EffectiveShowCriticalPath { get; }` | `bool` |
| `bool EffectiveShowDependencies { get; }` | `bool` |
| `object EventSender { get; set; }` | `object` |
| `long ExtentBottom { get; }` | `long` |
| `long ExtentLeft { get; }` | `long` |
| `long ExtentRight { get; }` | `long` |
| `long ExtentTop { get; }` | `long` |
| `TsgcPlannerGhost Ghost { get; }` | [TsgcPlannerGhost](TsgcPlannerGhost.md) |
| `int HistogramHeight { get; set; }` | `int` |
| `string HistogramResourceId { get; set; }` | `string` |
| `bool InplaceEdit { get; set; }` | `bool` |
| `int LayoutCount { get; }` | `int` |
| `bool MirrorTimeline { get; set; }` | `bool` |
| `int MouseX { get; }` | `int` |
| `int MouseY { get; }` | `int` |
| `TsgcPlannerItemBeginEditEvent OnBeginEdit { get; set; }` | [TsgcPlannerItemBeginEditEvent](TsgcPlannerItemBeginEditEvent.md) |
| `TsgcUINotifyEvent OnEditStateChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcPlannerItemEndEditEvent OnEndEdit { get; set; }` | [TsgcPlannerItemEndEditEvent](TsgcPlannerItemEndEditEvent.md) |
| `TsgcPlannerGanttExpandEvent OnExpandChange { get; set; }` | [TsgcPlannerGanttExpandEvent](TsgcPlannerGanttExpandEvent.md) |
| `TsgcPlannerViewChangeEvent OnInvalidate { get; set; }` | [TsgcPlannerViewChangeEvent](TsgcPlannerViewChangeEvent.md) |
| `TsgcPlannerItemEvent OnItemClick { get; set; }` | [TsgcPlannerItemEvent](TsgcPlannerItemEvent.md) |
| `TsgcPlannerItemEvent OnItemDblClick { get; set; }` | [TsgcPlannerItemEvent](TsgcPlannerItemEvent.md) |
| `TsgcPlannerItemAcceptEvent OnItemDelete { get; set; }` | [TsgcPlannerItemAcceptEvent](TsgcPlannerItemAcceptEvent.md) |
| `TsgcPlannerGanttLinkCreatingEvent OnLinkCreating { get; set; }` | [TsgcPlannerGanttLinkCreatingEvent](TsgcPlannerGanttLinkCreatingEvent.md) |
| `TsgcPlannerGanttScheduleErrorEvent OnScheduleError { get; set; }` | [TsgcPlannerGanttScheduleErrorEvent](TsgcPlannerGanttScheduleErrorEvent.md) |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `int RowHeight { get; set; }` | `int` |
| `long ScrollX { get; set; }` | `long` |
| `long ScrollY { get; set; }` | `long` |
| `string SelectedId { get; set; }` | `string` |
| `TsgcPlannerItem SelectedItem { get; }` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `bool ShowBaseline { get; set; }` | `bool` |
| `bool ShowCriticalPath { get; set; }` | `bool` |
| `bool ShowDependencies { get; set; }` | `bool` |
| `bool ShowHistogram { get; set; }` | `bool` |
| `bool ShowProgress { get; set; }` | `bool` |
| `bool ShowToday { get; set; }` | `bool` |
| `bool SyncSelection { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `TsgcPlannerThemeColors ThemeColors { get; }` | [TsgcPlannerThemeColors](TsgcPlannerThemeColors.md) |
| `TsgcPlannerTimeScale TimeScale { get; set; }` | [TsgcPlannerTimeScale](TsgcPlannerTimeScale.md) |
| `int TreeWidth { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `bool AutoScroll()` | `bool` |
| `bool AutoScrollDelta(int aX, int aY, out int aDX, out int aDY)` | `bool` |
| `void BarBand(TsgcPlannerGanttShape aShape, out int aTop, out int aBottom)` | `void` |
| `bool BarBounds(int aRow, out long aLeft, out long aTop, out long aRight, out long aBottom)` | `bool` |
| `uint BarColor(TsgcPlannerItem aItem)` | `uint` |
| `void BaselineBand(out int aTop, out int aBottom)` | `void` |
| `bool BaselineBounds(int aRow, out long aLeft, out long aTop, out long aRight, out long aBottom)` | `bool` |
| `bool BeginEdit(TsgcPlannerItem aItem)` | `bool` |
| `bool CanScrollX()` | `bool` |
| `bool CanScrollY()` | `bool` |
| `bool CancelDrag()` | `bool` |
| `string CellText(int aRow, int aColumn)` | `string` |
| `long ClientToContentX(int aX)` | `long` |
| `long ClientToContentY(int aY)` | `long` |
| `void ClockTick()` | `void` |
| `bool Collapse(string aId)` | `bool` |
| `void CollapseAll()` | `void` |
| `int ColumnCount()` | `int` |
| `TsgcPlannerGanttColumnInfo ColumnInfo(int aIndex)` | [TsgcPlannerGanttColumnInfo](TsgcPlannerGanttColumnInfo.md) |
| `long ContentToClientX(long aX)` | `long` |
| `long ContentToClientY(long aY)` | `long` |
| `TsgcPlannerCursor CursorAt(int aX, int aY)` | [TsgcPlannerCursor](TsgcPlannerCursor.md) |
| `void DblClick(int aX, int aY)` | `void` |
| `bool DeleteSelected()` | `bool` |
| `void Dispose()` | `void` |
| `long DragContentDX()` | `long` |
| `long DragContentDY()` | `long` |
| `bool Dragging()` | `bool` |
| `string DurationText(long aMinutes)` | `string` |
| `bool EndEdit(bool aAccept)` | `bool` |
| `bool EnsureVisible(long aLeft, long aTop, long aRight, long aBottom)` | `bool` |
| `bool Expand(string aId)` | `bool` |
| `void ExpandAll()` | `void` |
| `void ExportImage(Stream aStream, bool aSVG, int aWidth, int aHeight, double aScale)` | `void` |
| `string FieldText(int aRow, TsgcPlannerGanttField aField)` | `string` |
| `int FindRow(string aId)` | `int` |
| `int FixedLeft()` | `int` |
| `int FixedTop()` | `int` |
| `bool GetEditRect(TsgcPlannerItem aItem, out TsgcUIRect aRect)` | `bool` |
| `int GetResourceLoad(string aResourceId, long aFrom, long aTo, ref TsgcPlannerResourceLoad[] aLoad)` | `int` |
| `int HistogramPaneHeight()` | `int` |
| `int HistogramTop()` | `int` |
| `TsgcPlannerHit HitTest(int aX, int aY)` | [TsgcPlannerHit](TsgcPlannerHit.md) |
| `void InvalidateLayout(bool aStructure)` | `void` |
| `bool IsEditing()` | `bool` |
| `bool IsExpanded(string aId)` | `bool` |
| `TsgcPlannerItem ItemAt(int aX, int aY)` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `uint ItemColor(TsgcPlannerItem aItem)` | `uint` |
| `bool KeyDown(ushort aKey, TsgcPlannerShiftState aShift)` | `bool` |
| `int LineStepX()` | `int` |
| `int LineStepY()` | `int` |
| `int LinkCount()` | `int` |
| `TsgcPlannerGanttLink Links(int aIndex)` | [TsgcPlannerGanttLink](TsgcPlannerGanttLink.md) |
| `long MaxScrollX()` | `long` |
| `long MaxScrollY()` | `long` |
| `long MinScrollX()` | `long` |
| `long MinScrollY()` | `long` |
| `void MouseDown(TsgcPlannerMouseButton aButton, TsgcPlannerShiftState aShift, int aX, int aY)` | `void` |
| `void MouseMove(TsgcPlannerShiftState aShift, int aX, int aY)` | `void` |
| `void MouseUp(TsgcPlannerMouseButton aButton, TsgcPlannerShiftState aShift, int aX, int aY)` | `void` |
| `bool MouseWheel(TsgcPlannerShiftState aShift, int aWheelDelta, int aX, int aY)` | `bool` |
| `void RenderContent(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, double aScale)` | `void` |
| `int RowCount()` | `int` |
| `TsgcPlannerGanttRow Rows(int aIndex)` | [TsgcPlannerGanttRow](TsgcPlannerGanttRow.md) |
| `bool Schedule()` | `bool` |
| `void ScrollBy(long aDX, long aDY)` | `void` |
| `void ScrollTo(long aX, long aY)` | `void` |
| `bool ScrollToItem(string aId)` | `bool` |
| `void ScrollToTime(DateTime aTime)` | `void` |
| `void SetBaseline()` | `void` |
| `void SetClientSize(int aWidth, int aHeight)` | `void` |
| `long SnapTime(long aTime)` | `long` |
| `int TitleIndent(int aRow)` | `int` |
| `bool UpdateLayout()` | `bool` |
| `int ViewportHeight()` | `int` |
| `int ViewportWidth()` | `int` |
| `bool VisibleRowRange(out int aFirst, out int aLast)` | `bool` |
| `bool ZoomIn()` | `bool` |
| `bool ZoomOut()` | `bool` |
| `bool ZoomToFit()` | `bool` |

