# TsgcPlannerCalendar

kind: class
unit: sgcPlanner_Calendar

## Properties

| Delphi | Type |
| --- | --- |
| `IntervalCount: Integer (read-only)` | `Integer` |
| `Intervals[aIndex: Integer]: TsgcPlannerWorkInterval (read-only)` | [TsgcPlannerWorkInterval](./TsgcPlannerWorkInterval.md) |
| `WorkDays: TsgcPlannerWeekDays` | `TsgcPlannerWeekDays` |
| `WorkTime: string` | `string` |
| `Holidays: TsgcPlannerHolidays` | [TsgcPlannerHolidays](./TsgcPlannerHolidays.md) |
| `FirstDayOfWeek: TsgcPlannerWeekDay` | [TsgcPlannerWeekDay](./TsgcPlannerWeekDay.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function IsWorkingDay(const aTime: TsgcPlannerTime): Boolean;
function IsWorkingTime(const aTime: TsgcPlannerTime): Boolean;
function WorkingMinutesPerDay: Integer;
function NextWorkingTime(const aTime: TsgcPlannerTime): TsgcPlannerTime;
function PrevWorkingTime(const aTime: TsgcPlannerTime): TsgcPlannerTime;
function AddWorkingMinutes(const aTime: TsgcPlannerTime; const aMinutes: Int64): TsgcPlannerTime;
function WorkingMinutesBetween(const aStart, aFinish: TsgcPlannerTime): Int64;
procedure GetNonWorkingIntervals(const aStart, aFinish: TsgcPlannerTime; var aList: TsgcPlannerTimeRangeArray);
```

