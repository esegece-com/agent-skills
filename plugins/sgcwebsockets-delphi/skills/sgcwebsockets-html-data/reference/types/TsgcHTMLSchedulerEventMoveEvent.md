# TsgcHTMLSchedulerEventMoveEvent

kind: event handler type
unit: sgcHTML_Component_Scheduler

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aEventID: string; aEventIndex: Integer; aOccurrence, aNewStart, aNewEnd: TDateTime; const aResourceID: string; var aAccept: Boolean; var aResponse: string) of object
```

