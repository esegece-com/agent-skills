# TsgcPlannerSchedulerOptions

kind: class
unit: sgcPlanner_Scheduler

## Properties

| Delphi | Type |
| --- | --- |
| `DayStartHour: Integer` | `Integer` |
| `DayEndHour: Integer` | `Integer` |
| `SlotMinutes: Integer` | `Integer` |
| `SlotHeight: Integer` | `Integer` |
| `ShowAllDayBand: Boolean` | `Boolean` |
| `ShowCurrentTime: Boolean` | `Boolean` |
| `GroupByResource: Boolean` | `Boolean` |
| `MonthMaxItems: Integer` | `Integer` |
| `AgendaDays: Integer` | `Integer` |
| `ResourceRowHeight: Integer` | `Integer` |
| `TitleLines: Integer` | `Integer` |
| `ShowHolidayNames: Boolean` | `Boolean` |
| `ShowContinuation: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function EffectiveDayEndHour: Integer;
```

