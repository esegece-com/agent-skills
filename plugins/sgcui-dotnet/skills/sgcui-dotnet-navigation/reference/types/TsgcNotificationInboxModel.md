# TsgcNotificationInboxModel

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `int DayHeaderHeight { get; set; }` | `int` |
| `string EmptyText { get; set; }` | `string` |
| `TsgcInboxFilter Filter { get; set; }` | [TsgcInboxFilter](TsgcInboxFilter.md) |
| `int FocusedRow { get; }` | `int` |
| `string GroupFilter { get; set; }` | `string` |
| `int HeaderHeight { get; set; }` | `int` |
| `TsgcInboxHit HotHit { get; }` | [TsgcInboxHit](TsgcInboxHit.md) |
| `int ItemHeight { get; set; }` | `int` |
| `int LayoutHeight { get; }` | `int` |
| `double LayoutScale { get; }` | `double` |
| `int LayoutWidth { get; }` | `int` |
| `TsgcNotificationModel Model { get; set; }` | `TsgcNotificationModel` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnFilterChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcInboxItemEvent OnItemClick { get; set; }` | [TsgcInboxItemEvent](TsgcInboxItemEvent.md) |
| `object Owner { get; }` | `object` |
| `bool RightToLeft { get; set; }` | `bool` |
| `int ScrollY { get; set; }` | `int` |
| `TsgcNotificationSeverities Severities { get; set; }` | [TsgcNotificationSeverities](TsgcNotificationSeverities.md) |
| `bool ShowDayHeaders { get; set; }` | `bool` |
| `bool ShowFocus { get; set; }` | `bool` |
| `bool ShowHeader { get; set; }` | `bool` |
| `bool ShowMarkAllRead { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `string Title { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcUIRect ActionRect(int aRow, int aAction)` | [TsgcUIRect](TsgcUIRect.md) |
| `bool ActivateRow(int aRow)` | `bool` |
| `double BodyCenterY(int aRow)` | `double` |
| `bool CanMarkAllRead()` | `bool` |
| `bool Click(double aX, double aY)` | `bool` |
| `int ContentHeight()` | `int` |
| `string DayText(int aRow)` | `string` |
| `TsgcUIRect DismissRect(int aRow)` | [TsgcUIRect](TsgcUIRect.md) |
| `bool DismissRow(int aRow)` | `bool` |
| `string DisplayEmptyText()` | `string` |
| `string DisplayTitle()` | `string` |
| `void Dispose()` | `void` |
| `void EnsureVisible(int aRow)` | `void` |
| `bool ExecuteRowAction(int aRow, int aAction)` | `bool` |
| `TsgcUIRect FilterRect(TsgcInboxFilter aFilter)` | [TsgcUIRect](TsgcUIRect.md) |
| `int FirstVisibleRow()` | `int` |
| `TsgcUIRect HeaderRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcInboxHit HitTest(double aX, double aY)` | [TsgcInboxHit](TsgcInboxHit.md) |
| `TsgcUIRect IconRect(int aRow)` | [TsgcUIRect](TsgcUIRect.md) |
| `int ItemCount()` | `int` |
| `bool KeyDown(TsgcInboxKey aKey)` | `bool` |
| `int LastVisibleRow()` | `int` |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcUICanvas aCanvas)` | `void` |
| `TsgcUIRect ListRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `bool MarkAllRead()` | `bool` |
| `TsgcUIRect MarkAllReadRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `int MaxScrollY()` | `int` |
| `void PointerLeave()` | `void` |
| `bool PointerMove(double aX, double aY)` | `bool` |
| `TsgcUIRect ReadDotRect(int aRow)` | [TsgcUIRect](TsgcUIRect.md) |
| `void Refresh()` | `void` |
| `int RowActionCount(int aRow)` | `int` |
| `int RowCount()` | `int` |
| `DateTime RowDay(int aRow)` | `DateTime` |
| `TsgcNotificationItem RowItem(int aRow)` | [TsgcNotificationItem](TsgcNotificationItem.md) |
| `int RowItemId(int aRow)` | `int` |
| `TsgcInboxRowKind RowKind(int aRow)` | [TsgcInboxRowKind](TsgcInboxRowKind.md) |
| `int RowOf(TsgcNotificationItem aItem)` | `int` |
| `int RowOfItemId(int aItemId)` | `int` |
| `TsgcUIRect RowRect(int aRow)` | [TsgcUIRect](TsgcUIRect.md) |
| `bool ScrollBy(int aDelta)` | `bool` |
| `void SetFocusRow(int aRow)` | `void` |
| `bool Sync()` | `bool` |
| `string TimeText(int aRow)` | `string` |
| `double TitleCenterY(int aRow)` | `double` |
| `TsgcUIRect TitleRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `bool ToggleRead(int aRow)` | `bool` |
| `int UnreadCount()` | `int` |
| `int ViewportHeight()` | `int` |

