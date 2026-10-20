# TsgcPlannerGraphSyncDoneEvent

kind: event handler type
unit: sgcPlannerWS_Graph

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aPulled, aPushed, aDeleted, aConflicts: Integer) of object
```

