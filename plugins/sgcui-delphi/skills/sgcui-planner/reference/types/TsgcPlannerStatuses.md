# TsgcPlannerStatuses

kind: class
unit: sgcPlanner_Data

## Properties

| Delphi | Type |
| --- | --- |
| `Items[aIndex: Integer]: TsgcPlannerStatus` | [TsgcPlannerStatus](./TsgcPlannerStatus.md) |

## Methods

```pascal
function Add: TsgcPlannerStatus;
function AddStatus(const aId, aCaption: string; aColor: TsgcUIColor = 0) : TsgcPlannerStatus;
function Find(const aId: string): TsgcPlannerStatus;
```

