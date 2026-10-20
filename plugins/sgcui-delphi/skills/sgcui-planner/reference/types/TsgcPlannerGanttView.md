# TsgcPlannerGanttView

kind: class
unit: sgcPlanner_Gantt

## Properties

| Delphi | Type |
| --- | --- |
| `Rows[aIndex: Integer]: TsgcPlannerGanttRow (read-only)` | [TsgcPlannerGanttRow](./TsgcPlannerGanttRow.md) |
| `ColumnInfo[aIndex: Integer]: TsgcPlannerGanttColumnInfo (read-only)` | [TsgcPlannerGanttColumnInfo](./TsgcPlannerGanttColumnInfo.md) |
| `Links[aIndex: Integer]: TsgcPlannerGanttLink (read-only)` | [TsgcPlannerGanttLink](./TsgcPlannerGanttLink.md) |
| `EffectiveShowDependencies: Boolean (read-only)` | `Boolean` |
| `EffectiveShowCriticalPath: Boolean (read-only)` | `Boolean` |
| `EffectiveShowBaseline: Boolean (read-only)` | `Boolean` |
| `EffectiveAutoSchedule: Boolean (read-only)` | `Boolean` |
| `Columns: TsgcPlannerGanttColumns` | [TsgcPlannerGanttColumns](./TsgcPlannerGanttColumns.md) |
| `TreeWidth: Integer` | `Integer` |
| `RowHeight: Integer` | `Integer` |
| `TimeScale: TsgcPlannerTimeScale` | [TsgcPlannerTimeScale](./TsgcPlannerTimeScale.md) |
| `DurationUnit: TsgcPlannerDurationUnit` | [TsgcPlannerDurationUnit](./TsgcPlannerDurationUnit.md) |
| `BarColorMode: TsgcPlannerBarColorMode` | [TsgcPlannerBarColorMode](./TsgcPlannerBarColorMode.md) |
| `ShowProgress: Boolean` | `Boolean` |
| `ShowToday: Boolean` | `Boolean` |
| `MirrorTimeline: Boolean` | `Boolean` |
| `ShowDependencies: Boolean` | `Boolean` |
| `ShowCriticalPath: Boolean` | `Boolean` |
| `ShowBaseline: Boolean` | `Boolean` |
| `AutoSchedule: Boolean` | `Boolean` |
| `ShowHistogram: Boolean` | `Boolean` |
| `HistogramHeight: Integer` | `Integer` |
| `HistogramResourceId: string` | `string` |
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
| `OnLinkCreating: TsgcPlannerGanttLinkCreatingEvent` | [TsgcPlannerGanttLinkCreatingEvent](./TsgcPlannerGanttLinkCreatingEvent.md) |
| `OnScheduleError: TsgcPlannerGanttScheduleErrorEvent` | [TsgcPlannerGanttScheduleErrorEvent](./TsgcPlannerGanttScheduleErrorEvent.md) |
| `OnExpandChange: TsgcPlannerGanttExpandEvent` | [TsgcPlannerGanttExpandEvent](./TsgcPlannerGanttExpandEvent.md) |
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
function LineStepY: Integer;
function Expand(const aId: string): Boolean;
function Collapse(const aId: string): Boolean;
procedure ExpandAll;
procedure CollapseAll;
function IsExpanded(const aId: string): Boolean;
function ZoomIn: Boolean;
function ZoomOut: Boolean;
function ZoomToFit: Boolean;
procedure ScrollToTime(const aTime: TDateTime);
function Schedule: Boolean;
procedure SetBaseline;
function RowCount: Integer;
function FindRow(const aId: string): Integer;
function VisibleRowRange(out aFirst, aLast: Integer): Boolean;
function ColumnCount: Integer;
function CellText(aRow, aColumn: Integer): string;
function FieldText(aRow: Integer; aField: TsgcPlannerGanttField): string;
function DurationText(const aMinutes: Int64): string;
function TitleIndent(aRow: Integer): Integer;
procedure BarBand(aShape: TsgcPlannerGanttShape; out aTop, aBottom: Integer);
procedure BaselineBand(out aTop, aBottom: Integer);
function BarBounds(aRow: Integer; out aLeft, aTop, aRight, aBottom: Int64): Boolean;
function BaselineBounds(aRow: Integer; out aLeft, aTop, aRight, aBottom: Int64): Boolean;
function LinkCount: Integer;
function BarColor(aItem: TsgcPlannerItem): TsgcUIColor;
function GetResourceLoad(const aResourceId: string; const aFrom, aTo: TsgcPlannerTime; var aLoad: TsgcPlannerResourceLoadArray): Integer;
function HistogramPaneHeight: Integer;
function HistogramTop: Integer;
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

