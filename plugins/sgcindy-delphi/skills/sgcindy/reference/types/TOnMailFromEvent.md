# TOnMailFromEvent

kind: event handler type
unit: IdSMTPServer

A handler assigned to this event must match this signature:

```pascal
procedure(ASender: TIdSMTPServerContext; const AAddress : string; AParams: TStrings; var VAction : TIdMailFromReply) of object
```

