# TsgcPlannerItemChangingEvent

kind: event handler type
unit: sgcPlanner_Data

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aItem: TsgcPlannerItem; const aFields: TsgcPlannerItemFields; var aAccept: Boolean) of object
```

