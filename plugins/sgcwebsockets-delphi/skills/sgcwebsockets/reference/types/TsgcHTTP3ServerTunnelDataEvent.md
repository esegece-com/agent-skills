# TsgcHTTP3ServerTunnelDataEvent

kind: event handler type
unit: sgcHTTP3_Server

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aConnection: TsgcQUICServerConnection; aStreamId: Int64; const aData: TBytes) of object
```

