# TsgcQUICServerDisconnectEvent

kind: event handler type
unit: sgcQUIC_Server

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aConnection: TsgcQUICServerConnection; aCode: Int64; const aReason: string) of object
```

