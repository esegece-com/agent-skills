# TsgcPlannerSchedulerItemCreateEvent

kind: event handler type
unit: sgcPlanner_Scheduler

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aStart, aFinish: TDateTime; const aResourceId: string; var aTitle: string; var aAccept: Boolean) of object
```

