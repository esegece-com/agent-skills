# TsgcPlannerKanbanView

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

## Properties

| Property | Type |
| --- | --- |
| `TsgcPlannerData ActiveData { get; }` | `TsgcPlannerData` |
| `long BoardHeight { get; }` | `long` |
| `long BoardWidth { get; }` | `long` |
| `TsgcPlannerKanbanCardOptions CardOptions { get; set; }` | [TsgcPlannerKanbanCardOptions](TsgcPlannerKanbanCardOptions.md) |
| `int ClientHeight { get; }` | `int` |
| `int ClientWidth { get; }` | `int` |
| `TsgcPlannerViewColors Colors { get; set; }` | [TsgcPlannerViewColors](TsgcPlannerViewColors.md) |
| `TsgcPlannerKanbanColumnSource ColumnSource { get; set; }` | [TsgcPlannerKanbanColumnSource](TsgcPlannerKanbanColumnSource.md) |
| `TsgcPlannerKanbanColumns Columns { get; set; }` | [TsgcPlannerKanbanColumns](TsgcPlannerKanbanColumns.md) |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` |
| `TsgcPlannerDragKind DragKind { get; }` | [TsgcPlannerDragKind](TsgcPlannerDragKind.md) |
| `TsgcPlannerDragOptions DragOptions { get; set; }` | [TsgcPlannerDragOptions](TsgcPlannerDragOptions.md) |
| `TsgcPlannerDragState DragState { get; }` | [TsgcPlannerDragState](TsgcPlannerDragState.md) |
| `bool DropAllowed { get; }` | `bool` |
| `int DropColumn { get; }` | `int` |
| `int DropIndex { get; }` | `int` |
| `int DropLane { get; }` | `int` |
| `TsgcPlannerItem EditItem { get; }` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `string EditText { get; set; }` | `string` |
| `TsgcPlannerSwimlaneBy EffectiveSwimlaneBy { get; }` | [TsgcPlannerSwimlaneBy](TsgcPlannerSwimlaneBy.md) |
| `object EventSender { get; set; }` | `object` |
| `long ExtentBottom { get; }` | `long` |
| `long ExtentLeft { get; }` | `long` |
| `long ExtentRight { get; }` | `long` |
| `long ExtentTop { get; }` | `long` |
| `string FontFile { get; set; }` | `string` |
| `TsgcPlannerGhost Ghost { get; }` | [TsgcPlannerGhost](TsgcPlannerGhost.md) |
| `bool InplaceEdit { get; set; }` | `bool` |
| `int LayoutCount { get; }` | `int` |
| `int MouseX { get; }` | `int` |
| `int MouseY { get; }` | `int` |
| `TsgcPlannerItemBeginEditEvent OnBeginEdit { get; set; }` | [TsgcPlannerItemBeginEditEvent](TsgcPlannerItemBeginEditEvent.md) |
| `TsgcPlannerItemEvent OnCardMoved { get; set; }` | [TsgcPlannerItemEvent](TsgcPlannerItemEvent.md) |
| `TsgcPlannerKanbanCardMovingEvent OnCardMoving { get; set; }` | [TsgcPlannerKanbanCardMovingEvent](TsgcPlannerKanbanCardMovingEvent.md) |
| `TsgcPlannerKanbanColumnEvent OnColumnCollapse { get; set; }` | [TsgcPlannerKanbanColumnEvent](TsgcPlannerKanbanColumnEvent.md) |
| `TsgcUINotifyEvent OnEditStateChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcPlannerItemEndEditEvent OnEndEdit { get; set; }` | [TsgcPlannerItemEndEditEvent](TsgcPlannerItemEndEditEvent.md) |
| `TsgcPlannerKanbanSwimlaneEvent OnGetSwimlane { get; set; }` | [TsgcPlannerKanbanSwimlaneEvent](TsgcPlannerKanbanSwimlaneEvent.md) |
| `TsgcPlannerViewChangeEvent OnInvalidate { get; set; }` | [TsgcPlannerViewChangeEvent](TsgcPlannerViewChangeEvent.md) |
| `TsgcPlannerItemEvent OnItemClick { get; set; }` | [TsgcPlannerItemEvent](TsgcPlannerItemEvent.md) |
| `TsgcPlannerItemEvent OnItemDblClick { get; set; }` | [TsgcPlannerItemEvent](TsgcPlannerItemEvent.md) |
| `TsgcPlannerItemAcceptEvent OnItemDelete { get; set; }` | [TsgcPlannerItemAcceptEvent](TsgcPlannerItemAcceptEvent.md) |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `long ScrollX { get; set; }` | `long` |
| `long ScrollY { get; set; }` | `long` |
| `string SelectedId { get; set; }` | `string` |
| `TsgcPlannerItem SelectedItem { get; }` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `bool ShowUnknownColumn { get; set; }` | `bool` |
| `TsgcPlannerSwimlaneBy SwimlaneBy { get; set; }` | [TsgcPlannerSwimlaneBy](TsgcPlannerSwimlaneBy.md) |
| `bool SyncSelection { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `TsgcPlannerThemeColors ThemeColors { get; }` | [TsgcPlannerThemeColors](TsgcPlannerThemeColors.md) |
| `int TitleLineHeight { get; }` | `int` |
| `TsgcPlannerWIPMode WIPMode { get; set; }` | [TsgcPlannerWIPMode](TsgcPlannerWIPMode.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool AutoScroll()` | `bool` |
| `bool AutoScrollDelta(int aX, int aY, out int aDX, out int aDY)` | `bool` |
| `bool BeginEdit(TsgcPlannerItem aItem)` | `bool` |
| `bool CanScrollX()` | `bool` |
| `bool CanScrollY()` | `bool` |
| `bool CancelDrag()` | `bool` |
| `int CardCount()` | `int` |
| `string CardDueText(int aIndex)` | `string` |
| `bool CardOverdue(int aIndex)` | `bool` |
| `TsgcPlannerKanbanCard Cards(int aIndex)` | [TsgcPlannerKanbanCard](TsgcPlannerKanbanCard.md) |
| `int CellCard(int aLane, int aColumn, int aPosition)` | `int` |
| `int CellCount(int aLane, int aColumn)` | `int` |
| `long ClientToContentX(int aX)` | `long` |
| `long ClientToContentY(int aY)` | `long` |
| `void ClockTick()` | `void` |
| `bool CollapseColumn(string aStatusId)` | `bool` |
| `int ColumnCount()` | `int` |
| `TsgcPlannerKanbanColumnInfo ColumnInfo(int aIndex)` | [TsgcPlannerKanbanColumnInfo](TsgcPlannerKanbanColumnInfo.md) |
| `long ContentToClientX(long aX)` | `long` |
| `long ContentToClientY(long aY)` | `long` |
| `TsgcPlannerCursor CursorAt(int aX, int aY)` | [TsgcPlannerCursor](TsgcPlannerCursor.md) |
| `void DblClick(int aX, int aY)` | `void` |
| `bool DeleteSelected()` | `bool` |
| `void Dispose()` | `void` |
| `long DragContentDX()` | `long` |
| `long DragContentDY()` | `long` |
| `bool Dragging()` | `bool` |
| `bool DropMarker(out long aLeft, out long aRight, out long aY)` | `bool` |
| `bool EndEdit(bool aAccept)` | `bool` |
| `bool EnsureVisible(long aLeft, long aTop, long aRight, long aBottom)` | `bool` |
| `bool ExpandColumn(string aStatusId)` | `bool` |
| `void ExportImage(Stream aStream, bool aSVG, int aWidth, int aHeight, double aScale)` | `void` |
| `int FindCard(string aId)` | `int` |
| `int FixedLeft()` | `int` |
| `int FixedTop()` | `int` |
| `bool GetEditRect(TsgcPlannerItem aItem, out TsgcUIRect aRect)` | `bool` |
| `TsgcPlannerHit HitTest(int aX, int aY)` | [TsgcPlannerHit](TsgcPlannerHit.md) |
| `void InvalidateLayout(bool aStructure)` | `void` |
| `bool IsEditing()` | `bool` |
| `TsgcPlannerItem ItemAt(int aX, int aY)` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `uint ItemColor(TsgcPlannerItem aItem)` | `uint` |
| `bool KeyDown(ushort aKey, TsgcPlannerShiftState aShift)` | `bool` |
| `int LaneCount()` | `int` |
| `TsgcPlannerKanbanLaneInfo LaneInfo(int aIndex)` | [TsgcPlannerKanbanLaneInfo](TsgcPlannerKanbanLaneInfo.md) |
| `int LineStepX()` | `int` |
| `int LineStepY()` | `int` |
| `long MaxScrollX()` | `long` |
| `long MaxScrollY()` | `long` |
| `long MinScrollX()` | `long` |
| `long MinScrollY()` | `long` |
| `void MouseDown(TsgcPlannerMouseButton aButton, TsgcPlannerShiftState aShift, int aX, int aY)` | `void` |
| `void MouseMove(TsgcPlannerShiftState aShift, int aX, int aY)` | `void` |
| `void MouseUp(TsgcPlannerMouseButton aButton, TsgcPlannerShiftState aShift, int aX, int aY)` | `void` |
| `bool MouseWheel(TsgcPlannerShiftState aShift, int aWheelDelta, int aX, int aY)` | `bool` |
| `bool MoveCard(TsgcPlannerItem aItem, int aColumn, int aLane, int aIndex)` | `bool` |
| `void RenderContent(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, double aScale)` | `void` |
| `void ScrollBy(long aDX, long aDY)` | `void` |
| `void ScrollTo(long aX, long aY)` | `void` |
| `bool ScrollToItem(string aId)` | `bool` |
| `void SetClientSize(int aWidth, int aHeight)` | `void` |
| `long SnapTime(long aTime)` | `long` |
| `bool UpdateLayout()` | `bool` |
| `int ViewportHeight()` | `int` |
| `int ViewportWidth()` | `int` |
| `bool VisibleCards(int aLane, int aColumn, out int aFirst, out int aLast)` | `bool` |

