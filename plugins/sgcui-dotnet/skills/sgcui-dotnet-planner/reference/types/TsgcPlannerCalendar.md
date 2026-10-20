# TsgcPlannerCalendar

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

## Properties

| Property | Type |
| --- | --- |
| `TsgcPlannerWeekDay FirstDayOfWeek { get; set; }` | [TsgcPlannerWeekDay](TsgcPlannerWeekDay.md) |
| `TsgcPlannerHolidays Holidays { get; set; }` | [TsgcPlannerHolidays](TsgcPlannerHolidays.md) |
| `int IntervalCount { get; }` | `int` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `object Owner { get; }` | `object` |
| `TsgcPlannerWeekDays WorkDays { get; set; }` | [TsgcPlannerWeekDays](TsgcPlannerWeekDays.md) |
| `string WorkTime { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `long AddWorkingMinutes(long aTime, long aMinutes)` | `long` |
| `void Assign(TsgcPlannerCalendar aSource)` | `void` |
| `void GetNonWorkingIntervals(long aStart, long aFinish, ref TsgcPlannerTimeRange[] aList)` | `void` |
| `TsgcPlannerWorkInterval Intervals(int aIndex)` | [TsgcPlannerWorkInterval](TsgcPlannerWorkInterval.md) |
| `bool IsWorkingDay(long aTime)` | `bool` |
| `bool IsWorkingTime(long aTime)` | `bool` |
| `long NextWorkingTime(long aTime)` | `long` |
| `long PrevWorkingTime(long aTime)` | `long` |
| `long WorkingMinutesBetween(long aStart, long aFinish)` | `long` |
| `int WorkingMinutesPerDay()` | `int` |

