# TsgcPlannerSourceWriteBackEvent

kind: event handler type
unit: sgcPlanner_Source_DataSet

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aId: string; aKind: TsgcPlannerSourceWriteKind) of object
```

