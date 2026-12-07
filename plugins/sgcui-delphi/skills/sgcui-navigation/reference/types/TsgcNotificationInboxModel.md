# TsgcNotificationInboxModel

kind: class
unit: sgcNavigation_Inbox

## Properties

| Delphi | Type |
| --- | --- |
| `FocusedRow: Integer (read-only)` | `Integer` |
| `HotHit: TsgcInboxHit (read-only)` | [TsgcInboxHit](./TsgcInboxHit.md) |
| `ScrollY: Integer` | `Integer` |
| `LayoutWidth: Integer (read-only)` | `Integer` |
| `LayoutHeight: Integer (read-only)` | `Integer` |
| `LayoutScale: Double (read-only)` | `Double` |
| `Model: TsgcNotificationModel` | [TsgcNotificationModel](./TsgcNotificationModel.md) |
| `Filter: TsgcInboxFilter` | [TsgcInboxFilter](./TsgcInboxFilter.md) |
| `Tabs: TsgcInboxTabs` | [TsgcInboxTabs](./TsgcInboxTabs.md) |
| `ActiveTab: Integer` | `Integer` |
| `GroupFilter: string` | `string` |
| `Severities: TsgcNotificationSeverities` | `TsgcNotificationSeverities` |
| `ShowHeader: Boolean` | `Boolean` |
| `ShowMarkAllRead: Boolean` | `Boolean` |
| `ShowDayHeaders: Boolean` | `Boolean` |
| `Title: string` | `string` |
| `EmptyText: string` | `string` |
| `ItemHeight: Integer` | `Integer` |
| `HeaderHeight: Integer` | `Integer` |
| `DayHeaderHeight: Integer` | `Integer` |
| `RightToLeft: Boolean` | `Boolean` |
| `ShowFocus: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnFilterChange: TNotifyEvent` | `TNotifyEvent` |
| `OnItemClick: TsgcInboxItemEvent` | [TsgcInboxItemEvent](./TsgcInboxItemEvent.md) |
| `OnTabChange: TNotifyEvent` | `TNotifyEvent` |
| `OnFilterItem: TsgcInboxFilterItemEvent` | [TsgcInboxFilterItemEvent](./TsgcInboxFilterItemEvent.md) |
| `OnDismissQuery: TsgcInboxItemQueryEvent` | [TsgcInboxItemQueryEvent](./TsgcInboxItemQueryEvent.md) |
| `OnMarkReadQuery: TsgcInboxItemQueryEvent` | [TsgcInboxItemQueryEvent](./TsgcInboxItemQueryEvent.md) |
| `OnRowButtonClick: TsgcInboxItemEvent` | [TsgcInboxItemEvent](./TsgcInboxItemEvent.md) |

## Methods

```pascal
function Sync: Boolean;
procedure Refresh;
function RowCount: Integer;
function RowKind(aRow: Integer): TsgcInboxRowKind;
function RowItem(aRow: Integer): TsgcNotificationItem;
function RowDay(aRow: Integer): TDateTime;
function RowOf(aItem: TsgcNotificationItem): Integer;
function RowItemId(aRow: Integer): Integer;
function RowOfItemId(aItemId: Integer): Integer;
function RowActionCount(aRow: Integer): Integer;
function DayText(aRow: Integer): string;
function TimeText(aRow: Integer): string;
function ItemCount: Integer;
function UnreadCount: Integer;
function TabUnreadCount(aTab: Integer): Integer;
function CanMarkAllRead: Boolean;
function DisplayTitle: string;
function DisplayEmptyText: string;
function RowButton(aRow: Integer): TsgcInboxRowButton;
procedure Layout(aWidth, aHeight: Integer; aScale: Double = 1; aCanvas: TsgcUICanvas = nil);
function ContentHeight: Integer;
function ViewportHeight: Integer;
function MaxScrollY: Integer;
function FirstVisibleRow: Integer;
function LastVisibleRow: Integer;
function HeaderRect: TsgcUIRect;
function ListRect: TsgcUIRect;
function TitleRect: TsgcUIRect;
function FilterRect(aFilter: TsgcInboxFilter): TsgcUIRect;
function TabRect(aTab: Integer): TsgcUIRect;
function MarkAllReadRect: TsgcUIRect;
function RowRect(aRow: Integer): TsgcUIRect;
function ReadDotRect(aRow: Integer): TsgcUIRect;
function IconRect(aRow: Integer): TsgcUIRect;
function DismissRect(aRow: Integer): TsgcUIRect;
function ActionRect(aRow, aAction: Integer): TsgcUIRect;
function TitleCenterY(aRow: Integer): Double;
function BodyCenterY(aRow: Integer): Double;
function HitTest(aX, aY: Double): TsgcInboxHit;
function KeyDown(aKey: TsgcInboxKey): Boolean;
function Click(aX, aY: Double): Boolean;
function PointerMove(aX, aY: Double): Boolean;
procedure PointerLeave;
function ScrollBy(aDelta: Integer): Boolean;
procedure EnsureVisible(aRow: Integer);
procedure SetFocusRow(aRow: Integer);
function ActivateRow(aRow: Integer): Boolean;
function ToggleRead(aRow: Integer): Boolean;
function DismissRow(aRow: Integer): Boolean;
function RestoreRow(aRow: Integer): Boolean;
function ClickRowButton(aRow: Integer): Boolean;
function ExecuteRowAction(aRow, aAction: Integer): Boolean;
function MarkAllRead: Boolean;
```

