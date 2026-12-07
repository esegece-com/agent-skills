# TsgcDashboardActivityLoadOlderEvent

kind: event handler type
unit: sgcDashboard_Activity

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aOldestTime: TDateTime; const aOldestId: string; var aHasMore: Boolean) of object
```

