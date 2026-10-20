# TsgcPlannerKanbanView

kind: class
unit: sgcPlanner_Kanban

## Properties

| Delphi | Type |
| --- | --- |
| `ColumnInfo[aIndex: Integer]: TsgcPlannerKanbanColumnInfo (read-only)` | [TsgcPlannerKanbanColumnInfo](./TsgcPlannerKanbanColumnInfo.md) |
| `LaneInfo[aIndex: Integer]: TsgcPlannerKanbanLaneInfo (read-only)` | [TsgcPlannerKanbanLaneInfo](./TsgcPlannerKanbanLaneInfo.md) |
| `Cards[aIndex: Integer]: TsgcPlannerKanbanCard (read-only)` | [TsgcPlannerKanbanCard](./TsgcPlannerKanbanCard.md) |
| `BoardWidth: Int64 (read-only)` | `Int64` |
| `BoardHeight: Int64 (read-only)` | `Int64` |
| `TitleLineHeight: Integer (read-only)` | `Integer` |
| `FontFile: string` | `string` |
| `EffectiveSwimlaneBy: TsgcPlannerSwimlaneBy (read-only)` | [TsgcPlannerSwimlaneBy](./TsgcPlannerSwimlaneBy.md) |
| `DropColumn: Integer (read-only)` | `Integer` |
| `DropLane: Integer (read-only)` | `Integer` |
| `DropIndex: Integer (read-only)` | `Integer` |
| `DropAllowed: Boolean (read-only)` | `Boolean` |
| `ColumnSource: TsgcPlannerKanbanColumnSource` | [TsgcPlannerKanbanColumnSource](./TsgcPlannerKanbanColumnSource.md) |
| `Columns: TsgcPlannerKanbanColumns` | [TsgcPlannerKanbanColumns](./TsgcPlannerKanbanColumns.md) |
| `ShowUnknownColumn: Boolean` | `Boolean` |
| `SwimlaneBy: TsgcPlannerSwimlaneBy` | [TsgcPlannerSwimlaneBy](./TsgcPlannerSwimlaneBy.md) |
| `WIPMode: TsgcPlannerWIPMode` | [TsgcPlannerWIPMode](./TsgcPlannerWIPMode.md) |
| `CardOptions: TsgcPlannerKanbanCardOptions` | [TsgcPlannerKanbanCardOptions](./TsgcPlannerKanbanCardOptions.md) |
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
| `OnCardMoving: TsgcPlannerKanbanCardMovingEvent` | [TsgcPlannerKanbanCardMovingEvent](./TsgcPlannerKanbanCardMovingEvent.md) |
| `OnCardMoved: TsgcPlannerItemEvent` | [TsgcPlannerItemEvent](./TsgcPlannerItemEvent.md) |
| `OnGetSwimlane: TsgcPlannerKanbanSwimlaneEvent` | [TsgcPlannerKanbanSwimlaneEvent](./TsgcPlannerKanbanSwimlaneEvent.md) |
| `OnColumnCollapse: TsgcPlannerKanbanColumnEvent` | [TsgcPlannerKanbanColumnEvent](./TsgcPlannerKanbanColumnEvent.md) |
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
function CollapseColumn(const aStatusId: string): Boolean;
function ExpandColumn(const aStatusId: string): Boolean;
function ColumnCount: Integer;
function LaneCount: Integer;
function CardCount: Integer;
function CellCount(aLane, aColumn: Integer): Integer;
function CellCard(aLane, aColumn, aPosition: Integer): Integer;
function FindCard(const aId: string): Integer;
function VisibleCards(aLane, aColumn: Integer; out aFirst, aLast: Integer): Boolean;
function CardOverdue(aIndex: Integer): Boolean;
function CardDueText(aIndex: Integer): string;
function DropMarker(out aLeft, aRight, aY: Int64): Boolean;
function MoveCard(aItem: TsgcPlannerItem; aColumn, aLane, aIndex: Integer): Boolean;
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
function LineStepY: Integer;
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

