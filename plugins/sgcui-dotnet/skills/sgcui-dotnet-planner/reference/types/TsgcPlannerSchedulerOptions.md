# TsgcPlannerSchedulerOptions

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

## Properties

| Property | Type |
| --- | --- |
| `int AgendaDays { get; set; }` | `int` |
| `int DayEndHour { get; set; }` | `int` |
| `int DayStartHour { get; set; }` | `int` |
| `bool GroupByResource { get; set; }` | `bool` |
| `int MonthMaxItems { get; set; }` | `int` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `int ResourceRowHeight { get; set; }` | `int` |
| `bool ShowAllDayBand { get; set; }` | `bool` |
| `bool ShowContinuation { get; set; }` | `bool` |
| `bool ShowCurrentTime { get; set; }` | `bool` |
| `bool ShowHolidayNames { get; set; }` | `bool` |
| `int SlotHeight { get; set; }` | `int` |
| `int SlotMinutes { get; set; }` | `int` |
| `int TitleLines { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcPlannerSchedulerOptions aSource)` | `void` |
| `int EffectiveDayEndHour()` | `int` |

