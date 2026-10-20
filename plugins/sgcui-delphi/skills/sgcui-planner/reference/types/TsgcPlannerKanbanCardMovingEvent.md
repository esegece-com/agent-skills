# TsgcPlannerKanbanCardMovingEvent

kind: event handler type
unit: sgcPlanner_Kanban

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aItem: TsgcPlannerItem; const aToStatus, aToLane: string; var aAccept: Boolean) of object
```

