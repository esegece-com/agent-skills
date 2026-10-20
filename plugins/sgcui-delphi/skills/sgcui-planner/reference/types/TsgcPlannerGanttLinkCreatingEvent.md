# TsgcPlannerGanttLinkCreatingEvent

kind: event handler type
unit: sgcPlanner_Gantt

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aFrom, aTo: TsgcPlannerItem; var aKind: TsgcPlannerDependencyKind; var aAccept: Boolean) of object
```

