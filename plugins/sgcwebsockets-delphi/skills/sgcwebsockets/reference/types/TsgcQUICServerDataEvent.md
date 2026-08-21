# TsgcQUICServerDataEvent

kind: event handler type
unit: sgcQUIC_Server

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aConnection: TsgcQUICServerConnection; const aData: TBytes) of object
```

