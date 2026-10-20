# TsgcPlannerTimeScale

kind: class
unit: sgcPlanner_TimeScale

## Properties

| Delphi | Type |
| --- | --- |
| `OriginTime: TsgcPlannerTime` | `TsgcPlannerTime` |
| `EffectiveTickWidth: Integer (read-only)` | `Integer` |
| `FirstDayOfWeek: TsgcPlannerWeekDay (read-only)` | [TsgcPlannerWeekDay](./TsgcPlannerWeekDay.md) |
| `Calendar: TsgcPlannerCalendar` | [TsgcPlannerCalendar](./TsgcPlannerCalendar.md) |
| `Zoom: TsgcPlannerZoom` | [TsgcPlannerZoom](./TsgcPlannerZoom.md) |
| `TickWidth: Integer` | `Integer` |
| `Origin: TDateTime` | `TDateTime` |
| `Snap: TsgcPlannerSnap` | [TsgcPlannerSnap](./TsgcPlannerSnap.md) |
| `ShowNonWorking: Boolean` | `Boolean` |
| `MajorFormat: string` | `string` |
| `MinorFormat: string` | `string` |
| `TopFormat: string` | `string` |
| `TierCount: Integer` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function TimeToX(const aTime: TsgcPlannerTime): Int64;
function XToTime(const aX: Int64): TsgcPlannerTime;
function SnapTime(const aTime: TsgcPlannerTime): TsgcPlannerTime;
function TickStart(aTier: TsgcPlannerTickTier; const aTime: TsgcPlannerTime) : TsgcPlannerTime;
function NextTick(aTier: TsgcPlannerTickTier; const aTime: TsgcPlannerTime) : TsgcPlannerTime;
function GetTicks(aTier: TsgcPlannerTickTier; const aFromX, aToX: Int64; var aList: TsgcPlannerTickArray): Integer;
function GetNonWorkingBands(const aFromX, aToX: Int64; var aList: TsgcPlannerTimeBandArray): Integer;
function ZoomAt(aZoom: TsgcPlannerZoom; const aX, aScrollX: Int64): Int64;
```

