# TsgcPlannerKanbanColumns

kind: class
unit: sgcPlanner_Kanban

## Properties

| Delphi | Type |
| --- | --- |
| `Items[aIndex: Integer]: TsgcPlannerKanbanColumn` | [TsgcPlannerKanbanColumn](./TsgcPlannerKanbanColumn.md) |

## Methods

```pascal
function Add: TsgcPlannerKanbanColumn;
function AddColumn(const aStatusId: string; const aCaption: string = ''; aWIPLimit: Integer = 0): TsgcPlannerKanbanColumn;
function Find(const aStatusId: string): TsgcPlannerKanbanColumn;
```

