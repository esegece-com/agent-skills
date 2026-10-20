# TsgcPlannerView

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

## Properties

| Property | Type |
| --- | --- |
| `TsgcPlannerData ActiveData { get; }` | `TsgcPlannerData` |
| `int ClientHeight { get; }` | `int` |
| `int ClientWidth { get; }` | `int` |
| `TsgcPlannerViewColors Colors { get; set; }` | [TsgcPlannerViewColors](TsgcPlannerViewColors.md) |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` |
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
| `bool InplaceEdit { get; set; }` | `bool` |
| `int LayoutCount { get; }` | `int` |
| `int MouseX { get; }` | `int` |
| `int MouseY { get; }` | `int` |
| `TsgcPlannerItemBeginEditEvent OnBeginEdit { get; set; }` | [TsgcPlannerItemBeginEditEvent](TsgcPlannerItemBeginEditEvent.md) |
| `TsgcUINotifyEvent OnEditStateChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcPlannerItemEndEditEvent OnEndEdit { get; set; }` | [TsgcPlannerItemEndEditEvent](TsgcPlannerItemEndEditEvent.md) |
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
| `bool SyncSelection { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `TsgcPlannerThemeColors ThemeColors { get; }` | [TsgcPlannerThemeColors](TsgcPlannerThemeColors.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool AutoScroll()` | `bool` |
| `bool AutoScrollDelta(int aX, int aY, out int aDX, out int aDY)` | `bool` |
| `bool BeginEdit(TsgcPlannerItem aItem)` | `bool` |
| `bool CanScrollX()` | `bool` |
| `bool CanScrollY()` | `bool` |
| `bool CancelDrag()` | `bool` |
| `long ClientToContentX(int aX)` | `long` |
| `long ClientToContentY(int aY)` | `long` |
| `void ClockTick()` | `void` |
| `long ContentToClientX(long aX)` | `long` |
| `long ContentToClientY(long aY)` | `long` |
| `TsgcPlannerCursor CursorAt(int aX, int aY)` | [TsgcPlannerCursor](TsgcPlannerCursor.md) |
| `void DblClick(int aX, int aY)` | `void` |
| `bool DeleteSelected()` | `bool` |
| `void Dispose()` | `void` |
| `long DragContentDX()` | `long` |
| `long DragContentDY()` | `long` |
| `bool Dragging()` | `bool` |
| `bool EndEdit(bool aAccept)` | `bool` |
| `bool EnsureVisible(long aLeft, long aTop, long aRight, long aBottom)` | `bool` |
| `void ExportImage(Stream aStream, bool aSVG, int aWidth, int aHeight, double aScale)` | `void` |
| `int FixedLeft()` | `int` |
| `int FixedTop()` | `int` |
| `bool GetEditRect(TsgcPlannerItem aItem, out TsgcUIRect aRect)` | `bool` |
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
| `void MouseDown(TsgcPlannerMouseButton aButton, TsgcPlannerShiftState aShift, int aX, int aY)` | `void` |
| `void MouseMove(TsgcPlannerShiftState aShift, int aX, int aY)` | `void` |
| `void MouseUp(TsgcPlannerMouseButton aButton, TsgcPlannerShiftState aShift, int aX, int aY)` | `void` |
| `bool MouseWheel(TsgcPlannerShiftState aShift, int aWheelDelta, int aX, int aY)` | `bool` |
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

