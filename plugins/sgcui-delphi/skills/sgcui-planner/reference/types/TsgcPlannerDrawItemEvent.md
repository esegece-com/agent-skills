# TsgcPlannerDrawItemEvent

kind: event handler type
unit: sgcPlanner_Scheduler

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aCanvas: TsgcUICanvas; aItem: TsgcPlannerItem; aLeft, aTop, aRight, aBottom: Integer; var aDefaultDraw: Boolean) of object
```

