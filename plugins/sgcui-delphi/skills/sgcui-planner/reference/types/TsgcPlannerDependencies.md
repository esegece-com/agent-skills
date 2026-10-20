# TsgcPlannerDependencies

kind: class
unit: sgcPlanner_Data

## Properties

| Delphi | Type |
| --- | --- |
| `Items[aIndex: Integer]: TsgcPlannerDependency` | [TsgcPlannerDependency](./TsgcPlannerDependency.md) |

## Methods

```pascal
function Add: TsgcPlannerDependency;
function AddDependency(const aFromId, aToId: string; aKind: TsgcPlannerDependencyKind = pdkFS; aLag: Integer = 0) : TsgcPlannerDependency;
```

