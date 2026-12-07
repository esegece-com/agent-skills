# TsgcHTMLCalendarEventMoveEvent

kind: event handler type
unit: sgcHTML_Component_Calendar

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aEventID: string; aEventIndex: Integer; aOccurrence, aNewDate: TDateTime; var aAccept: Boolean; var aResponse: string) of object
```

