# TsgcPlannerKanbanSwimlaneEvent

kind: event handler type
unit: sgcPlanner_Kanban

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aItem: TsgcPlannerItem; var aKey, aCaption: string) of object
```

