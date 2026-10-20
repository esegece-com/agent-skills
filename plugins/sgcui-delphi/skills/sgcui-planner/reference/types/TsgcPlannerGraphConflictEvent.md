# TsgcPlannerGraphConflictEvent

kind: event handler type
unit: sgcPlannerWS_Graph

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aItem: TsgcPlannerItem; const aEventJSON: string; var aResolution: TsgcPlannerGraphResolution) of object
```

