# TsgcReportResolveBaseEvent

kind: event handler type
unit: sgcReports_Definition

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aName, aReferrer: string; var aJSON, aKey: string; var aHandled: Boolean) of object
```

