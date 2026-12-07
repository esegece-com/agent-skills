# TOnSPFCheck

kind: event handler type
unit: IdSMTPServer

A handler assigned to this event must match this signature:

```pascal
procedure(ASender: TIdSMTPServerContext; const AIP, ADomain, AIdentity: String; var VAction: TIdSPFReply) of object
```

