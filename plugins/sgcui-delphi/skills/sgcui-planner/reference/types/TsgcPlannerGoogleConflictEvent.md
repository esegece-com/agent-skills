# TsgcPlannerGoogleConflictEvent

kind: event handler type
unit: sgcPlannerWS_Google

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aItem: TsgcPlannerItem; const aEventJSON: string; var aResolution: TsgcPlannerGoogleResolution) of object
```

