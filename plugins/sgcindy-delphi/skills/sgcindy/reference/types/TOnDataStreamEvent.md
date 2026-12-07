# TOnDataStreamEvent

kind: event handler type
unit: IdSMTPServer

A handler assigned to this event must match this signature:

```pascal
procedure(ASender: TIdSMTPServerContext; var VStream: TStream) of object
```

