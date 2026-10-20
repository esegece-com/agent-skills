# TsgcPlannerSchedulerView

kind: class
unit: sgcPlanner_Scheduler

## Properties

| Delphi | Type |
| --- | --- |
| `Days[aIndex: Integer]: TsgcPlannerTime (read-only)` | `TsgcPlannerTime` |
| `Columns[aIndex: Integer]: TsgcPlannerSchedulerColumn (read-only)` | [TsgcPlannerSchedulerColumn](./TsgcPlannerSchedulerColumn.md) |
| `Groups[aIndex: Integer]: TsgcPlannerSchedulerGroup (read-only)` | [TsgcPlannerSchedulerGroup](./TsgcPlannerSchedulerGroup.md) |
| `Entries[aIndex: Integer]: TsgcPlannerSchedulerEntry (read-only)` | [TsgcPlannerSchedulerEntry](./TsgcPlannerSchedulerEntry.md) |
| `AgendaGroups[aIndex: Integer]: TsgcPlannerSchedulerAgendaGroup (read-only)` | [TsgcPlannerSchedulerAgendaGroup](./TsgcPlannerSchedulerAgendaGroup.md) |
| `Grouped: Boolean (read-only)` | `Boolean` |
| `BandTop: Integer (read-only)` | `Integer` |
| `BandRowCount: Integer (read-only)` | `Integer` |
| `DayHeight: Int64 (read-only)` | `Int64` |
| `MonthCapacity: Integer (read-only)` | `Integer` |
| `CurrentDate: TsgcPlannerTime` | `TsgcPlannerTime` |
| `View: TsgcPlannerSchedulerViewKind` | [TsgcPlannerSchedulerViewKind](./TsgcPlannerSchedulerViewKind.md) |
| `Date: TDateTime` | `TDateTime` |
| `Options: TsgcPlannerSchedulerOptions` | [TsgcPlannerSchedulerOptions](./TsgcPlannerSchedulerOptions.md) |
| `TimeScale: TsgcPlannerTimeScale` | [TsgcPlannerTimeScale](./TsgcPlannerTimeScale.md) |
| `EditItem: TsgcPlannerItem (read-only)` | [TsgcPlannerItem](./TsgcPlannerItem.md) |
| `EditText: string` | `string` |
| `ActiveData: TsgcPlannerData (read-only)` | [TsgcPlannerData](./TsgcPlannerData.md) |
| `SelectedId: string` | `string` |
| `SelectedItem: TsgcPlannerItem (read-only)` | [TsgcPlannerItem](./TsgcPlannerItem.md) |
| `ThemeColors: TsgcPlannerThemeColors (read-only)` | [TsgcPlannerThemeColors](./TsgcPlannerThemeColors.md) |
| `ClientWidth: Integer (read-only)` | `Integer` |
| `ClientHeight: Integer (read-only)` | `Integer` |
| `ExtentLeft: Int64 (read-only)` | `Int64` |
| `ExtentTop: Int64 (read-only)` | `Int64` |
| `ExtentRight: Int64 (read-only)` | `Int64` |
| `ExtentBottom: Int64 (read-only)` | `Int64` |
| `ScrollX: Int64` | `Int64` |
| `ScrollY: Int64` | `Int64` |
| `DragState: TsgcPlannerDragState (read-only)` | [TsgcPlannerDragState](./TsgcPlannerDragState.md) |
| `DragKind: TsgcPlannerDragKind (read-only)` | [TsgcPlannerDragKind](./TsgcPlannerDragKind.md) |
| `Ghost: TsgcPlannerGhost (read-only)` | [TsgcPlannerGhost](./TsgcPlannerGhost.md) |
| `LayoutCount: Integer (read-only)` | `Integer` |
| `MouseX: Integer (read-only)` | `Integer` |
| `MouseY: Integer (read-only)` | `Integer` |
| `EventSender: TObject` | `TObject` |
| `Data: TsgcPlannerData` | [TsgcPlannerData](./TsgcPlannerData.md) |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `Colors: TsgcPlannerViewColors` | [TsgcPlannerViewColors](./TsgcPlannerViewColors.md) |
| `ReadOnly: Boolean` | `Boolean` |
| `DragOptions: TsgcPlannerDragOptions` | `TsgcPlannerDragOptions` |
| `SyncSelection: Boolean` | `Boolean` |
| `InplaceEdit: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnGetItemImage: TsgcPlannerItemImageEvent` | [TsgcPlannerItemImageEvent](./TsgcPlannerItemImageEvent.md) |
| `OnItemCreate: TsgcPlannerSchedulerItemCreateEvent` | [TsgcPlannerSchedulerItemCreateEvent](./TsgcPlannerSchedulerItemCreateEvent.md) |
| `OnRecurrenceEdit: TsgcPlannerRecurrenceEditEvent` | [TsgcPlannerRecurrenceEditEvent](./TsgcPlannerRecurrenceEditEvent.md) |
| `OnDateChange: TNotifyEvent` | `TNotifyEvent` |
| `OnViewChange: TNotifyEvent` | `TNotifyEvent` |
| `OnDrawItem: TsgcPlannerDrawItemEvent` | [TsgcPlannerDrawItemEvent](./TsgcPlannerDrawItemEvent.md) |
| `OnAfterDrawItem: TsgcPlannerAfterDrawItemEvent` | [TsgcPlannerAfterDrawItemEvent](./TsgcPlannerAfterDrawItemEvent.md) |
| `OnEditStateChange: TNotifyEvent` | `TNotifyEvent` |
| `OnInvalidate: TsgcPlannerViewChangeEvent` | [TsgcPlannerViewChangeEvent](./TsgcPlannerViewChangeEvent.md) |
| `OnItemClick: TsgcPlannerItemEvent` | [TsgcPlannerItemEvent](./TsgcPlannerItemEvent.md) |
| `OnItemDblClick: TsgcPlannerItemEvent` | [TsgcPlannerItemEvent](./TsgcPlannerItemEvent.md) |
| `OnItemDelete: TsgcPlannerItemAcceptEvent` | [TsgcPlannerItemAcceptEvent](./TsgcPlannerItemAcceptEvent.md) |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` |
| `OnBeginEdit: TsgcPlannerItemBeginEditEvent` | [TsgcPlannerItemBeginEditEvent](./TsgcPlannerItemBeginEditEvent.md) |
| `OnEndEdit: TsgcPlannerItemEndEditEvent` | [TsgcPlannerItemEndEditEvent](./TsgcPlannerItemEndEditEvent.md) |

## Methods

```pascal
procedure GoToday;
procedure Next;
procedure Prior;
procedure ScrollToTime(const aTime: TDateTime);
procedure VisibleRange(out aStart, aFinish: TDateTime);
function PeriodStart: TsgcPlannerTime;
function PeriodFinish: TsgcPlannerTime;
function LineStepY: Integer;
function TimelineAvailable: Boolean;
function DayCount: Integer;
function ColumnCount: Integer;
function GroupCount: Integer;
function EntryCount: Integer;
function TimedEntryCount: Integer;
function AgendaGroupCount: Integer;
function FindEntry(const aId: string): Integer;
function MinuteToY(aMinute: Integer): Int64;
function YToMinute(const aY: Int64): Integer;
function TodayIndex: Integer;
function CurrentTimeY(out aDayIndex: Integer; out aY: Int64): Boolean;
procedure MonthCellBounds(aIndex: Integer; out aLeft, aTop: Int64; out aWidth, aHeight: Integer);
function MonthItemCount(aIndex: Integer): Integer;
function MonthMoreCount(aIndex: Integer): Integer;
function MonthVisibleRows(aWeek: Integer): Integer;
function DayIndex(const aDay: TsgcPlannerTime): Integer;
function YearMonthBounds(aMonth: Integer; out aLeft, aTop: Int64; out aWidth, aHeight: Integer): Boolean;
function YearCellBounds(aIndex: Integer; out aLeft, aTop: Int64; out aWidth, aHeight: Integer): Boolean;
function YearItemCount(aIndex: Integer): Integer;
function YearMaxItemCount: Integer;
procedure SetClientSize(aWidth, aHeight: Integer);
procedure InvalidateLayout(aStructure: Boolean = False);
function UpdateLayout: Boolean;
procedure RenderContent(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double);
procedure RenderOverlay(aCanvas: TsgcUICanvas; aScale: Double);
procedure ExportImage(aStream: TStream; aSVG: Boolean; aWidth, aHeight: Integer; aScale: Double);
function HitTest(aX, aY: Integer): TsgcPlannerHit;
function ItemAt(aX, aY: Integer): TsgcPlannerItem;
function CursorAt(aX, aY: Integer): TsgcPlannerCursor;
function ScrollToItem(const aId: string): Boolean;
function ItemColor(aItem: TsgcPlannerItem): TsgcUIColor;
function SnapTime(const aTime: TsgcPlannerTime): TsgcPlannerTime;
procedure MouseDown(aButton: TsgcPlannerMouseButton; aShift: TShiftState; aX, aY: Integer);
procedure MouseMove(aShift: TShiftState; aX, aY: Integer);
procedure MouseUp(aButton: TsgcPlannerMouseButton; aShift: TShiftState; aX, aY: Integer);
procedure DblClick(aX, aY: Integer);
function MouseWheel(aShift: TShiftState; aWheelDelta: Integer; aX, aY: Integer): Boolean;
function KeyDown(aKey: Word; aShift: TShiftState): Boolean;
function CancelDrag: Boolean;
function DeleteSelected: Boolean;
function AutoScrollDelta(aX, aY: Integer; out aDX, aDY: Integer): Boolean;
function AutoScroll: Boolean;
procedure ClockTick;
procedure ScrollTo(const aX, aY: Int64);
procedure ScrollBy(const aDX, aDY: Int64);
function EnsureVisible(const aLeft, aTop, aRight, aBottom: Int64): Boolean;
function FixedLeft: Integer;
function FixedTop: Integer;
function ViewportWidth: Integer;
function ViewportHeight: Integer;
function MinScrollX: Int64;
function MaxScrollX: Int64;
function MinScrollY: Int64;
function MaxScrollY: Int64;
function CanScrollX: Boolean;
function CanScrollY: Boolean;
function LineStepX: Integer;
function ContentToClientX(const aX: Int64): Int64;
function ContentToClientY(const aY: Int64): Int64;
function ClientToContentX(aX: Integer): Int64;
function ClientToContentY(aY: Integer): Int64;
function DragContentDX: Int64;
function DragContentDY: Int64;
function Dragging: Boolean;
function BeginEdit(aItem: TsgcPlannerItem): Boolean;
function EndEdit(aAccept: Boolean): Boolean;
function IsEditing: Boolean;
function GetEditRect(aItem: TsgcPlannerItem; out aRect: TsgcUIRect) : Boolean;
```

