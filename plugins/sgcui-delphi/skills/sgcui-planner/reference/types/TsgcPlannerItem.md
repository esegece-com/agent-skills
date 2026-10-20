# TsgcPlannerItem

kind: class
unit: sgcPlanner_Data

## Properties

| Delphi | Type |
| --- | --- |
| `Data: TsgcPlannerData (read-only)` | [TsgcPlannerData](./TsgcPlannerData.md) |
| `StartTime: TsgcPlannerTime` | `TsgcPlannerTime` |
| `FinishTime: TsgcPlannerTime` | `TsgcPlannerTime` |
| `ConstraintTime: TsgcPlannerTime` | `TsgcPlannerTime` |
| `BaselineStartTime: TsgcPlannerTime` | `TsgcPlannerTime` |
| `BaselineFinishTime: TsgcPlannerTime` | `TsgcPlannerTime` |
| `RecurrenceTime: TsgcPlannerTime` | `TsgcPlannerTime` |
| `DisplayStartTime: TsgcPlannerTime (read-only)` | `TsgcPlannerTime` |
| `DisplayFinishTime: TsgcPlannerTime (read-only)` | `TsgcPlannerTime` |
| `ReminderDismissed: TDateTime` | `TDateTime` |
| `ReminderDismissedTime: TsgcPlannerTime` | `TsgcPlannerTime` |
| `SnoozeUntil: TDateTime` | `TDateTime` |
| `SnoozeUntilTime: TsgcPlannerTime` | `TsgcPlannerTime` |
| `IsSummary: Boolean (read-only)` | `Boolean` |
| `Level: Integer (read-only)` | `Integer` |
| `Duration: Int64 (read-only)` | `Int64` |
| `TotalSlack: Int64 (read-only)` | `Int64` |
| `Critical: Boolean (read-only)` | `Boolean` |
| `TagCount: Integer (read-only)` | `Integer` |
| `ResourceCount: Integer (read-only)` | `Integer` |
| `Id: string` | `string` |
| `Title: string` | `string` |
| `Start: TDateTime` | `TDateTime` |
| `Finish: TDateTime` | `TDateTime` |
| `AllDay: Boolean` | `Boolean` |
| `Status: string` | `string` |
| `Progress: Double` | `Double` |
| `Color: TsgcUIColor` | `TsgcUIColor` |
| `ParentId: string` | `string` |
| `Tags: string` | `string` |
| `Resources: string` | `string` |
| `Rank: Integer` | `Integer` |
| `Notes: string` | `string` |
| `Milestone: Boolean` | `Boolean` |
| `Manual: Boolean` | `Boolean` |
| `Constraint: TsgcPlannerConstraint` | [TsgcPlannerConstraint](./TsgcPlannerConstraint.md) |
| `ConstraintDate: TDateTime` | `TDateTime` |
| `BaselineStart: TDateTime` | `TDateTime` |
| `BaselineFinish: TDateTime` | `TDateTime` |
| `RecurrenceRule: string` | `string` |
| `RecurrenceExceptions: string` | `string` |
| `RecurrenceParentId: string` | `string` |
| `RecurrenceDate: TDateTime` | `TDateTime` |
| `TimeZone: string` | `string` |
| `ReminderMinutes: Integer` | `Integer` |
| `ImageIndex: Integer` | `Integer` |
| `Footer: string` | `string` |
| `BorderColor: TsgcUIColor` | `TsgcUIColor` |
| `BorderWidth: Integer` | `Integer` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function TagAt(aIndex: Integer): string;
function ResourceAt(aIndex: Integer): string;
procedure SetScheduleResult(const aTotalSlack: Int64; aCritical: Boolean);
function StartInZone(const aZone: string): TsgcPlannerTime;
function FinishInZone(const aZone: string): TsgcPlannerTime;
function EffectiveImageIndex: Integer;
function EffectiveBorderColor: TsgcUIColor;
function EffectiveBorderWidth: Integer;
```

