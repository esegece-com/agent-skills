# TsgcDashboardActivityViewCore

kind: class
unit: sgcDashboard_ActivityView

## Properties

| Delphi | Type |
| --- | --- |
| `Lines[aIndex: Integer]: TsgcDashboardActivityLine (read-only)` | [TsgcDashboardActivityLine](./TsgcDashboardActivityLine.md) |
| `LineCount: Integer (read-only)` | `Integer` |
| `ItemCount: Integer (read-only)` | `Integer` |
| `TotalHeight: Double (read-only)` | `Double` |
| `MaxScroll: Double (read-only)` | `Double` |
| `ScrollOffset: Double` | `Double` |
| `Animating: Boolean (read-only)` | `Boolean` |
| `NewItemCount: Integer (read-only)` | `Integer` |
| `PaintedLineCount: Integer (read-only)` | `Integer` |
| `HeaderHeight: Double (read-only)` | `Double` |
| `Expanded[aItem: TsgcDashboardActivity]: Boolean` | `Boolean` |
| `SelectedItem: TsgcDashboardActivity` | [TsgcDashboardActivity](./TsgcDashboardActivity.md) |
| `HotLine: Integer` | `Integer` |
| `Focused: Boolean` | `Boolean` |
| `Model: TsgcDashboardActivityModel` | [TsgcDashboardActivityModel](./TsgcDashboardActivityModel.md) |
| `Title: string` | `string` |
| `AuditMode: Boolean` | `Boolean` |
| `Columns: TsgcDashboardAuditColumns` | `TsgcDashboardAuditColumns` |
| `Striped: Boolean` | `Boolean` |
| `Compact: Boolean` | `Boolean` |
| `GroupByDay: Boolean` | `Boolean` |
| `TimeStyle: TsgcDashboardActivityTimeStyle` | [TsgcDashboardActivityTimeStyle](./TsgcDashboardActivityTimeStyle.md) |
| `TimeFormat: string` | `string` |
| `DayFormat: string` | `string` |
| `RelativeDays: Integer` | `Integer` |
| `FilterActorId: string` | `string` |
| `FilterVerbs: string` | `string` |
| `FilterObjectType: string` | `string` |
| `FilterText: string` | `string` |
| `AutoLoadOlder: Boolean` | `Boolean` |
| `ShowNewItemsHint: Boolean` | `Boolean` |
| `EmptyText: string` | `string` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `Scale: Double` | `Double` |
| `Width: Double (read-only)` | `Double` |
| `Height: Double (read-only)` | `Double` |
| `RightToLeft: Boolean` | `Boolean` |
| `ReduceMotion: Boolean` | `Boolean` |
| `Transparent: Boolean` | `Boolean` |
| `TimeZoneMinutes: Integer` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` |
| `OnExpandChange: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](./TsgcDashboardActivityItemEvent.md) |
| `OnFilterItem: TsgcDashboardActivityFilterEvent` | [TsgcDashboardActivityFilterEvent](./TsgcDashboardActivityFilterEvent.md) |
| `OnNewItem: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](./TsgcDashboardActivityItemEvent.md) |
| `OnGetIcon: TsgcDashboardActivityGetIconEvent` | [TsgcDashboardActivityGetIconEvent](./TsgcDashboardActivityGetIconEvent.md) |

## Methods

```pascal
procedure SetSize(aWidth, aHeight: Double);
procedure Rebuild;
function LineHeight(aKind: TsgcDashboardActivityLineKind): Double;
function LineAt(aY: Double): Integer;
function LineTop(aLine: Integer): Double;
function LineOfItem(aItem: TsgcDashboardActivity): Integer;
function ItemTop(aItem: TsgcDashboardActivity): Double;
procedure ScrollTo(aOffset: Double; aAnimate: Boolean);
procedure ScrollBy(aDelta: Double; aAnimate: Boolean);
procedure ScrollToItem(aItem: TsgcDashboardActivity);
procedure ScrollToNewest;
function Tick(aNowMs: Cardinal): Boolean;
procedure Paint(aCanvas: TsgcUICanvas; const aDef: TsgcUIThemeDef; aHighContrast: Boolean);
function HitTest(aX, aY: Double): TsgcDashboardActivityHit;
function Click(aX, aY: Double): TsgcDashboardActivityHit;
procedure SelectNext(aDelta: Integer);
procedure SelectFirst;
procedure SelectLast;
function PageItemCount: Integer;
procedure ExpandAll;
procedure CollapseAll;
procedure LoadOlder;
function ItemText(aItem: TsgcDashboardActivity): string;
function TimeText(aItem: TsgcDashboardActivity): string;
function DayText(aLocalDay: Integer): string;
function VerbText(aItem: TsgcDashboardActivity): string;
function ChangeText(aItem: TsgcDashboardActivity; aChange: Integer): string;
function EmptyDisplayText: string;
function LocalDay(aUTC: TDateTime): Integer;
function ItemPassesFilter(aItem: TsgcDashboardActivity): Boolean;
```

