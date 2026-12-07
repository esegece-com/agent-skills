# TsgcHTMLSchedulerEventResizeEvent

kind: event handler type
unit: sgcHTML_Component_Scheduler

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aEventID: string; aEventIndex: Integer; aOccurrence, aNewEnd: TDateTime; var aAccept: Boolean; var aResponse: string) of object
```

