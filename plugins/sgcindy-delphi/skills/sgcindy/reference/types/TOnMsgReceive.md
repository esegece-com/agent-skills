# TOnMsgReceive

kind: event handler type
unit: IdSMTPServer

A handler assigned to this event must match this signature:

```pascal
procedure(ASender: TIdSMTPServerContext; AMsg: TStream; var VAction : TIdDataReply) of object
```

