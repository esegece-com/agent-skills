# TsgcPlannerItem

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

## Properties

| Property | Type |
| --- | --- |
| `bool AllDay { get; set; }` | `bool` |
| `DateTime BaselineFinish { get; set; }` | `DateTime` |
| `long BaselineFinishTime { get; set; }` | `long` |
| `DateTime BaselineStart { get; set; }` | `DateTime` |
| `long BaselineStartTime { get; set; }` | `long` |
| `uint BorderColor { get; set; }` | `uint` |
| `int BorderWidth { get; set; }` | `int` |
| `uint Color { get; set; }` | `uint` |
| `TsgcPlannerConstraint Constraint { get; set; }` | [TsgcPlannerConstraint](TsgcPlannerConstraint.md) |
| `DateTime ConstraintDate { get; set; }` | `DateTime` |
| `long ConstraintTime { get; set; }` | `long` |
| `bool Critical { get; }` | `bool` |
| `TsgcPlannerData Data { get; }` | `TsgcPlannerData` |
| `long DisplayFinishTime { get; }` | `long` |
| `string DisplayName { get; }` | `string` |
| `long DisplayStartTime { get; }` | `long` |
| `long Duration { get; }` | `long` |
| `DateTime Finish { get; set; }` | `DateTime` |
| `long FinishTime { get; set; }` | `long` |
| `string Footer { get; set; }` | `string` |
| `string Id { get; set; }` | `string` |
| `int ImageIndex { get; set; }` | `int` |
| `int Index { get; set; }` | `int` |
| `bool IsSummary { get; }` | `bool` |
| `int Level { get; }` | `int` |
| `bool Manual { get; set; }` | `bool` |
| `bool Milestone { get; set; }` | `bool` |
| `string Notes { get; set; }` | `string` |
| `string ParentId { get; set; }` | `string` |
| `double Progress { get; set; }` | `double` |
| `int Rank { get; set; }` | `int` |
| `DateTime RecurrenceDate { get; set; }` | `DateTime` |
| `string RecurrenceExceptions { get; set; }` | `string` |
| `string RecurrenceParentId { get; set; }` | `string` |
| `string RecurrenceRule { get; set; }` | `string` |
| `long RecurrenceTime { get; set; }` | `long` |
| `DateTime ReminderDismissed { get; set; }` | `DateTime` |
| `long ReminderDismissedTime { get; set; }` | `long` |
| `int ReminderMinutes { get; set; }` | `int` |
| `int ResourceCount { get; }` | `int` |
| `string Resources { get; set; }` | `string` |
| `DateTime SnoozeUntil { get; set; }` | `DateTime` |
| `long SnoozeUntilTime { get; set; }` | `long` |
| `DateTime Start { get; set; }` | `DateTime` |
| `long StartTime { get; set; }` | `long` |
| `string Status { get; set; }` | `string` |
| `int TagCount { get; }` | `int` |
| `string Tags { get; set; }` | `string` |
| `string TimeZone { get; set; }` | `string` |
| `string Title { get; set; }` | `string` |
| `long TotalSlack { get; }` | `long` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcPlannerItem aSource)` | `void` |
| `uint EffectiveBorderColor()` | `uint` |
| `int EffectiveBorderWidth()` | `int` |
| `int EffectiveImageIndex()` | `int` |
| `long FinishInZone(string aZone)` | `long` |
| `string ResourceAt(int aIndex)` | `string` |
| `void SetScheduleResult(long aTotalSlack, bool aCritical)` | `void` |
| `long StartInZone(string aZone)` | `long` |
| `string TagAt(int aIndex)` | `string` |

