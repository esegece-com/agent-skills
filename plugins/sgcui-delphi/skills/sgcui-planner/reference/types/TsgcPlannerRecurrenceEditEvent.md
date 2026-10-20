# TsgcPlannerRecurrenceEditEvent

kind: event handler type
unit: sgcPlanner_Scheduler

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aItem: TsgcPlannerItem; const aOccurrence: TsgcPlannerOccurrence; var aScope: TsgcPlannerRecurrenceScope) of object
```

