# TsgcPlannerKanbanColumnEvent

kind: event handler type
unit: sgcPlanner_Kanban

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aStatusId: string; aCollapsed: Boolean) of object
```

