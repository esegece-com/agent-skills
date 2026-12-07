# TOnRcptToEvent

kind: event handler type
unit: IdSMTPServer

A handler assigned to this event must match this signature:

```pascal
procedure(ASender: TIdSMTPServerContext; const AAddress : string; AParams: TStrings; var VAction : TIdRCPToReply; var VForward : String) of object
```

