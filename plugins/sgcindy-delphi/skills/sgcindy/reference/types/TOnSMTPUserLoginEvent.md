# TOnSMTPUserLoginEvent

kind: event handler type
unit: IdSMTPServer

A handler assigned to this event must match this signature:

```pascal
procedure(ASender: TIdSMTPServerContext; const AUsername, APassword: string; var VAuthenticated: Boolean) of object
```

