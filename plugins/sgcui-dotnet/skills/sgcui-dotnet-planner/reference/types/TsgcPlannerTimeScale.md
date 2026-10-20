# TsgcPlannerTimeScale

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

## Properties

| Property | Type |
| --- | --- |
| `TsgcPlannerCalendar Calendar { get; set; }` | [TsgcPlannerCalendar](TsgcPlannerCalendar.md) |
| `int EffectiveTickWidth { get; }` | `int` |
| `TsgcPlannerWeekDay FirstDayOfWeek { get; }` | [TsgcPlannerWeekDay](TsgcPlannerWeekDay.md) |
| `string MajorFormat { get; set; }` | `string` |
| `string MinorFormat { get; set; }` | `string` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `DateTime Origin { get; set; }` | `DateTime` |
| `long OriginTime { get; set; }` | `long` |
| `object Owner { get; }` | `object` |
| `bool ShowNonWorking { get; set; }` | `bool` |
| `TsgcPlannerSnap Snap { get; set; }` | [TsgcPlannerSnap](TsgcPlannerSnap.md) |
| `int TickWidth { get; set; }` | `int` |
| `int TierCount { get; set; }` | `int` |
| `string TopFormat { get; set; }` | `string` |
| `TsgcPlannerZoom Zoom { get; set; }` | [TsgcPlannerZoom](TsgcPlannerZoom.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcPlannerTimeScale aSource)` | `void` |
| `int GetNonWorkingBands(long aFromX, long aToX, ref TsgcPlannerTimeBand[] aList)` | `int` |
| `int GetTicks(TsgcPlannerTickTier aTier, long aFromX, long aToX, ref TsgcPlannerTick[] aList)` | `int` |
| `long NextTick(TsgcPlannerTickTier aTier, long aTime)` | `long` |
| `long SnapTime(long aTime)` | `long` |
| `long TickStart(TsgcPlannerTickTier aTier, long aTime)` | `long` |
| `long TimeToX(long aTime)` | `long` |
| `long XToTime(long aX)` | `long` |
| `long ZoomAt(TsgcPlannerZoom aZoom, long aX, long aScrollX)` | `long` |

