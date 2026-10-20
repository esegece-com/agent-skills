# TsgcPlannerCalDAVConflictEvent

kind: event handler type
unit: sgcPlannerWS_CalDAV

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aItem: TsgcPlannerItem; const aICalendar: string; var aResolution: TsgcPlannerCalDAVResolution) of object
```

